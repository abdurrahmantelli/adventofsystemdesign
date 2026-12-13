# Day 6: Social Media Feed Fan-Out, Hybrid Celebrity Merging & Caching

## Scenario & Requirements
A social media feed service precomputes ready-made feeds for readers on write, while handling extreme fan-out spikes from celebrity accounts and keeping feed load latency and worker utilization within strict limits.

* **Traffic & Fan-Out Profile:** Ordinary accounts post `2,000 times/s`, with an average of `200` followers per account (`400,000 feed inserts/s` baseline).
* **Celebrity Spike (20:30):** An account with `60,000,000` followers publishes a post, creating a massive fan-out backlog if pushed to every follower's feed.
* **Fan-Out Worker (`c7g.xlarge` — $106/mo):** Processes `100,000 inserts/s` (`5` workers = `500,000 inserts/s` baseline capacity for `$530/mo`). Workers must remain **under `80%` busy** so bursts do not cause queue lag.
* **Read Latency Profile:** Opening a ready-made feed takes `20 ms`. Merging each skipped account's recent posts at read time adds `10 ms` from the database (`15 ms` during the rush right after a big post), or `2 ms` when recent posts from big accounts are kept in memory (`Amazon ElastiCache cache.r7g.large`, `13 GB` — `$160/mo`).

### Passing Criteria
- [x] **Delivery Latency:** New posts reach every feed within `60 seconds`
- [x] **Read Latency:** Feeds open in `40 ms` or less
- [x] **Worker Health:** Fan-out workers stay under `80%` busy (`< 80%`)
- [x] **Cost:** Stays within monthly budget

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Fan-Out on Write (Push)** | Precomputes feeds for ordinary accounts | Because reads vastly outnumber writes, pushing post IDs into followers' ready-made feeds at write time keeps normal feed opens fast (`20 ms`). |
| **Hybrid Fan-Out Cutoff** | Skips write-time fan-out for high-follower accounts | Eliminates the "celebrity / hot-key" bottleneck where a single `60M`-follower post stalls workers for `10 minutes`. |
| **Read-Time Merge (Pull)** | Merges skipped accounts when opening a feed | Fetches recent posts from the few skipped accounts a reader follows (`~3` accounts at `>1M` cutoff) and merges them chronologically with the precomputed feed. |
| **In-Memory Celebrity Cache** | Stores recent posts of big accounts in RAM | Cuts per-celebrity read merge overhead from `15 ms` (DB rush) down to `2 ms`, keeping total feed open time well below `40 ms`. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **Skip fan-out for accounts** | `Over 1M followers` (`readers follow ~3`) | Excludes the `60M`-follower spike from write queues (`0 s` delivery lag) while keeping the number of read-time merges per reader low (`~3` accounts). Lower cutoffs (`Over 100k` / `Over 10k` / `Skip everyone`) increase per-reader merges (`~12` to `~40+`) and push read latency past `40 ms`. |
| **Fan-out workers** | `×6` instances (`$636/mo`) | Baseline load is `400,000 inserts/s`. With `5` workers (`500k` capacity), utilization sits right on the `80%` limit (`400k / 500k = 80%`), failing the `< 80%` rule. Scaling to `6` workers (`600k` capacity) lowers utilization to **`66.7%`**. |
| **Celebrities' recent posts** | `Keep them in memory` (`2 ms each · $160/mo`) | Reading `~3` skipped accounts from the database during post-spike rush takes `20 ms + (3 × 15 ms) = 65 ms` (`> 40 ms`). Keeping them in ElastiCache reduces open time to **`26 ms`**. |

---

## Capacity, Latency & Cost Math

### 1. Fan-Out Write Load & Worker Utilization
$$\text{Baseline Fan-Out Rate} = 2{,}000\text{ posts/s} \times 200\text{ followers} = \mathbf{400{,}000\text{ inserts/s}}$$

* **With 5 Workers (`500,000 inserts/s` capacity):**
  $$\text{Utilization} = \frac{400{,}000}{500{,}000} = \mathbf{80.0\%}\quad (\text{Fails strict } < 80\% \text{ requirement})$$
* **With 6 Workers (`600,000 inserts/s` capacity):**
  $$\text{Utilization} = \frac{400{,}000}{600{,}000} = \mathbf{66.7\%} < 80\%\quad (\text{Passes})$$
* **Why `Never skip` fails at 20:30:** A single `60,000,000`-follower post adds $\frac{60{,}000{,}000}{100{,}000} = 600\text{ worker-seconds}$ (`10 minutes` of backlog on saturated workers). Skipping accounts over `1M` followers reduces queue spike to `0 s`.

### 2. Feed Open Latency (`Over 1M followers`, ~3 skipped accounts/reader)
* **Database Read (Fails):**
  $$\text{Open Time (DB Rush)} = 20\text{ ms (ready-made feed)} + (3 \times 15\text{ ms}) = \mathbf{65\text{ ms}} > 40\text{ ms}$$
* **In-Memory Cache Read (Passes):**
  $$\text{Open Time (Memory)} = 20\text{ ms (ready-made feed)} + (3 \times 2\text{ ms}) = \mathbf{26\text{ ms}} \le 40\text{ ms}$$

### 3. Monthly Cost Breakdown
* **6 Fan-Out Workers (`c7g.xlarge`):** $6 \times \$106 = \$636/\text{mo}$
* **Celebrity Post Cache (`cache.r7g.large`):** $\$160/\text{mo}$
* **Total Monthly Spend:** $\$636 + \$160 = \mathbf{\$796/\text{mo}}$

---

## Results
* **Time to Reach Every Feed:** `0 s` steady state with no `20:30` spike (passes `< 60 s` requirement).
* **Time to Open a Feed:** `26 ms` average (passes $\le 40\text{ ms}$ requirement).
* **Workers Busy:** `66.7%` steady state across `6` workers (passes `< 80%` requirement).
* **Monthly Spend:** `$796/mo` (within budget).