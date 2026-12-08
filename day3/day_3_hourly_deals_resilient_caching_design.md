# Day 3: Hourly Deals & Resilient Caching Design

## Scenario & Requirements
An e-commerce storefront experiences sharp hourly traffic shifts driven by rotating flash deals alongside steady catalog browsing. At `10:42`, a cache node fails permanently for the remainder of the morning. The caching architecture must guarantee zero price-change data loss, immediate price freshness, and database protection within budget.

* **Total Read Traffic:** `50,000 product pages/s` sustained.
  * **Hourly Deals (`60%` / `30,000 reads/s`):** Concentrated on `20,000` active deal products that rotate completely every hour (`10:00` and `11:00`). Each new deal misses once on its first read.
  * **General Catalog (`40%` / `20,000 reads/s`):** Skewed distribution across the broader catalog; the hottest `6 GB` of pages captures `50%` (`10,000 reads/s`), the next `6 GB` captures `25%` (`5,000 reads/s`), and so on.
* **Write & Price Change Rate:**
  * **Baseline Updates:** `300 price changes/s` from sellers.
  * **Deal Rotation Spike:** `+40,000 price changes` in the first minute of each new deal set (`~667 writes/s` extra, totaling `~967 writes/s` during minute `:00`).
* **Infrastructure & Failure Event:**
  * **Cache Nodes:** Amazon ElastiCache `cache.m7g.large` (`6 GB` each at `$115/mo`). Capacity is partitioned across active nodes with no automatic replica failover.
  * **Node Failure (`10:42`):** One `6 GB` cache node dies and is not replaced during the window.
  * **Database Capacity:** Handles at most `7,000 reads and writes/s` combined.

### Passing Criteria
- [x] **Durability:** No price change is lost (`0` lost updates, including during the `10:42` node death)
- [x] **Freshness:** Every new price shows within `5 seconds`
- [x] **Database Protection:** Database stays strictly under `7,000 reads and writes/s`
- [x] **Cost Efficiency:** Total monthly cache node spend stays within budget

---

## Final Configuration

| Component | Setting | Reasoning |
| :--- | :--- | :--- |
| **Write Strategy** | `Cache and database together` (`Write-Through`) | Persists every price update directly to the database immediately while updating the cache synchronously—eliminating the `~18k` lost updates caused by `Write-Back` (`5 min` flush) when a node dies at `10:42`, and ensuring `< 5 s` price visibility (unlike `Write-Around`, which leaves stale cached prices). |
| **Eviction Policy** | `Least recently used` (`LRU`) | Adapts immediately to hourly deal turnovers at `10:00` and `11:00`. `LFU` retains expired deals due to accumulated historical read counts, while `FIFO` evicts active hot pages by age and produces `2×` the cache misses of `LRU`. |
| **Cluster Sizing** | `3 Cache Nodes` (`18 GB` total, `$345/mo`) | Leaves `2` healthy nodes (`12 GB`) after the `10:42` node failure so the cache continues absorbing `75%` of catalog reads plus the active deal working set, keeping database operations safely below `7,000/s`. |

---

## Capacity & Bottleneck Math

### 1. Working Set & Catalog Read Distribution
Total read demand is `50,000 reads/s`, split between hourly deals and the general catalog:

$$\text{Deal Reads} = 50,000 \times 0.60 = 30,000\text{ reads/s}$$

$$\text{Catalog Reads} = 50,000 \times 0.40 = 20,000\text{ reads/s}$$

Under `LRU`, cache capacity absorbs the hottest catalog tiers as follows:
* **First `6 GB` (`1 Node`):** Absorbs `50%` of catalog reads $\rightarrow 10,000\text{ hits/s}$ (`10,000 misses/s` to DB).
* **Second `6 GB` (`2 Nodes` / `12 GB`):** Absorbs an additional `25%` $\rightarrow 15,000\text{ hits/s}$ (`5,000 misses/s` to DB).
* **Third `6 GB` (`3 Nodes` / `18 GB`):** Absorbs an additional `12.5%` $\rightarrow 17,500\text{ hits/s}$ (`2,500 misses/s` to DB).

### 2. Why `2 Nodes` Fail at `10:42` vs. `3 Nodes` Succeeding
* **Starting with `2 Nodes` (`12 GB`, `$230/mo`):**
  * Before `10:42`, catalog misses alone consume `5,000 reads/s` of the `7,000/s` DB budget, leaving only `2,000/s` headroom for writes (`300–967/s`) and cold deal misses (`20,000` cold misses spread across the minute $\approx 333/s$).
  * **At `10:42` (`1 Node` dies $\rightarrow 6\text{ GB}$ left):** Catalog misses jump to `10,000 reads/s`, immediately breaching the `7,000/s` database limit even before counting writes or evicted deal pages.
* **Starting with `3 Nodes` (`18 GB`, `$345/mo`):**
  * **Before `10:42` (`18 GB`):** Catalog misses are `2,500 reads/s` + baseline writes `300/s` = **`2,800 ops/s`** (peaking around `~3,800 ops/s` during `10:00` deal rotation)—well below `7,000/s`.
  * **After `10:42` (`2 Nodes` / `12 GB` surviving):** Catalog misses settle at `5,000 reads/s` + `300 writes/s` = **`5,300 ops/s`** (peaking at `5,000 + 967 + 333 \approx \mathbf{6,300\text{ ops/s}}$ during the `11:00` deal rotation), staying strictly under the **`7,000 ops/s`** ceiling.

### 3. Write Strategy Comparison
| Strategy | Lost Updates on `10:42` Crash | Stale Price Age | DB Write Load |
| :--- | :--- | :--- | :--- |
| **Write-Back (`5 min` flush)** | `~18,000` lost updates | Up to `5 min` (unbounded after crash) | Batched (`< 300/s`) |
| **Write-Around (DB only)** | `0` lost | Stale until evicted (`> 25 min`) | `300–967/s` |
| **Write-Through (Cache + DB)** | **`0` lost** | **`< 1 s` (`\le 5 s` target met)** | **`300–967/s`** |

---

## Architecture Flow

```text
[Shoppers: 50k reads/s]                       [Sellers: 300 writes/s (+40k @ :00)]
   │  (60% Hourly Deals / 40% Catalog)           │
   ▼                                             ▼
[Cache Cluster: 3x 6 GB Nodes (LRU)] ◄─── [Write-Through Path (Sync DB + Cache)]
   │  ├── Normal (18 GB): ~47.5k hits/s          │
   │  └── Post-10:42 (12 GB): ~45k hits/s        │
   │                                             │
   └── Cache Misses (2.5k–5k reads/s) ──► [Database (7,000 ops/s Limit)]
                                           • Normal peak: ~3,800 ops/s
                                           • Post-10:42 peak: ~6,300 ops/s (< 7k)
```

---

## Results
- [x] **Zero Lost Price Changes:** Synchronous `Write-Through` persisted every update directly to the database before acknowledging, keeping lost updates at `0` across the `10:42` node death.
- [x] **Immediate Price Freshness:** Updating the cache inline with the database ensured every price change appeared within `5 seconds` with no stale catalog or deal entries.
- [x] **Database Under `7,000 ops/s`:** `LRU` eviction paired with `3` nodes (`2` surviving after `10:42`) absorbed hourly deal rotations and `75%+` of catalog reads, capping peak DB load at `~6,300 ops/s`.
- [x] **Within Budget:** `3` `cache.m7g.large` nodes (`$345/mo`) satisfied all reliability and throughput targets within the monthly budget.