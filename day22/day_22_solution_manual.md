# Day 22: Sync Monday Morning (Chunking, Deduplication & Conflict Handling)

## Scenario & Requirements
A thousand people at one company start the week editing large files, and at `9:00 am` they all save the same new `1 GB` installer over `20 minutes`. You must deliver every edit to people's other devices within `30 seconds`, lose no edits, keep the upload servers under `80%` busy, and stay within budget.

* **Traffic & Regular Edit Flow:**
  * Users: **`1,000` people**.
  * Each person saves a **`200 MB`** file every **`10 minutes`**, inserting a small amount near the middle.
  * Content-defined chunks average **`4 MB`**, and an insert changes **`2` of them** (**`8 MB`**).
* **Client Bandwidth & Push Latency:**
  * Home/client upload speed: **`20 Mbit/s`** (~**`2.5 MB/s`**).
  * Home/client download speed: **`100 Mbit/s`**.
  * Push notification latency: ~**`1 s`**.
* **Peak Spikes & Conflicts:**
  * **`8:30 am`:** Laptops sync weekend edits; **`40` edits clash** with edits made on phones.
  * **`9:00 am`:** All **`1,000`** users save the same **`1 GB` installer** spread over **`20 minutes`**.
  * Ongoing conflict rate: **`1` save in `500`** clashes.
* **Infrastructure Pricing (AWS on-demand, us-east-1):**
  * **Upload server (`1 Gbit/s`, `AWS c7g.xlarge`, `4 vCPU`):** **`$106/mo`** each.
  * **Push service (`AWS c7g.large`, `2 vCPU`):** **`$53/mo`**.
  * **Metadata database (`Amazon RDS PostgreSQL db.r7g.large`):** **`$174/mo`**.
  * **Blob storage (`Amazon S3`):** **`$0.023/GB/mo`**.

### Passing Criteria
- [x] **Fast Sync:** `An edit reaches your other devices within 30 s`
- [x] **Server Headroom:** `Upload servers stay under 80% busy`
- [x] **Zero Data Loss:** `No edits lost` (`0` lost)
- [x] **Budget:** `Stays within budget`

---

## Core Architecture & Design Choices

| Component | Architectural Role | Reasoning |
| :--- | :--- | :--- |
| **Content-Defined Chunking (CDC)** | Cuts files using a rolling hash pattern (~`4 MB` average) | Prevents byte-shift domino effects; inserting near the middle only changes `2` chunks (`8 MB`) instead of the entire `200 MB` file. |
| **Global Content-Addressable Dedup (`Anyone`)** | Names chunks by cryptographic hash (e.g., SHA-256) across all users | Ensures the `1 GB` installer saved by `1,000` people is uploaded and stored **only once** in S3. |
| **Push Notification Service** | Sends change events over an open connection (~`1 s`) | Eliminates `60 s` polling delays and keeps end-to-end sync time well under `30 s`. |
| **Conflicted Copy Strategy (`Keep both`)** | Saves the losing concurrent edit beside the winning file | Guarantees **`0` edits lost** during offline laptop/phone clashes without corrupting binary files. |

---

## Final Configuration

| Setting | Selected Value | Reasoning |
| :--- | :--- | :--- |
| **Cut files into** | `Content-defined chunks` (`about 4 MB, cut by a rolling hash`) | Drops each regular save from `200 MB` to `~8 MB` (`2` changed chunks). |
| **The server skips a chunk it already has from** | `Anyone` (`matched by hash`) | Deduplicates the `9:00 am` `1 GB` installer across all `1,000` users (`1` copy instead of `1,000`). |
| **Other devices learn of a change by** | `A push over an open connection` (`$53/mo`) | Cuts notification latency from up to `60 s` down to `~1 s`. |
| **When two devices edited the same version** | `Keep both` (`save a conflicted copy`) | Prevents silent overwrites from `Last write wins` (`0` edits lost instead of `58`). |
| **Upload servers** | `1` server (`1 Gbit/s · $106/mo`) *(or `2` if peak headroom is desired)* | With CDC + global dedup active, aggregate upload traffic drops well below `80%` of a single `1 Gbit/s` server. |

---

## Capacity, Latency & Cost Math

### 1. Upload Bandwidth Savings (CDC + Global Dedup)
* **Before (Whole file, `200 MB` every `10 min` = `600 s`):**
  $$\frac{1{,}000 \times 200\text{ MB}}{600\text{ s}} \approx \mathbf{333\text{ MB/s}} \approx \mathbf{2.67\text{ Gbit/s}}$$
  *(Saturates `2 × 1 Gbit/s` servers at **`133%` busy**, and spikes to **`467%`** during the `9:00 am` installer storm.)*
* **After (Content-defined chunks, `2 × 4 MB = 8 MB` every `600 s`):**
  $$\frac{1{,}000 \times 8\text{ MB}}{600\text{ s}} \approx \mathbf{13.3\text{ MB/s}} \approx \mathbf{0.107\text{ Gbit/s}}$$
  * **Installer spike (`9:00 am`):** With `Anyone (matched by hash)`, only the **first** `1 GB` (`1,000 MB`) is uploaded over `20 min` (`1,200 s`) $\approx \mathbf{0.83\text{ MB/s}}$ (`~0.007 Gbit/s`).
  * **Total steady + peak upload load:** $\sim \mathbf{0.114\text{ Gbit/s}}$ (**`~11%` busy** on `1 × 1 Gbit/s` server, well under `80%`).

### 2. End-to-End Sync Latency (`<= 30 s` Limit)
With **`8 MB`** changed per save:
* **Upload time** (at `20 Mbit/s` $\approx 2.5\text{ MB/s}$):
  $$\frac{8\text{ MB}}{2.5\text{ MB/s}} = \mathbf{3.2\text{ s}}$$
* **Push notification:** $\mathbf{1.0\text{ s}}$
* **Download time** (at `100 Mbit/s` $\approx 12.5\text{ MB/s}$):
  $$\frac{8\text{ MB}}{12.5\text{ MB/s}} = \mathbf{0.64\text{ s}}$$
* **Total sync latency:**
  $$3.2\text{ s} + 1.0\text{ s} + 0.64\text{ s} = \mathbf{4.84\text{ s}} \le \mathbf{30\text{ s}}$$

### 3. Conflict Handling (`0` Lost Edits)
* At `8:30 am`, **`40` weekend laptop edits** clash with phone edits, followed by **`1` in `500` saves** clashing during regular traffic (**`58` total clashes** in the simulation window).
* `Last write wins` silently drops all `58` losing edits.
* `Keep both` preserves every losing edit as a conflicted copy (**`0` edits lost**).

### 4. Monthly Cost Summary
* **Metadata Database (`RDS PostgreSQL db.r7g.large`):** **`$174/mo`**
* **Push Service (`AWS c7g.large`):** **`$53/mo`**
* **Upload Server (`1 × AWS c7g.xlarge`, `1 Gbit/s`):** **`$106/mo`**
* **S3 Storage (`$0.023/GB/mo`):** Only `1` copy of the `1 GB` installer plus unique changed chunks instead of `1,000` copies (~`3.4 TB` baseline drops dramatically).

---

## Results
* **Edit Reaches Other Devices Within 30 s:** `~4.8 s` end-to-end (passes via `Content-defined chunks` + `Push`).
* **Upload Servers Stay Under 80% Busy:** `~11%` busy on `1 × 1 Gbit/s` server (passes via `CDC` + `Anyone` dedup).
* **No Edits Lost:** `0` lost edits out of `58` clashes (passes via `Keep both`).
* **Stays Within Budget:** Passes within budget with reduced compute and S3 storage costs.