# Day 5: URL Shortener Traffic Spike & Gray Failure

## Scenario & Requirements
A URL shortener service experiences a sudden traffic surge when a popular post goes live, combined with a noisy-neighbour disk degradation on one of the application servers.

* **Traffic Profile:** Baseline of `2,000 clicks/s`, spiking to `14,000 clicks/s` between 09:30 and 09:40 (`25%` / `3,500 clicks/s` targeting a single hot link).
* **App Server (`c7g.xlarge` — $106/mo):** Handles `1,000 clicks/s`. Stays under `40 ms` p99 latency below `80%` utilization (`800 clicks/s`); queues sharply above `80%` and times out past `100%`.
* **Gray Failure (10:10 AM):** One server suffers disk degradation (`20 ms` $\rightarrow$ `300 ms` per request, dropping capacity to `150 clicks/s`) while still passing health checks.
* **Database (`db.r7g.xlarge` — $349/mo):** PostgreSQL allows `300` max connections. Every click executes an `INSERT` holding a connection for `10 ms`.
* **Connection Pooling (`c7g.large` — $53/mo):** PgBouncer multiplexes `200` shared PostgreSQL connections across all app servers.

### Passing Criteria
- [x] **Latency:** 99% of redirects complete in $\le 100\text{ ms}$
- [x] **Reliability:** $< 0.1\%$ of clicks fail in any minute
- [x] **Database:** PostgreSQL stays within `300` connections
- [x] **Cost:** Stays within monthly budget

---

## Final Configuration

| Component | Setting | Reasoning |
| :--- | :--- | :--- |
| **Load Balancer** | `Least outstanding` | Routes away from the degraded server at 10:10 AM as its in-flight queue grows, without concentrating the 25% hot key onto one node (`Hash`) or blindly feeding a slow server (`Round robin`). |
| **App Servers** | `18` (or `19`) instances | Keeps per-server utilization below the `80%` latency cliff (`14,000 / 800 = 17.5` $\rightarrow$ `18` servers) and absorbs the capacity loss during the 10:10 AM disk slowdown. |
| **DB Connections** | `Shared PgBouncer` (`200` connections) | Prevents connection exhaustion (`18 × 20 = 360 > 300`) while avoiding per-server pool starvation (`18 × 5 = 90` connections $\rightarrow$ max `9,000 clicks/s`). |

---

## Capacity & Bottleneck Math

### 1. Compute Sizing (80% Utilization Rule)
$$\text{Safe Capacity per Server} = 1,000 \times 0.80 = 800\text{ clicks/s}$$
$$\text{Minimum Servers} = \left\lceil \frac{14,000}{800} \right\rceil = 18\text{ servers}$$

### 2. Database Connection Sizing (Little's Law)
Each `INSERT` holds a connection for $W = 10\text{ ms} = 0.01\text{ s}$, meaning one connection processes $\frac{1000\text{ ms}}{10\text{ ms}} = 100\text{ clicks/s}$.

$$L = \lambda \times W = 14,000\text{ clicks/s} \times 0.01\text{ s} = 140\text{ concurrent connections}$$

* **`5 per server` (`90–95` connections):** Caps throughput at `9,000–9,500 clicks/s`, causing severe queuing and timeouts at the `14,000 clicks/s` peak.
* **`20 per server` (`360–380` connections):** Exceeds PostgreSQL's hard limit of `300` connections.
* **`Shared PgBouncer` (`200` connections):** Supports up to `20,000 clicks/s` while keeping PostgreSQL safely below `300` connections.

### 3. Monthly Cost Breakdown
* **18 App Servers:** $18 \times \$106 = \$1,908/\text{mo}$
* **PostgreSQL RDS:** $\$349/\text{mo}$
* **PgBouncer:** $\$53/\text{mo}$
* **Total:** **$\$2,310/\text{mo}$** *(or **$\$2,416/\text{mo}$** with 19 app servers)*

---

## Results
