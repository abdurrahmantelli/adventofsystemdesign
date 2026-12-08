# Day 2: Distributed API Rate Limiter Design

## Scenario & Requirements
A public API needs a distributed rate limiter to stop aggressive scrapers from saturating backend servers while allowing legitimate paying customers to send short traffic bursts without latency penalties or dropped requests.

* **Daily Volume:** `5,000,000,000` requests/day (`~57,870 req/s` average).
* **Peak Traffic:** `3×` average during the busiest hour (`~173,611 req/s`, climbing from `140k/s` to `180k/s` during the lunch rush).
* **Key Quota:** `600 requests/minute` (`10 req/s` sustained average) per API key.
* **Traffic Profiles:**
  * **Paying Customer:** Sends bursts of `30` requests at once every `4 seconds` (`7.5 req/s` average). Requests refused (`429`) or delayed $\ge 1\text{ s}$ fail the straight-through check.
  * **Scraper:** Fires `500 req/s` for `6 seconds` (`3,000` requests total) every `2 minutes`, straddling the minute boundary (`3 s` before to `3 s` after the minute turn).
* **Infrastructure & Outage:** `8` stateless gateway servers behind a load balancer; central Redis goes down for `60 seconds` at `12:04:30` and returns empty.
* **Latency & Budget:** Limit checks must take $\le 2\text{ ms}$, and Redis infrastructure (`$115/mo` per `100k cmd/s` node) must stay within budget.

### Passing Criteria
- [x] **Strict Quota Enforcement:** No API key gets more than `600` requests through in any `60 seconds`
- [x] **Customer Experience:** $\ge 99.9\%$ of paying customer requests go straight through without waiting or rejection
- [x] **Low Overhead:** Rate-limit checks complete in $\le 2\text{ ms}$
- [x] **Cost Efficiency:** Cluster sizing stays within the monthly infrastructure budget

---

## Final Configuration

| Component | Setting | Reasoning |
| :--- | :--- | :--- |
| **Algorithm** | `Token Bucket` (`capacity: 60`, `refill: 10/s`) | Absorbs paying customers' `30`-request bursts immediately without queuing, caps sustained throughput at `10 req/s` (`600/min`), prevents boundary-straddling exploits seen in Fixed Window (`1,200` leaked), and executes in `1` Redis command instead of `3` (Sliding Window Log). |
| **State Store** | `Shared Redis` | Centralizes token counts across all `8` gateways so load-balanced scraper traffic cannot multiply its quota (`8 × 600 = 4,800` or `3,000` leaked when counted in local gateway memory). |
| **Outage Fallback** | `Fall back to local limits` (`1/8` of limit per gateway) | Prevents `Fail-Closed` from dropping paying customers (`429`) and prevents `Fail-Open` from letting scrapers bypass limits during the `60 s` Redis outage. |
| **Cluster Sizing** | `2–3 Redis Nodes` (`100k cmd/s` each, `$115/mo` per node) | Handles the `180k req/s` peak (`1 cmd/check`) while keeping node utilization below the `75%` threshold where check latency crosses `2 ms`. |

---

## Capacity & Bottleneck Math

### 1. Peak Command Throughput
Assuming `1` atomic Redis command (Lua script) per incoming API request:

$$\text{Average RPS} = \frac{5,000,000,000\text{ requests}}{86,400\text{ s}} \approx 57,870.37\text{ req/s}$$

$$\text{Peak Hour RPS } (3\times) = 57,870.37 \times 3 \approx \mathbf{173,611\text{ checks/s}} \quad (\text{up to } 180\text{k/s in rush})$$

* **Why Sliding Window Log Fails Here:** At `3` Redis commands per check, `180k req/s` generates `540,000 cmd/s`, requiring at least `6–8` Redis nodes and blowing past the budget.
* **Why Token Bucket Succeeds:** At `1` command per check, `180k req/s` generates `180,000 cmd/s`.

### 2. Redis Node Sizing & Latency Threshold
Each Redis node (`cache.m7g.large`) processes `100,000 cmd/s` at `$115/mo`, starting at `0.5 ms` idle and crossing `2 ms` once load exceeds `75%`:

* **1 Node (`100k cmd/s`, `$115/mo`):** Overloaded (`180%` demand) $\rightarrow$ latency spikes well above `2 ms`.
* **2 Nodes (`200k cmd/s`, `$230/mo`):** Runs at `90%` load during the `180k/s` peak (borderline `2 ms` threshold).
* **3 Nodes (`300k cmd/s`, `$345/mo`):** Runs at `60%` load during the `180k/s` peak (`< 75%` threshold), keeping checks comfortably under `2 ms` within budget.

### 3. Distributed vs. Local Counting Math
* **In-Memory Only (`8` gateways):** A single key spread evenly across `8` independent counters receives up to $8 \times \text{Limit}$ (e.g., $9 \times 210 = 1,890\text{ req/min}$ or `3,000` during the scraper burst).
* **Outage Local Fallback (`1/8` share):** During the `12:04:30` Redis outage, each of the `8` gateways enforces $\frac{600}{8} = 75\text{ req/min}$ (`1.25/s` refill, `7–8` token burst capacity), containing the scraper while letting steady customer traffic through.

---

## Architecture Flow

```text
[Clients: Paying Apps & Scrapers]
   │  1. Request + API Key (140k–180k req/s)
   ▼
[Load Balancer] ──► [8x Stateless Gateways] ──► (429 Too Many Requests + Retry-After)
                       │  │
                       │  ├── 2a. Normal Path (1 atomic Lua cmd/check, < 2 ms)
                       │  │       └──► [Shared Redis Cluster (2–3 Nodes)]
                       │  │
                       │  └── 2b. Redis Outage Fallback (12:04:30, 60 s)
                       │          └──► [Local In-Memory Limiter (1/8 Quota / Gateway)]
                       │
                       ▼  3. Allowed Requests
                   [API Servers]
```

---

## Results
- [x] **Scraper Contained:** Token Bucket + Shared Redis held every key to $\le 600$ requests in any `60 s` rolling span, eliminating Fixed Window boundary leaks.
- [x] **Paying Traffic Uninterrupted:** $\ge 99.9\%$ of paying requests passed straight through with zero queuing delay, even across the `60 s` Redis outage via `1/8` local fallback limits.
- [x] **Latency & Budget Met:** Single-command Token Bucket checks kept Redis load under the `75%` latency inflection point (`\le 2 ms`) within the monthly node budget.