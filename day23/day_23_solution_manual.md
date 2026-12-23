# Day 23: Charge Every Shopper Once (Idempotency, Sagas & Timeouts)

## Scenario & Requirements
Tonight, your payment provider slows down for **`15 minutes`** (`9:20 pm – 9:35 pm`) and times out a share of charges. You must ensure no shopper is charged twice, undo every failed order within a minute, keep failed or slow (`> 10 s`) checkouts under `1%`, and stay within budget.

* **Traffic & Normal Flow:**
  * Traffic: **`400 shoppers/s`**.
  * Normal checkout flow: Reserve stock (`0.1 s`) $\rightarrow$ Charge card (`0.4 s`) $\rightarrow$ Book courier (`0.5 s`) = **`1.0 s`** total.
* **Payment Provider Slowdown Profile (`9:20 pm – 9:35 pm`):**
  * **`50%`** of charges take over **`1 s`**.
  * **`15%`** of charges take over **`3 s`**.
  * **`5%`** never answer (time out).
  * Checkout retries a charge at most **`3` times**.
* **Idempotency & Failure Behavior:**
  * **`50%`** of charges that time out actually went through at the payment provider.
  * The main payment provider charges an **idempotency key** only once, no matter how often it is sent.
* **Compensation (Saga) & Backup Provider Options:**
  * **Immediate undo (Saga Orchestrator):** Requires `2` servers (`AWS c7g.large`, `2 vCPU`) and a step log (`Amazon RDS PostgreSQL db.r7g.large`) for **`$280/mo`**. Without it, a nightly **`3:00 am`** cleanup job releases stock and refunds cards.
  * **Backup payment provider:** Answers at once and bills per charge like the main provider, **but cannot see charges made at the main provider** (causes double-charging on ambiguous timeouts).

### Passing Criteria
- [x] **No Double Charges:** `No shopper charged twice` (`0` shoppers)
- [x] **Fast Compensation:** `Failed orders undone within 1 minute`
- [x] **Reliability & Latency:** `Under 1% of checkouts fail or take over 10 s`
- [x] **Budget:** `Stays within budget` (`$280/mo`)

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Idempotent Retries (`order's key`)** | Sends the exact same idempotency key on every retry | Prevents double-charging when a timed-out request actually succeeded on the payment provider's side. |
| **Saga Orchestrator + Step Log** | Tracks completed steps and executes compensating actions immediately on failure | Releases held stock and refunds charges within seconds instead of leaving half-done orders until the `3:00 am` cleanup. |
| **Bounded Charge Timeout (`3 s`)** | Cuts off hung charge requests quickly enough to allow up to `3` attempts | Keeps total checkout latency under the `10 s` limit while avoiding excessive retry storms at `1 s`. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **When a charge times out** | `Retry with the order's key` (`up to 3 tries, same key`) | Eliminates double-charging (`0` shoppers charged twice). Retrying as a new charge double-charges `9.2k` shoppers; using the backup provider also double-charges because it cannot see main-provider charges. |
| **When an order fails partway** | `Undo the finished steps now` (`release, refund · $280/mo`) | Undoes failed orders immediately (within `1 minute`) instead of leaving stock locked and cards charged until `3:00 am`. |
| **Charge timeout · share timed out** | `3 s` (`15%`) | Allows up to `3` tries within the `10 s` checkout budget while keeping the final failure rate well below `1%`. |

---

## Capacity, Failure Rate & Latency Math

### 1. Double-Charge Prevention
* **Retrying as a new charge (Fails):**
  Half of timed-out charges already succeeded. Sending a new charge request causes **`9,214` shoppers** to be charged twice during the `15-minute` slowdown.
* **Using the backup provider (Fails):**
  The backup provider cannot see main-provider charges, so any timed-out charge that went through on the main provider is billed a second time.
* **Retrying with the order's idempotency key (Passes):**
  The provider deduplicates by key, so the number of double-charged shoppers is **`0`**.

### 2. Retry Failure Rate (`< 1%` Limit)
With **`3 s`** timeout, **`15%`** ($0.15$) of individual charge attempts time out. Across **`3` independent tries**:
$$(0.15)^3 = 0.003375 = \mathbf{0.34\%} < 1\%$$
*(By comparison, at `1 s` timeout with `50%` timeout rate, $(0.50)^3 = 12.5\%$, which fails the `< 1%` requirement.)*

### 3. Checkout Latency (`<= 10 s` Limit)
Normal step times:
* Reserve stock: **`0.1 s`**
* Charge card (up to `3` tries at `3 s` timeout each): **`<= 9.0 s`**
* Book courier: **`0.5 s`**

Total worst-case checkout duration with `3 s` timeout:
$$0.1\text{ s} + (3 \times 3.0\text{ s}) + 0.5\text{ s} = \mathbf{9.6\text{ s}} \le 10.0\text{ s}$$
*(By comparison, a `10 s` timeout causes even a single retry to exceed the `10 s` limit, pushing up to `5%` of checkouts over `10 s`.)*

### 4. Monthly Cost Summary
* **Saga Orchestrator (`2 × AWS c7g.large`) + Step Log (`RDS PostgreSQL db.r7g.large`):** **`$280/mo`**
* **Total Monthly Spend:** **`$280/mo`** *(Passes within budget)*

---

## Results
* **No Shopper Charged Twice:** `0` shoppers (passes via `Retry with the order's key`).
* **Failed Orders Undone Within 1 Minute:** Immediate compensating actions (passes via `Undo the finished steps now`).
* **Under 1% Fail or Take Over 10 s:** `~0.34%` fail after 3 tries and worst-case latency is `9.6 s` (passes via `3 s` timeout).
* **Stays Within Budget:** `$280/mo` total spend.