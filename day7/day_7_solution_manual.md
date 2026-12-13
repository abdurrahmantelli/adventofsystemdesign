# Day 7: Real-Time Chat Delivery, Message Ordering & Offline Presence

## Scenario & Requirements
A real-time group chat service must reliably deliver every message in exact chronological order to a mobile user riding the subway through intermittent dead zones (`8:05–8:08` and `8:12–8:16`), detect when they go offline within `90 seconds`, and stay within monthly infrastructure budget.

* **Traffic & Concurrency Profile:** At rush hour, `3,000,000` phones are online simultaneously. The app processes `3,000,000,000` (`3B`) messages per month (`20%` targeted at phones currently showing offline).
* **Chat Server (`c7g.xlarge` — $106/mo):** Holds up to `100,000` concurrent connections and processes up to `5,000 heartbeats/s`. Fleet size is determined by whichever bottleneck (`connections` or `heartbeats/s`) requires more servers.
* **Presence & Failure Detection:** Phones entering tunnels drop signal abruptly without sending a disconnect frame. The server continues writing to a dead socket until it misses **2 consecutive heartbeats**, at which point it marks the user offline.
* **Storage & Push Costs:** Persistent message storage (e.g., DynamoDB on-demand: `$0.625/M` writes, `$0.125/M` reads) costs `$2,250/mo` (`3B × $0.75/M`). Mobile push notifications (e.g., Amazon SNS: `$0.50/M` pushes) cost `$300/mo` (`3B × 20% × $0.50/M`), though OS push services retain only the **latest** notification while a device has no signal.

### Passing Criteria
- [x] **Zero Message Loss:** Every message reaches Ben (`0 of 24 lost`)
- [x] **Strict Ordering:** Ben sees all messages in the exact order they were sent
- [x] **Offline Detection:** Ben shows offline within `90 seconds` of losing signal
- [x] **Cost:** Stays within monthly budget

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Store-and-Sync Persistence** | Writes every message to durable storage before delivery and syncs on reconnect | Prevents silent drops when writing to dead tunnel sockets (`8:05–8:08`, `8:12–8:16`) and avoids push-notification overwriting where only the latest payload survives offline gaps. |
| **Per-Chat Sequence Numbers** | Stamps monotonically increasing server IDs per conversation | Eliminates ordering bugs caused by client clock skew (Cara's phone clock is `90 s` fast) and variable network arrival times. |
| **Heartbeat Liveness Monitor** | Detects abrupt connection drops via periodic client pings | Balances fast offline detection (`2 missed beats ≤ 90 s`) against CPU/server fleet cost (`heartbeats/s`). |
| **Session Registry (Routing)** | Maps online user IDs to their active chat server | Allows any chat server to forward messages directly to the recipient's connection host without cluster-wide broadcasting. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **When a message for Ben arrives** | `Store it, then deliver` (`$2,250/mo`) | `Relay it and forget` loses `8` messages written to dead sockets before Ben is marked offline. `Relay, or push the text` loses messages sent *before* the 2-heartbeat offline cutoff and overwrites intermediate pushes while Ben is in the tunnel. Durable storage guarantees `0` lost messages via post-reconnect sync. |
| **Ben's app orders messages by** | `Server sequence number` (`one counter per chat`) | `Sender's phone clock` misorders messages because Cara's device clock runs `90 s` fast. `When they reach Ben` misorders messages delayed by network jitter or concurrent arrival during the `2 s` reconnect fetch. |
| **Heartbeat every** | `30 s` (`30 servers` · `$3,180/mo`) | With a 2-missed-heartbeat threshold, `30 s` marks Ben offline in `~60 s` (passing the `≤ 90 s` requirement). `2 min` takes up to `4 min` (fails offline SLA), while `10 s` spikes heartbeat load to `300,000 beats/s`, doubling the server fleet to `60` servers (`$6,360/mo`) and exceeding budget. |

---

## Capacity, Detection & Cost Math

### 1. Chat Server Fleet Sizing (`3,000,000` Concurrent Phones)
* **Connection Bottleneck:**
  $$\text{Servers}_{\text{conn}} = \frac{3{,}000{,}000\text{ phones}}{100{,}000\text{ phones/server}} = \mathbf{30\text{ servers}}$$
* **Heartbeat Bottleneck at `30 s` Interval:**
  $$\text{Heartbeat Rate} = \frac{3{,}000{,}000\text{ phones}}{30\text{ s}} = \mathbf{100{,}000\text{ beats/s}}$$
  $$\text{Servers}_{\text{hb}} = \frac{100{,}000\text{ beats/s}}{5{,}000\text{ beats/s/server}} = \mathbf{20\text{ servers}}$$
* **Active Fleet Size:**
  $$\text{Total Servers} = \max(30, 20) = \mathbf{30\text{ servers}}$$
  *(Note: Choosing `10 s` heartbeats increases load to `300,000 beats/s`, forcing $\frac{300{,}000}{5{,}000} = 60\text{ servers}$ and doubling compute spend.)*

### 2. Offline Detection Window (`2` Missed Heartbeats)
* **At `30 s` interval:** Worst-case detection after signal loss is $\approx 2 \times 30\text{ s} = \mathbf{60\text{ s}} \le 90\text{ s}$ *(Passes)*.
* **At `2 min` interval:** Worst-case detection is $\approx 2 \times 120\text{ s} = \mathbf{240\text{ s}} > 90\text{ s}$ *(Fails)*.

### 3. Monthly Cost Breakdown
* **Chat Servers (`30 × c7g.xlarge`):** $30 \times \$106 = \$3{,}180/\text{mo}$
* **Message Storage (`3B` writes + `3B` reads):** $\frac{3{,}000{,}000{,}000}{1{,}000{,}000} \times (\$0.625 + \$0.125) = \$2{,}250/\text{mo}$
* **Total Monthly Spend:** $\$3{,}180 + \$2{,}250 = \mathbf{\$5{,}430/\text{mo}}$

---

## Results
* **Messages Delivered:** `24 of 24` delivered (`0` lost across both tunnel outages).
* **Message Order:** `100%` in sent order (`0` out-of-order messages despite Cara's `+90 s` clock skew).
* **Offline Detection Time:** `~60 s` after losing signal (passes $\le 90\text{ s}$ requirement).
* **Monthly Spend:** `$5,430/mo` (within budget).