# Day 10: Low-Latency Autocomplete & Real-Time Trend Spikes

## Scenario & Requirements
A search autocomplete platform handles a baseline of `4,000 searches/s`. At noon (`12:00 pm`), a storm is named `"storm selma"`, and over 6 minutes an additional `2,000 searches/s` start typing it (`6,000 searches/s` peak). The system must display suggestions within `200 ms` of a typing pause, surface `"storm selma"` in suggestions within `10 minutes`, keep every shard below `80%` utilization, and stay within the monthly infrastructure budget.

* **Traffic & Query Profile:**
  * Baseline load: `4,000 searches/s`; Peak load after noon: `6,000 searches/s` (`+2,000 searches/s` for `"storm selma"`).
  * Average search length: `8 letters`.
  * Client request rate:
    * `On every letter`: `8 requests/search` (`48,000 req/s` at peak).
    * `After a 100 ms pause`: `3 requests/search` (`18,000 req/s` at peak).
    * `After a 1 s pause`: `1.5 requests/search` (`9,000 req/s` at peak, but adds `1,000 ms` wait time).
* **Latency & Freshness Rules:**
  * Total suggestion latency must stay $\le 200\text{ ms}$ counting the typing pause, `40 ms` of network transit, and shard processing time.
  * `"storm selma"` must appear in suggestions within `10 minutes` of being named at noon.
* **Shard Capacity & Partitioning Rules:**
  * Each suggestion shard (e.g., AWS `r7g.xlarge`, 4 vCPU, 32 GB RAM) serves up to `3,000 req/s` for `$156/mo`.
  * Above `80%` busy (`> 2,400 req/s`), requests begin to queue and latency spikes past `200 ms`.
  * `First letter`: `"s"` alone accounts for `16%` of baseline traffic plus the `"storm selma"` surge, causing severe hot-sharding (`> 700%`).
  * `Ranges by traffic, busiest copied`: Sized from **last week's** traffic, so an unexpected viral prefix (`"st..."`) overwhelms its static range (`253%` busy).
  * `Hash of the prefix`: Spreads prefixes uniformly across all shards (`even, every prefix apart`), absorbing sudden viral spikes.
* **Trend Ingestion Tiers:**
  * `The weekly rebuild`: Updates next Sunday (`> 10 min`, fails freshness SLA).
  * `Updating the live trie`: Costs `4 lookups'` work per search across shards, saturating shard CPU.
  * `A trending counter` (e.g., Amazon ElastiCache `cache.m7g.large`, 6 GB): Merges rising searches in `~3 minutes` for `$115/mo`.

### Passing Criteria
- [x] **Low Suggestion Latency:** Suggestions show within `200 ms` of a pause
- [x] **Real-Time Trend Freshness:** `"storm selma"` shows within `10 min`
- [x] **Balanced Shard Load:** No shard over `80%` busy
- [x] **Cost:** Stays within monthly budget

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Client Debouncing (`100 ms` pause)** | Coalesces rapid keystrokes into `~3 requests/search` instead of `8` | Cuts peak request rate by `62.5%` (`48k req/s` $\to$ `18k req/s`) while leaving `60 ms` of shard processing headroom inside the `200 ms` SLA (`100 ms` pause + `40 ms` network). |
| **Precomputed Top-5 Trie Nodes** | Stores top-5 query suggestions directly on each prefix node | Enables $O(L)$ pointer traversal lookups without scanning or sorting subtrees at query time. |
| **Prefix-Hash Sharding (`Hash of the prefix`)** | Distributes every prefix uniformly across all shards | Eliminates hot-sharding on `"s"` (`First letter`) and prevents viral `"storm selma"` traffic from overloading a static `Ranges by traffic` partition (`253%` busy). |
| **In-Memory Trending Counter (`ElastiCache`)** | Tracks short-window rising queries and merges them at read time | Surfaces `"storm selma"` in `~3 min` (well under the `10 min` SLA) without adding `4 lookups/search` of live-trie write contention. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **The browser asks for suggestions** | `After a 100 ms pause` (`3 requests a search`) | `On every letter` generates `48,000 req/s` and overwhelms shards. `After a 1 s pause` adds `1,000 ms` wait time, immediately failing the `200 ms` latency SLA. `100 ms` pause balances low QPS (`18,000 req/s`) with sub-`200 ms` responsiveness. |
| **New searches reach suggestions by** | `A trending counter` (`about 3 min` · `$115/mo`) | `The weekly rebuild` misses the `10 min` SLA. `Updating the live trie` adds `24,000` extra lookup units/s (`6,000 searches/s × 4`), pushing shards past `80%`. `A trending counter` meets the `10 min` window in `3 min` for `$115/mo`. |
| **Split the tries by** | `Hash of the prefix` (`even, every prefix apart`) | Both `First letter` (`704%` busy) and `Ranges by traffic, busiest copied` (`253%` busy, sized from last week's traffic) concentrate `"storm selma"` prefixes onto too few shards. Hashing spreads `"s"`, `"st"`, `"sto"`, `"stor"`, and `"storm"` across all shards evenly. |
| **Suggestion shards** | `9 shards` *(or `8–10 shards`)* (`3k req/s` each · `$156/mo`) | At `18,000 req/s` peak, `8 shards` sit at `75%` (`2,250 req/s`), right below the `80%` (`2,400 req/s`) queuing threshold; `9 shards` (`66.7%` busy) provides clean headroom against hash variance while staying under budget. |

---

## Capacity, Latency & Cost Math

### 1. Peak Request Throughput (`After a 100 ms pause`)
* **Peak Search Volume:**
  $$4{,}000\text{ searches/s (baseline)} + 2{,}000\text{ searches/s (storm surge)} = \mathbf{6{,}000\text{ searches/s}}$$
* **Peak Autocomplete QPS:**
  $$6{,}000\text{ searches/s} \times 3\text{ requests/search} = \mathbf{18{,}000\text{ req/s}}$$

### 2. Shard Sizing & Utilization (`80%` Safe Ceiling)
* **Safe Capacity per Shard (`r7g.xlarge`):**
  $$3{,}000\text{ req/s} \times 0.80 = \mathbf{2{,}400\text{ req/s max before queuing}}$$
* **Minimum Shards Required:**
  $$\frac{18{,}000\text{ req/s}}{2{,}400\text{ req/s/shard}} = \mathbf{7.5\text{ shards}} \implies \mathbf{9\text{ shards}}\text{ (recommended safety margin)}$$
* **Per-Shard Utilization at `9 Shards`:**
  $$\text{Load per Shard} = \frac{18{,}000}{9} = 2{,}000\text{ req/s} \implies \text{Utilization} = \frac{2{,}000}{3{,}000} = \mathbf{66.7\%} < 80\% \quad (\text{Passes})$$

### 3. End-to-End Latency Budget (`<= 200 ms`)
* **Client Debounce Wait:** $100\text{ ms}$
* **Network Round-Trip:** $40\text{ ms}$
* **Shard Lookup + Trend Merge (`< 80%` busy, unqueued):** $\sim 5\text{–}15\text{ ms}$
* **Total p99 Latency:**
  $$100\text{ ms} + 40\text{ ms} + 10\text{ ms} \approx \mathbf{150\text{ ms}} \le 200\text{ ms} \quad (\text{Passes})$$

### 4. Monthly Cost Breakdown (`9 Shards` + `Trending Counter`)
* **Suggestion Shards (`9 × r7g.xlarge`):** $9 \times \$156/\text{mo} = \$1{,}404/\text{mo}$ *(or $\$1{,}248/\text{mo}$ at `8 shards`)*
* **Trending Counter (`cache.m7g.large` 6 GB):** $\$115/\text{mo}$
* **Total Monthly Spend:** $\$1{,}404 + \$115 = \mathbf{\$1{,}519/\text{mo}}$ *(or $\mathbf{\$1{,}363/\text{mo}}$ with `8 shards`)*

---

## Results
* **Suggestions Latency (p99):** `~150 ms` (`<= 200 ms` — passes with zero request timeouts).
* **Time to Surface `"storm selma"`:** `3 min` (`<= 10 min` — passes via `A trending counter`).
* **Busiest Shard Utilization:** `~67%–75%` (`<= 80%` — passes via `Hash of the prefix` + `8–9 shards`).
* **Monthly Spend:** `$1,363/mo` – `$1,519/mo` (within monthly budget).