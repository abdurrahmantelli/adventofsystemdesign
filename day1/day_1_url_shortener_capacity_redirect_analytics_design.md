# Day 1: URL Shortener Capacity, Redirect & Analytics Design

## Scenario & Requirements
A URL shortener service designed for high-traffic marketing campaigns must generate compact, collision-free short links, redirect users with low latency, and accurately count every click without slowing down the critical redirect path.

* **Write Profile:** `150M` new links/day (`~1,736 writes/s` average).
* **Read Profile:** `20:1` read-to-write ratio (`~3B clicks/day`, `~34,722 reads/s` average).
* **Campaign Burst:** `~8,100 req/s` sudden traffic spikes on hot marketing links.
* **Retention & Storage:** `5 years` retention at `500 B/record` (`~273.75B` total records $\approx 137\text{ TB}$).
* **Redirect Budget:** App/redirect processing must stay under `20 ms`.

### Passing Criteria
- [x] **Analytics Accuracy:** $\ge 99\%$ of clicks counted accurately
- [x] **Latency:** Redirect processing completes in $\le 20\text{ ms}$
- [x] **Availability & Load:** App server load stays below `80%` during spikes
- [x] **Address Space:** Short code space supports 5 years of links without collisions

---

## Final Configuration

| Component | Setting | Reasoning |
| :--- | :--- | :--- |
| **Redirect Status** | `302 Found` (`Cache-Control: private, no-store`) | Prevents browsers from caching the redirect locally so every subsequent click hits the server and gets counted (`301` causes `~71%` click loss). |
| **Short Code Encoding** | `7-char Base62` (`0-9`, `a-z`, `A-Z`) + `KGS` | Provides $3.52\text{T}$ unique IDs (exceeding the $273.75\text{B}$ 5-year requirement) and allocates pre-reserved ID blocks in memory to avoid write-time DB collision checks. |
| **Cache Layer** | `Cache-Aside` + `Coalescing` + `Jittered TTL` | Serves ~95% of reads in `~1 ms`, collapses concurrent cache-miss DB queries into a single request (*singleflight*), and prevents synchronized TTL expiration spikes (*stampede*). |
| **Click Counting** | `Async Queue` + `Batching` + `Idempotency` | Decouples analytics writes from the synchronous `302` redirect path and deduplicates retries via `event_id` in background batch workers. |

---

## Capacity & Bottleneck Math

### 1. Short Code Address Space (`Base62`)
Each character represents $62$ possible values (`10` digits + `26` lowercase + `26` uppercase):

$$\text{Total 5-Year Links} = 150 \times 10^6\text{ links/day} \times 365\text{ days} \times 5\text{ years} = 273.75 \times 10^9\text{ links}$$

* **6 characters:** $62^6 \approx 56.8 \times 10^9$ *(Insufficient — exhausts in ~1 year)*
* **7 characters:** $62^7 \approx 3.52 \times 10^{12}$ *(Provides ~12.8x headroom over 5 years)*

### 2. Storage Sizing (5-Year Retention)
$$\text{Total Storage} = 273.75 \times 10^9\text{ records} \times 500\text{ B} \approx 136.88\text{ TB} \rightarrow \mathbf{137\text{ TB}}$$

### 3. Throughput & Latency Math
* **Average Write Rate:** $\frac{150,000,000}{86,400\text{ s}} \approx 1,736\text{ writes/s}$
* **Average Read Rate ($20:1$):** $1,736 \times 20 \approx 34,722\text{ reads/s}$
* **Read Path Latency:**
  * Cache Hit (`~95%`): `~1 ms` + async queue enqueue (`< 1 ms`) $\rightarrow$ well within the `20 ms` budget.
  * Cache Miss (`~5%`): Protected by **Request Coalescing** so $N$ concurrent requests for an expired hot key execute only **1 DB lookup** instead of $N$.

---

## Architecture Flow

```text
[Client / Browser]
   │  1. GET /2Bi
   ▼
[Load Balancer] ──► [Stateless App Servers] ◄── [Key Generation Service (KGS)]
                       │  │                        (Pre-allocated ID blocks -> Base62)
                       │  │  2. Cache-Aside (Coalescing + Jittered TTL)
                       │  ├──► [Redis Cache] ──(miss)──► [Sharded DB (~137 TB)]
                       │  │
                       │  └──► 3. Async Click Event ───► [Message Queue]
                       │                                        │
                       ▼  4. 302 Found + Location               ▼
                   [Browser] ──► [Target Long URL]      [Batch Workers (Idempotent)]
                                                                │
                                                                ▼
                                                        [Analytics Store]
```

---

## Results
- [x] **Click Counting:** Achieved `> 99%` accuracy by switching from `301` to `302` (`no-store`) with idempotent async queue workers.
- [x] **Latency:** Redirects stayed well below `20 ms` by keeping analytics off the critical path and serving hot links from cache.
- [x] **Stability:** App server load remained under `80%` during `8,100 req/s` bursts using request coalescing and jittered TTLs.