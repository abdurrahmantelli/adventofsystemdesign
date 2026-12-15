# Day 8: Push Notification Pipeline, Priority Isolation & Exactly-Once Delivery

## Scenario & Requirements
A high-volume mobile notification pipeline must deliver a `30,000,000`-push marketing campaign queued all at once at `9:00` within `10 minutes`, while simultaneously delivering continuous password reset codes (`20/s`) within `5 seconds`, ensuring every notification arrives **exactly once** despite mid-campaign worker crashes, and staying within monthly infrastructure budget.

* **Traffic & Workload Profile:** At `9:00`, marketing enqueues `30,000,000` campaign pushes in a single burst. Simultaneously, users request password reset codes at a steady rate of `20/s`.
* **Push Worker (`c7g.large` — 2 vCPU, `$53/mo`):** Delivers up to `1,000 pushes/s` over HTTPS to Apple's APNs (iOS) and Google's FCM (Android).
* **Queue Redelivery Semantics:** A FIFO queue hands out jobs in arrival order. Any unacknowledged (`unacked`) job automatically returns to the queue `30 seconds` after delivery to a worker; an `acked` job is permanently removed.
* **Failure Event (`9:04` Crash):** Four minutes into the campaign (`9:04`), `1` campaign worker crashes while holding a batch of `10,000` jobs (`5,000` already sent to APNs/FCM, `5,000` unsent) and does not recover before the campaign finishes.
* **Deduplication Store (`cache.m7g.large` — 6 GB Redis, `$115/mo`):** Provides atomic `SET NX` (set-if-missing) ID claiming so workers can verify and record sent push IDs across redeliveries.

### Passing Criteria
- [x] **Campaign Completion:** All `30,000,000` campaign pushes delivered within `10 minutes` (`≤ 600 s`)
- [x] **Urgent Latency:** Every password reset code arrives within `5 seconds` (`≤ 5 s`)
- [x] **Exactly-Once Delivery:** Every push arrives `exactly once` (`0` duplicates, `0` dropped pushes)
- [x] **Cost:** Stays within monthly budget

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Asynchronous Queue Decoupling** | Separates user-facing API responses from external APNs/FCM network latency | Prevents slow push providers (`3 s` latency spikes) from blocking synchronous API actions (likes, follows, password resets). |
| **Priority Queue Isolation** | Splits latency-sensitive transactional traffic (`reset codes`) from bulk marketing campaigns | Eliminates head-of-line blocking where `30M` queued campaign pushes would delay `20/s` reset codes by `10–12+ minutes`. |
| **Crash-Resilient Worker Fleet** | Provisions `N + 1` capacity (`51` campaign workers) to absorb mid-burst node loss | Guarantees the `30M` campaign completes within `600 s` even after `1` worker permanently drops out at `9:04`. |
| **Redis Idempotency Claiming** | Atomically claims unique push IDs (`SET NX`) before calling APNs/FCM | Prevents `5,000` already-sent pushes from duplicating after the `30 s` visibility timeout while ensuring the `5,000` unsent pushes are still delivered. |
| **Delivery Hygiene & Rate Control** | Handles token invalidation, `503` backoff, alert coalescing, and quiet hours | Deletes dead APNs tokens, applies exponential backoff + jitter on FCM `503`s, summarizes rapid like bursts, and holds `3 a.m.` promos until morning. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **Reset codes go into** | `Their own urgent queue` (`2 workers` · `$106/mo`) | Sharing `The same queue` places `20/s` reset codes behind `30,000,000` campaign pushes, causing `44 s` to `12.5 min` delays. A dedicated urgent queue with `2` workers (`2,000 pushes/s` capacity vs. `20/s` demand) delivers codes in `< 1 s`. |
| **Campaign workers** | `51` (`51 × $53 = $2,703/mo`) | `50` workers achieve `50,000 pushes/s` (`600 s` exact) only with zero failures. Because `1` worker crashes at `9:04` and stays down for the remaining `360 s`, `50` workers fall short by `360,000` pushes (`12.7 min` total). `51` workers finish in `~595 s` (`< 10 min`). |
| **Before a worker sends a push** | `Claim its id in Redis` (`set if missing, skip if taken` · `$115/mo`) | `Just send it` duplicates the `5,000` pushes already sent by the crashed worker once the `30 s` redelivery timer expires. `Ack the job first` permanently loses the `5,000` unsent pushes in that batch. Redis ID claiming guarantees `0` duplicates and `0` losses. |

---

## Capacity, Crash & Cost Math

### 1. Campaign Worker Fleet Sizing (`30,000,000` Pushes in `10 min`)
* **Baseline Throughput Required (`600 s` window):**
  $$\text{Target Rate} = \frac{30{,}000{,}000\text{ pushes}}{600\text{ s}} = \mathbf{50{,}000\text{ pushes/s}}$$
  $$\text{Workers}_{\text{ideal}} = \frac{50{,}000\text{ pushes/s}}{1{,}000\text{ pushes/s/worker}} = \mathbf{50\text{ workers}}$$
* **Impact of `9:04` Worker Crash (`240 s` healthy + `360 s` degraded):**
  * **With `50` workers (`50` for `240 s`, `49` for `360 s`):**
    $$\text{Delivered}_{600\text{ s}} = (50 \times 1{,}000 \times 240) + (49 \times 1{,}000 \times 360) = 12{,}000{,}000 + 17{,}640{,}000 = \mathbf{29{,}640{,}000\text{ pushes}} < 30{,}000{,}000\text{ *(Fails)*} $$
  * **With `51` workers (`51` for `240 s`, `50` for `360 s`):**
    $$\text{Delivered}_{600\text{ s}} = (51 \times 1{,}000 \times 240) + (50 \times 1{,}000 \times 360) = 12{,}240{,}000 + 18{,}000{,}000 = \mathbf{30{,}240{,}000\text{ pushes}} \ge 30{,}000{,}000\text{ *(Passes)*} $$
  * **Exact Completion Time (`51` workers):**
    $$t_{\text{total}} = 240\text{ s} + \frac{30{,}000{,}000 - 12{,}240{,}000}{50{,}000\text{ pushes/s}} = 240\text{ s} + 355.2\text{ s} = \mathbf{595.2\text{ s}} \approx \mathbf{9.92\text{ min}} \le 10\text{ min}$$

### 2. Urgent Queue Capacity (`20` Reset Codes/s)
* **Provisioned Urgent Throughput (`2` workers):**
  $$\text{Capacity}_{\text{urgent}} = 2 \times 1{,}000\text{ pushes/s} = \mathbf{2{,}000\text{ pushes/s}} \quad (100\times \text{ peak demand of } 20\text{ pushes/s})$$

### 3. Monthly Cost Breakdown
* **Campaign Workers (`51 × c7g.large`):** $51 \times \$53 = \$2{,}703/\text{mo}$
* **Urgent Queue Workers (`2 × c7g.large`):** $2 \times \$53 = \$106/\text{mo}$
* **Redis Deduplication Store (`1 × cache.m7g.large`):** $\$115/\text{mo}$
* **Total Monthly Spend:** $\$2{,}703 + \$106 + \$115 = \mathbf{\$2{,}924/\text{mo}}$

---

## Results
* **Campaign Delivery Time:** `9 min 55 s` (`595.2 s`, passes `≤ 10 min` requirement despite the `9:04` worker crash).
* **Reset Code Latency:** `< 1 s` (`0` head-of-line blocking, passes `≤ 5 s` requirement).
* **Delivery Accuracy:** `30,000,000 of 30,000,000` campaign pushes + all reset codes delivered **exactly once** (`0` duplicates, `0` dropped pushes).
* **Monthly Spend:** `$2,924/mo` (within budget).