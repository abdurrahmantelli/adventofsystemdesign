# Day 9: High-Concurrency Flash Sale & Zero-Oversell Ticketing

## Scenario & Requirements
A high-demand ticketing platform must sell `60,000` seats to `400,000` concurrent fans arriving at `10:00` without ever double-selling a seat, inform every fan in line of the outcome within `4 minutes`, keep checkout response times under `1 second`, and stay within monthly infrastructure budget.

* **Traffic & Inventory Profile:** `60,000` seats allocated on a best-available basis from a single shared inventory count; `400,000` fans arrive simultaneously at `10:00`.
* **Contention & Concurrency Rules:**
  * Without locking (`Read, then write`), two claims reading the count within `5 ms` of each other claim the same seat (`race condition`).
  * `Lock the row` serializes access on a single database row at `25 ms/claim` (`40 claims/s` max).
  * `One conditional update` holds the database row for `5 ms/claim` (`200 claims/s` max).
  * `Count down in memory` (e.g., Amazon ElastiCache `cache.m7g.large` 6 GB executing atomic `DECR`) processes `20,000 claims/s` for `$115/mo`.
* **Orders Database Tiers:**
  * `Standard database` (e.g., Amazon RDS PostgreSQL `db.r7g.large`): writes `500 orders/s` for `$174/mo`.
  * `Large database` (e.g., Amazon RDS PostgreSQL `db.r7g.2xlarge`): writes `2,000 orders/s` for `$698/mo`.
  * *Note:* Upgrading the database increases order write throughput (`orders/s`), but does **not** shorten lock hold duration on a single contended inventory row.
* **Queue Drain Rule:** Once all `60,000` seats sell out, the remaining `340,000` fans in the waiting room immediately receive a sold-out answer. If the waiting room admits fans faster than checkout can claim seats and write orders, requests queue up at checkout and spike latency.

### Passing Criteria
- [x] **No Seat Sold Twice:** `0` double-sold seats (`None`)
- [x] **Fast Line Resolution:** Every fan receives an answer within `4 minutes` (`240 seconds`)
- [x] **Low Checkout Latency:** Checkout responds within `1 second`
- [x] **Cost:** Stays within monthly budget

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Virtual Waiting Room (Rate-Paced Ingress)** | Buffers the `400,000`-fan spike and admits users at a controlled rate (`300 fans/s`) | Prevents checkout and database overload while draining all `60,000` seats in `200 s` (`3 min 20 s`), well inside the `4 min` SLA. |
| **In-Memory Atomic Counter (`DECR`)** | Tracks `seats_left` in RAM (`60,000` down to `0`) via single-threaded atomic decrements | Eliminates the `25 ms` (`40/s`) single-row DB lock bottleneck and prevents `5 ms` read-then-write race conditions at `20,000 claims/s`. |
| **Orders Database (Standard RDS)** | Persists durable order records (`500 orders/s`) for claims returning `seats_left >= 0` | Decouples durable order persistence from hot-row inventory contention; `300/s` ingress stays comfortably below the `500 orders/s` ceiling. |
| **TTL Seat Hold & Checkout Pipeline** | Reserves claimed seats temporarily (`10 min` TTL) and commits final ownership upon payment | Ensures abandoned checkouts automatically release seats back to inventory without manual cleanup or permanent deadlocks. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **How checkout claims a seat** | `Count down in memory` (`20,000/s` · `$115/mo`) | `Read, then write` double-sells seats within `5 ms`. `Lock the row` caps throughput at `40/s` (`25 min` to sell `60,000` seats, failing the `4 min` SLA). `One conditional update` caps throughput at `200/s` (`300 s = 5 min`, also failing the `4 min` SLA). Atomic in-memory `DECR` handles `20,000/s` with zero collisions. |
| **Waiting room lets in, fans a second** | `300/s` | `100/s` takes `600 s` (`10 min`) to sell `60,000` seats (fails `4 min` SLA). `600/s` exceeds the `Standard database` write limit of `500 orders/s`, causing checkout queue buildup (`> 1 s` latency). `300/s` sells out in `200 s` (`< 240 s`) while staying safely under `500 orders/s`. |
| **Orders database** | `Standard database` (`500 orders/s` · `$174/mo`) | Easily absorbs the `300/s` checkout flow (`60%` utilization) without paying `$698/mo` for the `Large database`. |

---

## Capacity, Latency & Cost Math

### 1. Inventory Claim Throughput Comparison (`60,000` Seats)
* **`Lock the row` (`25 ms/claim`):**
  $$\text{Throughput} = \frac{1{,}000\text{ ms}}{25\text{ ms}} = 40\text{ claims/s} \implies \text{Sell-out Time} = \frac{60{,}000}{40} = \mathbf{1{,}500\text{ s}\ (25\text{ min})} \quad (\text{Fails } \le 4\text{ min})$$
* **`One conditional update` (`5 ms/claim`):**
  $$\text{Throughput} = \frac{1{,}000\text{ ms}}{5\text{ ms}} = 200\text{ claims/s} \implies \text{Sell-out Time} = \frac{60{,}000}{200} = \mathbf{300\text{ s}\ (5\text{ min})} \quad (\text{Fails } \le 4\text{ min})$$
* **`Count down in memory` (Atomic `DECR`):**
  $$\text{Throughput} = \mathbf{20{,}000\text{ claims/s}} \quad (\text{Bottleneck removed; bounded only by waiting room pacing})$$

### 2. Waiting Room Pacing & Sell-Out Window (`300 fans/s`)
* **Time to Exhaust `60,000` Seats:**
  $$T_{\text{sellout}} = \frac{60{,}000\text{ seats}}{300\text{ fans/s}} = \mathbf{200\text{ s}\ (3\text{ min } 20\text{ s})} \le 240\text{ s}\ (4\text{ min}) \quad (\text{Passes})$$
* **Database Write Utilization:**
  $$\text{DB Utilization} = \frac{300\text{ orders/s}}{500\text{ orders/s}} = \mathbf{60\%} \quad (\text{No queue buildup; checkout latency } < 1\text{ s})$$

### 3. Monthly Cost Breakdown
* **In-Memory Counter (`cache.m7g.large` 6 GB):** $\$115/\text{mo}$
* **Orders Database (`Standard · db.r7g.large`):** $\$174/\text{mo}$
* **Total Monthly Spend:** $\$115 + \$174 = \mathbf{\$289/\text{mo}}$ *(saves $\$409/\text{mo}$ vs. unnecessary `Large database` upgrade)*

---

## Results
* **Seats Sold Twice:** `0` (`None` — atomic `DECR` guarantees each seat `59,999` down to `0` is claimed once).
* **Max Wait Time in Line:** `3 min 20 s` (`200 s` — passes $\le 4\text{ min}$ requirement for all `400,000` fans).
* **Checkout Response Time:** `< 1 s` throughout the entire sale (`300/s` ingress vs. `500/s` DB write capacity).
* **Monthly Spend:** `$289/mo` (well within budget).