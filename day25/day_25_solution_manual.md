# Day 25: Keep a Bad Update Small (Staged Rollouts, Auto-Halt & Self-Recovery)

## Scenario & Requirements
Your agent runs on **`500,000` machines**, and this morning two updates go out on the same rollout plan. You must keep the bad update to **`10,000` crashed machines** or fewer, ensure **no machine stays down over `30 minutes`**, deliver the good update to everyone by **`10:00 am`**, and stay within budget.

* **Rollout Schedule:**
  * **`9:00 am` (`Threat update` — good):** Must reach **all `500,000` machines** within **`60 minutes`** (by **`10:00 am`**).
  * **`10:00 am` (`Config file` — bad):** Contains a hidden crash bug that crashes **every machine** that loads it.
* **Propagation & Crash Timing:**
  * Each rollout stage reaches its target machines over **`5 minutes`**.
  * A machine crashes **`1 minute`** after loading the bad config file.
  * **Everyday background crashes:** ~`1` machine in `2,000` each hour (`~250` machines/hour across the fleet), update or not.
* **Detection & Heartbeats:**
  * **Heartbeat every `60 s`:** Crashed machine shows as down after **`5 minutes`** without a heartbeat.
  * **Heartbeat every `10 s`:** Crashed machine shows as down after **`30 s`**.
* **Stopping & Recovery:**
  * **On-call stop:** Stops a rollout about **`40 minutes`** after crashes show (a false alarm takes just as long to check and restart).
  * **Manual recovery (`Push the old config back`):** Crashed machines can't fetch anything; IT fixes them by hand at **`2,000` machines/hour**.
  * **Self-recovery (`Each keeps its last good config`):** A crashed machine boots its last good config on its own **`6 minutes`** after the crash.
* **Infrastructure Pricing (AWS on-demand, us-east-1):**
  * **Rollout service (`AWS c7g.large`, `2 vCPU`):** **`$53/mo`**.
  * **Automatic halt (`AWS c7g.large`, `2 vCPU`):** **`$53/mo`**.
  * **Heartbeat server (`5,000` req/s, `AWS c7g.xlarge`, `4 vCPU`):** **`$106/mo`** each.
    * `60 s` heartbeat needs **`2`** servers (**`$212/mo`**).
    * `10 s` heartbeat needs **`10`** servers (**`$1,060/mo`**).

### Passing Criteria
- [x] **Limited Blast Radius:** `No more than 10,000 machines crash`
- [x] **Fast Recovery:** `No machine stays down over 30 min`
- [x] **Delivery Speed:** `The good update reaches everyone by 10:00`
- [x] **Budget:** `Stays within budget`

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Staged Rollout (`1%, 10%, then everyone`)** | Ships every update to a small canary ring (`5,000` machines) first | Caps the blast radius of the `10:00 am` bad config file at **`5,000` machines** instead of `500,000`. |
| **Short Stage Wait (`5 min` or `15 min`)** | Balances detection window against the `60 min` delivery SLA | Ensures the `9:00 am` good threat update finishes well before `10:00 am` while still leaving time for detection. |
| **Automatic Halt (`Halt at 1% down`)** | Automatically stops the rollout when `1%` of updated machines go down | Eliminates the **`40 min`** on-call reaction delay and avoids false alarms caused by single everyday crashes (`1` in `2,000`). |
| **Local Rollback (`Each keeps its last good config`)** | Reboots crashed machines to their last known good config after `6 min` | Prevents unreachable crashed machines from waiting hours for manual IT fixes (`2,000/h`), keeping downtime well under **`30 min`**. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **Roll out to** | `1%, 10%, then everyone` (`first stage 5,000 machines`) | Limits the bad update to **`5,000`** machines (half of the `10,000` limit). |
| **Wait between stages** | `15 min` *(or `5 min`)* | Delivers the `9:00 am` good update to 100% of the fleet before `10:00 am`. |
| **What stops a rollout** | `Halt at 1% down` (`of updated machines · $53/mo`) | Stops at `50` down machines in the `5,000`-machine canary ring instead of waiting `40 min` for on-call. |
| **Heartbeats** | `Every 60 s` (`2 × 5k/s · $212/mo`) | Sufficient to detect the canary outage within `5 min` without paying for `10` heartbeat servers (`$1,060/mo`). |
| **Getting crashed machines back** | `Each keeps its last good config` (`boots it 6 min after a crash`) | Keeps maximum downtime at **`~6 min`** instead of **`250+ h`** with manual IT recovery. |

---

## Capacity, Latency & Cost Math

### 1. Blast Radius (`<= 10,000` Crashed Machines)
* **Before (`Everyone at once`):**
  $$500{,}000 \text{ machines crash}$$
* **After (`1%, 10%, then everyone`):**
  * **Stage 1 (`1%` canary):**
    $$500{,}000 \times 0.01 = \mathbf{5{,}000\text{ machines}}$$
  * **Auto-halt threshold (`1% down` of updated machines):**
    $$5{,}000 \times 0.01 = \mathbf{50\text{ machines}}$$
  * Everyday background crashes affect $\sim \frac{5{,}000}{2{,}000} \approx \mathbf{2.5\text{ machines/hour}}$, so `1% down` (`50` machines) avoids false alarms while immediately catching the bad config.

### 2. Good Update Delivery Time (`<= 60 min`, by `10:00 am`)
With **`3` stages** (`5 min` rollout per stage) and **`15 min` wait** between stages:
* Stage 1 (`1%`): `09:00 – 09:05` → wait `15 min` (`09:20`)
* Stage 2 (`10%`): `09:20 – 09:25` → wait `15 min` (`09:40`)
* Stage 3 (`100%`): `09:40 – 09:45`
* **Total delivery time:** **`45 min`** (reaches everyone by **`09:45 am`**, before the **`10:00 am`** deadline).

### 3. Recovery & Max Downtime (`<= 30 min`)
* **Before (Manual IT fix at `2,000/h`):**
  $$\frac{500{,}000}{2{,}000\text{ /h}} = \mathbf{250\text{ hours}}$$
* **After (`Each keeps its last good config`):**
  * Every crashed machine automatically reboots its last good config in **`6 minutes`**, staying well under the **`30 min`** limit.

### 4. Monthly Cost Summary
* **Rollout service (`AWS c7g.large`):** **`$53/mo`**
* **Automatic halt (`AWS c7g.large`):** **`$53/mo`**
* **Heartbeat servers (`2 × AWS c7g.xlarge`, `60 s` interval):** **`$212/mo`**
* **Total monthly cost:**
  $$\$53 + \$53 + \$212 = \mathbf{\$318\text{/mo}}$$
  *(Avoids the `10 s` live heartbeat option, which requires `10` servers / `$1,060/mo`.)*

---

## Results
* **No More Than 10,000 Machines Crash:** `5,000` max crashed (passes via `1%, 10%, then everyone` + `Halt at 1% down`).
* **No Machine Stays Down Over 30 min:** `~6 min` max downtime (passes via `Each keeps its last good config`).
* **Good Update Reaches Everyone by 10:00:** Reaches 100% by `09:45` (passes via `15 min` stage wait).
* **Stays Within Budget:** `$318/mo` (passes using `60 s` heartbeats instead of `10 s`).