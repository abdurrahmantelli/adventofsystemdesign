# Day 12: Video Streaming, ABR & CDN Premiere Scaling

## Scenario & Requirements
A video streaming platform launches a major premiere on Friday at `9:00 pm`, where `2,000,000` viewers press play within two minutes. The delivery architecture must handle the sudden thundering-herd spike, adapt to varying viewer connection speeds without stalling, start playback quickly, protect the origin server from bandwidth exhaustion, and stay within the monthly budget.

* **Premiere Traffic & Viewer Profile:**
  * Before `9:00 pm`: `6,000` viewers watch the trailer (already cached on every CDN edge server).
  * At `9:00 pm`: `2,000,000` viewers press play within two minutes. During the first three minutes, players fill their buffers and fetch segments twice as fast as playback.
  * Network distribution:
    * `50%` on `20 Mbps` fast wifi
    * `30%` on `5 Mbps` home broadband
    * `20%` on `2 Mbps` phones
* **Adaptive Bitrate (ABR) & Playback Rules:**
  * A player picks the best video version that fits within `80%` of its connection speed.
  * If a version exceeds the connection speed, the player stalls for the gap (e.g., a `2 Mbps` phone on a `6 Mbps` video stalls two-thirds of the time).
  * Playback starts on the smallest version once its first whole segment arrives, after `1 s` of setup. The start-time check measures a `2 Mbps` phone.
* **Origin & CDN Rules:**
  * Origin maximum egress capacity: `40 Gbps`. Without a CDN, origin serves every viewer directly and slows all downloads once traffic exceeds `40 Gbps`.
  * Without an Origin Shield (`No shield`), all `3,000` CDN edge servers fetch every version directly from the origin (spiking to `72 Gbps` in the baseline test).
  * With an Origin Shield (`Edge and origin shield`), the shield fetches each version once from the origin and feeds all `3,000` edge servers.
* **Monthly Cost Rules (AWS `us-east-1` list prices):**
  * Viewers watch `2,000,000` hours a month (`1` hour at `1 Mbps` = `0.45 GB`; average `3 Mbps` = `2.7 PB/month`).
  * **Egress:** CloudFront charges `$0.085` down to `$0.02/GB` (`~$81,670/mo` at `2.7 PB`). Serving directly from origin costs `$0.09` down to `$0.05/GB` (`~$138,800/mo`).
  * **Request fees (`$0.01` per `10,000` requests):** `2 s` segments = `$3,600/mo`; `6 s` segments = `$1,200/mo`; `10 s` segments = `$720/mo`.
  * **Origin Shield:** `~$18/mo` additional request cost.
  * **Storage (`20,000`-hour catalog in S3):** `1080p only` = `$1,242/mo`; `720p and 1080p` = `$1,863/mo`; `All five versions` (`0.5` to `6 Mbps`) = `$2,484/mo`.

### Passing Criteria
- [x] **Stall Rate:** Viewers stall under `1%` of watch time (`Viewers stall under 1% of the time`)
- [x] **Start Time:** Playback starts within `3 s` (`Playback starts within 3 s`)
- [x] **Origin Protection:** Origin sends under `40 Gbps` (`Origin sends under 40 Gbps`)
- [x] **Budget:** Total monthly delivery, request, shield, and storage spend stays within budget (`Stays within budget`)

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **CDN Edge (`3,000` servers)** | Terminates viewer connections and serves cached video segments near users | Offloads `8.4 Tbps` peak viewer traffic from the origin and reduces egress costs (`$0.085–$0.02/GB` vs `$0.09–$0.05/GB`). |
| **Origin Shield (`Edge and origin shield`)** | Acts as a centralized intermediate caching layer between `3,000` edge servers and the origin | Collapses duplicate cache-miss fetches so the origin serves each segment once, dropping peak origin egress from `72 Gbps` to well under `40 Gbps` for `~$18/mo`. |
| **ABR Ladder (`All five versions`)** | Stores five bitrates (`0.5 Mbps` to `6 Mbps`) in S3 | Enables `20 Mbps` wifi (`1080p`), `5 Mbps` broadband (`720p`), and `2 Mbps` phones (`480p` / lower) to play smoothly without stalling (`0%` stalls). |
| **Short Segments (`2 s`)** | Splits every video version into `2`-second immutable files | Allows fast ABR switching and keeps startup time on a `2 Mbps` phone at `1.5 s` (`< 3 s` limit). |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **Serve the video from** | `Edge and origin shield` (`CDN prices · ~$18/mo more`) | `Origin only` hits the `40 Gbps` ceiling and costs `$138,800/mo`. `CDN edge` with `No shield` allows `3,000` edges to fetch directly from origin (`72 Gbps` spike). Adding the Origin Shield collapses fetches and keeps origin safely below `40 Gbps`. |
| **Versions to choose from** | `All five versions` (`0.5 to 6 Mbps · $2,484/mo stored`) | `1080p only` (`6 Mbps`) forces `2 Mbps` phones to stall two-thirds of the time. Keeping all five versions lets every tier fit within `80%` of its connection speed. |
| **Segment length** | `2 s` (`$3,600/mo`) | Ensures the first whole segment downloads rapidly on a `2 Mbps` phone so playback begins in `1.5 s` (`1 s` setup + download), comfortably under the `3 s` target. |

---

## Capacity, Latency & Cost Math

### 1. Adaptive Bitrate Selection (`80%` Rule)
* **Fast Wifi (`20 Mbps`, `50%` of viewers):**
  $$20\text{ Mbps} \times 0.80 = 16\text{ Mbps budget} \implies \text{picks }\mathbf{1080\text{p (6 Mbps)}}$$
* **Home Broadband (`5 Mbps`, `30%` of viewers):**
  $$5\text{ Mbps} \times 0.80 = 4\text{ Mbps budget} \implies \text{picks }\mathbf{720\text{p (3 Mbps)}}$$
* **Phones (`2 Mbps`, `20%` of viewers):**
  $$2\text{ Mbps} \times 0.80 = 1.6\text{ Mbps budget} \implies \text{picks }\mathbf{480\text{p (1.5 Mbps)}}$$

### 2. Startup Time Check (`2 Mbps` Phone)
* **Setup overhead:** `1.0 s`
* **First segment (`2 s` duration on smallest `0.5 Mbps` version):**
  $$\text{Segment size} = 0.5\text{ Mbps} \times 2\text{ s} = 1.0\text{ Mb}$$
  $$\text{Download time at 2 Mbps} = \frac{1.0\text{ Mb}}{2\text{ Mbps}} = 0.5\text{ s}$$
* **Total Time to Start:**
  $$1.0\text{ s} + 0.5\text{ s} = \mathbf{1.5\text{ s}} < 3.0\text{ s} \quad (\text{Passes})$$

### 3. Origin Bandwidth Protection
* **Without Shield (`No shield`):** `3,000` edge servers independently fetch segments during the premiere spike, pushing origin egress to **72 Gbps** (`> 40 Gbps` — **Fails**).
* **With Origin Shield (`Edge and origin shield`):** Each version/segment is fetched once from the origin and distributed from the shield cache to all edge nodes, keeping origin egress strictly **under 40 Gbps** (**Passes**).

### 4. Monthly Cost Summary
* **CloudFront Egress (`~2.7 PB/mo` at `3 Mbps` avg):** `~$81,670/mo` *(or scaled to actual tier mix)*
* **S3 Storage (`20,000` hours, `5` versions):** `$2,484/mo`
* **CloudFront Request Fees (`2 s` segments):** `$3,600/mo`
* **Origin Shield Request Fee:** `~$18/mo`
* **Baseline Total (with `No shield` shown in UI):** `$114,754/mo` $\to$ With Origin Shield: `~$114,772/mo` (**Passes** within budget).

---

## Results
* **Time Spent Stalled:** `0%` (`< 1%` — passes via `All five versions` ABR ladder).
* **Time to Start Playing (`2 Mbps` phone):** `1.5 s` (`< 3 s` — passes via `2 s` segments + smallest-version start).
* **Peak Origin Egress:** `< 40 Gbps` (passes via `Edge and origin shield`; eliminates the `72 Gbps` spike).
* **Monthly Spend:** `~$114,772/mo` (passes within monthly budget; `~$18/mo` shield overhead prevents origin saturation).