# Day 14: Web Crawler (Politeness, Bloom Filters & Spider Traps)

## Scenario & Requirements
You have `30 days` to crawl `1.2B` pages around the clock without hammering any single site. On `day 3`, the crawler encounters a spam site that acts as a **spider trap**, linking to endless new subdomains of itself. The architecture must keep crawl throughput on target, respect per-site politeness limits, shut down the trap before it wastes resources, fit seen URLs within memory, and stay within budget.

* **Crawl Volume & Site Profile:**
  * Target: `1.2B` pages in `30 days` ($\approx 463\text{ pages/s}$).
  * About `50,000` sites have URLs waiting at any moment; the biggest holds `3%` of all waiting URLs.
  * Politeness rule: No site may receive more than **`1 request/s`**.
* **Fetcher Profile:**
  * Each fetcher (`AWS c7gn.xlarge`, `4 vCPU`, up to `30 Gbit/s`) crawls **`60 pages/s`** and costs **`$182/mo`**.
* **Seen-URL Deduplication Profile:**
  * Each crawled page contains `40` links to check against seen URLs.
  * Starts with `400M` seen URLs and discovers about **`5` new URLs per page** ($\approx 6.4\text{B}$ total distinct URLs without trap; `15.8B+` with trap).
  * Database option (`Amazon RDS PostgreSQL db.r7g.large`): **`12,000 lookups/s`** for **`$174/mo`**.
  * In-memory option (`AWS r7g.2xlarge`, `8 vCPU`, `64 GB`): **`$313/mo`**.
    * Exact set: **`80 bytes`** per URL.
    * Bloom filter: **`10 bits`** per URL (`1%` false positive rate).
* **Spider Trap Profile:**
  * Starts on **`day 3`**.
  * Links to endless new subdomains (`a1.spam.com`, `a2.spam.com`, etc.), each treated as a brand-new hostname.
  * Waiting subdomains double every `6 hours`.

### Passing Criteria
- [x] **Throughput:** `1.2B` pages crawled in `30 days` (`1.2B pages in 30 days`)
- [x] **Politeness:** No site over `1 request/s` (`No site over 1 request a second`)
- [x] **Trap Protection:** Under `5%` of fetches wasted on the trap (`Under 5% of fetches wasted on the trap`)
- [x] **Memory Footprint:** Seen URLs fit in `64 GB` RAM (`Seen URLs fit in 64 GB`)
- [x] **Budget:** Total monthly spend stays within budget (`Stays within budget`)

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Per-Site Politeness Queues (`not_before`)** | Maintains one queue per host with a scheduled release time | Prevents the largest site (`3%` of URLs) from receiving `10.8+ req/s` as happens with a single shared FIFO queue. |
| **8 Parallel Fetchers** | Downloads HTML/content across distributed worker nodes | Provides `480 pages/s` total capacity, clearing the `~463 pages/s` requirement needed to finish within `30 days`. |
| **In-Memory Bloom Filter** | Probabilistic URL deduplication (`10 bits/URL`) | Avoids the `12,000 lookups/s` database bottleneck and shrinks memory usage `64×` compared to an exact hash set (`80 bytes/URL`). |
| **Domain-Level Page Cap (`10k/domain`)** | Halts crawling after `10,000` pages per registrable domain | Neutralizes the subdomain-generating spider trap; a hostname-only cap fails because every generated subdomain looks like a new site. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **The frontier hands out URLs from** | `A queue per site` (`one request every 2 s each`) | Guarantees every site stays at `0.5 req/s` (`<= 1 req/s`) while other fetchers stay busy across the remaining `~50,000` sites. |
| **Fetchers** | `8` fetchers (`480 pages/s · $1,456/mo`) | `6` fetchers (`360/s`) take `~38.5+` days; `8` fetchers finish `1.2B` pages in `~28.9` days (`< 30` days). |
| **Remember seen URLs in** | `A Bloom filter in memory` (`10 bits a URL · $313/mo`) | Exact set overflows to `1,264 GB` on the trap; DB cannot handle `~18,520 lookups/s`. Bloom filter fits all URLs comfortably inside `64 GB`. |
| **Stop crawling a site after** | `10k pages a domain` (`example.com`) | Stops the entire `spam.com` domain at `10k` pages instead of letting infinite subdomains consume `77%` of crawl capacity. |

---

## Capacity, Memory & Cost Math

### 1. Crawl Throughput & Completion Time
* **Target average rate (`30 days` = $2,592,000\text{ s}$):**
  $$\frac{1,200,000,000\text{ pages}}{2,592,000\text{ s}} \approx \mathbf{462.96\text{ pages/s}}$$
* **With `6` fetchers (Fails):**
  $$6 \times 60 = 360\text{ pages/s} \implies \frac{1.2 \times 10^9}{360} \approx \mathbf{38.6\text{ days}} > 30\text{ days}$$
* **With `8` fetchers (Passes):**
  $$8 \times 60 = \mathbf{480\text{ pages/s}} \implies \frac{1.2 \times 10^9}{480} = 2,500,000\text{ s} \approx \mathbf{28.9\text{ days}} \le 30\text{ days}$$

### 2. Politeness (Busiest Site Rate)
* **Single shared queue (Fails):**
  $$360\text{ pages/s} \times 3\% = \mathbf{10.8\text{ req/s}} > 1\text{ req/s}$$
* **Per-site queue (`1` request every `2 s`, Passes):**
  $$\frac{1\text{ request}}{2\text{ s}} = \mathbf{0.5\text{ req/s}} \le 1\text{ req/s}$$

### 3. Seen-URL Lookup Rate & Memory (`64 GB` Limit)
* **Lookup throughput required:**
  $$463\text{ pages/s} \times 40\text{ links/page} \approx \mathbf{18,520\text{ lookups/s}}$$
  *(Exceeds the `12,000 lookups/s` database table limit $\implies$ DB fails.)*
* **Total distinct URLs (trap stopped):**
  $$400\text{M} + (1.2\text{B} \times 5) = \mathbf{6.4\text{B URLs}}$$
* **Exact set in memory (`80 bytes/URL`, Fails):**
  $$6.4 \times 10^9 \times 80\text{ bytes} = \mathbf{512\text{ GB}} > 64\text{ GB}$$
  *(With an unstopped spider trap reaching `15.8B` URLs, memory balloons to **`1,264 GB`**.)*
* **Bloom filter in memory (`10 bits/URL`, Passes):**
  $$\frac{6.4 \times 10^9 \times 10\text{ bits}}{8\text{ bits/byte}} = \mathbf{8.0\text{ GB}} \le 64\text{ GB}$$

### 4. Spider Trap Waste (`< 5%` Limit)
* **No cap or `10k pages a hostname` (Fails):** Subdomains double every `6 hours` and evade hostname caps, wasting **`77%`** of fetches.
* **`10k pages a domain` (Passes):**
  $$\frac{10,000\text{ pages}}{1,200,000,000\text{ pages}} \approx \mathbf{0.0008\%} < 5\%$$

### 5. Monthly Cost Summary
* **Fetchers (`8 × $182/mo`):** `$1,456/mo`
* **Bloom Filter Server (`AWS r7g.2xlarge`, `64 GB`):** `$313/mo`
* **Total Monthly Spend:**
  $$\$1,456 + \$313 = \mathbf{\$1,769/\text{mo}} \quad (\text{Passes within budget})$$

---

## Results
* **1.2B Pages in 30 Days:** Completes in `~28.9 days` (`480 pages/s` via `8` fetchers).
* **No Site Over 1 req/s:** Capped at `0.5 req/s` per site (passes via `A queue per site`).
* **Trap Waste Under 5%:** `~0.0008%` wasted (passes via `10k pages a domain`).
* **Seen URLs Fit in 64 GB:** `~8.0 GB` used (passes via `10 bits/URL` Bloom filter).
* **Monthly Spend:** `$1,769/mo` (passes within monthly budget).