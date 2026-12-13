# Day 4: Pastebin Storage, Caching & Leaked Paste Takedown

## Scenario & Requirements
A Pastebin-like service stores developer logs and snippets, serving them globally with low latency while handling sudden viral traffic spikes and urgent security takedowns.

* **Scale & Storage Profile:** `3,000,000` new pastes/day (`~35 writes/s` average), average size `10 KB` (up to `1 MB` max), `10:1` read-to-write ratio, and a `1 year` retention period.
* **Traffic Profile:** Baseline of `6,000 ordinary reads/s`. At **13:15**, a news site links a paste, causing a viral surge to `300,000 reads/s` (`50x` baseline) that continues even after deletion.
* **Security Incident (14:00):** The paste owner deletes the viral paste because it leaked a password. All screens must stop serving the leaked content within `2 minutes`.
* **App Server (`c7g.xlarge` — $106/mo):** Handles `1,500 requests/s` (`4` instances = `6,000 req/s` total capacity for `$424/mo`). Past capacity, misses queue for `1+ second`.
* **Latency Profile:** A CDN edge hit takes `30 ms`. An origin miss to Virginia adds `150 ms` on average worldwide (`10%` miss rate with 1-year CDN TTL vs. `60%` miss rate with 5-minute TTL).

### Passing Criteria
- [x] **Takedown Speed:** The leaked paste stops being served within `2 minutes` of deletion
- [x] **Server Health:** App servers stay under `80%` busy (`< 4,800 req/s` across 4 nodes)
- [x] **Performance:** Ordinary pastes load in $\le 100\text{ ms}$ on average
- [x] **Cost:** Stays within monthly budget (`$424/mo`)

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Object Storage** | Cheap, durable home for paste text | Stores immutable `10 KB – 1 MB` blobs off the database, preventing DB buffer pool bloat and lowering storage costs. |
| **Database** | Metadata & key lookup | Stores `paste_id` (slug), `storage_key`, `owner_id`, `created_at`, and `expires_at` for fast indexed lookups. |
| **CDN** | Global edge caching | Absorbs the `300,000 reads/s` viral spike at the edge (`30 ms` latency) so origin servers never see the surge. |
| **Cleanup Job** | Background TTL enforcement | Periodically removes expired pastes from metadata and object storage after their `1 year` lifecycle. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **Paste `Cache-Control`** | `s-maxage=31536000, max-age=60` | Allows CDN edges to cache pastes for `1 year` (`90%` hit rate), while capping browser cache at `60 seconds` so readers revalidate within the `2-minute` takedown window (unlike `immutable`, which traps stale copies in browsers). |
| **On Paste Delete** | `Delete it and purge its URL` | Deletes the blob/metadata from origin and invalidates all global CDN edge nodes within seconds. |
| **Deleted Paste `404`** | `CDN keeps it 1 min` (`max-age=60`) | Absorbs the ongoing `300,000 req/s` viral traffic after **14:00** at the CDN edge instead of flooding origin app servers with `404` misses. |
| **App Servers** | `4` instances (`$424/mo`) | Easily handles the `10%` ordinary cache-miss traffic (`600 req/s`) at `10%` utilization without adding extra compute cost. |

---

## Capacity & Latency Math

### 1. Yearly Storage Sizing
$$\text{Daily Storage} = 3{,}000{,}000\text{ pastes} \times 10\text{ KB} = 30{,}000{,}000\text{ KB} = 30\text{ GB/day}$$
$$\text{Yearly Storage} = 30\text{ GB/day} \times 365\text{ days} = \mathbf{10.95\text{ TB/year}}\quad (\approx 10.20\text{ TiB})$$

### 2. Average Latency (CDN Hit vs. Origin Miss)
With a `1-year` CDN TTL (`s-maxage=31536000`), `90%` of ordinary reads hit the CDN (`30 ms`) and `10%` miss to origin (`150 ms`):

$$\text{Weighted Latency (1-yr CDN TTL)} = (0.90 \times 30\text{ ms}) + (0.10 \times 150\text{ ms}) = 27 + 15 = \mathbf{42\text{ ms}} \le 100\text{ ms}$$

By contrast, lowering the CDN TTL to `5 minutes` (`max-age=300`) increases misses to `60%`, breaching the latency target:

$$\text{Weighted Latency (5-min TTL)} = (0.40 \times 30\text{ ms}) + (0.60 \times 150\text{ ms}) = 12 + 90 = \mathbf{102\text{ ms}} > 100\text{ ms}$$

### 3. Origin Compute & Post-Delete Surge Protection
* **Ordinary Miss Load:** $6{,}000\text{ reads/s} \times 0.10\text{ miss rate} = 600\text{ req/s}$ across `4` servers (`6,000 req/s` max capacity) $\rightarrow$ **`10%` utilization** (well under the `80%` threshold).
* **Post-Delete `404` Flood:** Without caching `404` responses, the `300,000 req/s` viral link hits origin at $\frac{300{,}000}{6{,}000} = \mathbf{5{,}000\%}$ capacity (`300%+` saturated). Caching `404`s for `60s` keeps origin load flat.

### 4. Monthly Cost Breakdown
* **4 App Servers (`c7g.xlarge`):** $4 \times \$106 = \mathbf{\$424/\text{mo}}$

---

## Results
* **Leaked Paste Takedown:** `0–1 min` after delete (CDN purged in seconds; browser `max-age=60` expires within `1 min` — passes `< 2 min` requirement).
* **App Server Utilization:** `~10%` steady state, peaking well below the `80%` limit.
* **Ordinary Paste Load Time:** `42 ms` average (passes $\le 100\text{ ms}$ requirement).
* **Monthly Spend:** `$424/mo` (within budget).