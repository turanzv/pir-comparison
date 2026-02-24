# iSimplePIR Extraction Notes

**Paper:** Incremental Single-Server PIR (2026-030.pdf)
**Authors:** Pengfei Lu, Guangwu Xu, Zengpeng Li, Mei Wang, Haoyu Cui (Shandong University)
**Key table:** Table 2 (page 18) — verified via pdfplumber extract_text()

## iSimplePIR is an Extension, NOT a Standalone Scheme

**Critical distinction:** iSimplePIR is NOT a standalone PIR scheme with its own query protocol. It is an **incremental preprocessing extension for SimplePIR**. The online query protocol (server responds to client's query vector) is identical to SimplePIR. iSimplePIR's new contribution is exclusively the incremental preprocessing mechanism.

Implications for this analysis:
- **Online benchmarks** (server_time ~95 ms, throughput ~10 GB/s at 1 GB): These ARE SimplePIR's numbers. They are NOT unique to iSimplePIR.
- **Incremental update benchmarks** (offline computation 0.77–1.77 s, offline communication 1.26–28.50 MB): These are iSimplePIR's new contribution.
- **Don't compare iSimplePIR's server_time against other schemes as if it were independent.** The ~10 GB/s throughput is SimplePIR's, benchmarked on a slower test machine (Intel i7 @ 3.3 GHz) than other schemes.

## Entry-Level vs Row-Level Granularity

iSimplePIR introduces two preprocessing granularities:

| Granularity | Description | Row-Major | Col-Major |
|-------------|-------------|-----------|-----------|
| **Entry-level** | Updates individual database entries (finest granularity) | Offline comp: 1.70 s, Comm: 1.26 MB | Offline comp: 0.77 s, Comm: 28.50 MB |
| **Row-level** | Updates entire database rows | Offline comp: 1.77 s, Comm: 1.26 MB | Offline comp: 172.45 s, Comm: 120.75 MB |

**Winner for hot-state use:**
- `entry-level-row` (row-major): 1.70 s offline computation, **1.26 MB** offline communication — best for bandwidth-constrained environments
- `entry-level-col` (col-major): **0.77 s** offline computation, 28.50 MB — best for compute-constrained environments

The entry-level variant dominates row-level for column-major storage because entry-level only reprocesses entries in updated columns, while row-level must reprocess entire rows (which in column-major layout are spread across many storage blocks).

## Row-Major vs Column-Major Storage Layout Impact

The storage layout (row-major vs column-major) dramatically affects update cost:

- **Row-major update** (1% of entries are in the same rows): efficient for both entry-level and row-level
- **Column-major update** (1% of entries are spread across columns): catastrophic for row-level (172.45 s) but manageable for entry-level (0.77 s)

For the Ethereum hot-state use case: Ethereum's state trie updates are distributed across the address space (column-major-like distribution in a sorted database). The **entry-level col-major** variant (0.77 s offline computation) is therefore the most relevant benchmark.

## Offline Hint Requirement (NOT Client-Light)

iSimplePIR inherits SimplePIR's offline hint requirement. The underlying SimplePIR protocol requires the client to download a hint before queries can be answered:

- 1 GB database: ~121 MB initial hint download (from YPIR paper Table 2)
- 8 GB database: ~362 MB initial hint download
- 32 GB database: ~724 MB initial hint download

iSimplePIR does NOT eliminate this requirement. What iSimplePIR provides is **incremental hint updates** — after the initial 121 MB download, subsequent database updates require only downloading a small delta (1.26 MB for 1% row-major update). This is very different from client-light schemes (YPIR, VIA, Spiral) that store zero bytes client-side.

**Classification: `offline-hint`** (NOT `client-light`). This is a critical distinction that affects scheme suitability for hot-state deployment.

## iSimplePIR's Incremental Update Mechanism: Applicability to Other Schemes

The paper explicitly states the incremental preprocessing mechanism applies to:
- **SimplePIR** (self)
- **DoublePIR**
- **YPIR** (explicitly stated, same LWE-based preprocessing structure)
- **APIR** (Authenticated PIR)
- **VeriSimplePIR**

For the other schemes in this analysis (SealPIR, MulPIR, OnionPIR, Spiral, Respire, OnionPIRv2, Pirouette, NPIR, VIA): iSimplePIR's mechanism does **not** apply because they use different preprocessing architectures (BFV, RLWE subring embedding, FHE evaluation keys, NTRU, etc.).

## Benchmarking Context

**Hardware:** Intel i7 @ 3.3 GHz, 16 GB RAM, clang++ v18 with -O3, 10-trial averaging.
**Note:** This is significantly slower hardware than most other schemes in this analysis (e.g., Amazon EC2 with 64 vCPUs at 2.9 GHz). The ~10 GB/s throughput for SimplePIR on this hardware is lower than what YPIR paper reports on EC2 (SimplePIR at ~13.6 GB/s). All iSimplePIR benchmarks are on this Intel i7 hardware.

**Scenario:** "1% of a 1 GB database is modified." This is the primary benchmark scenario. Scaling behavior (different update fractions, different database sizes) is shown in Figure 3 (page 18) but not extracted as individual rows due to manual reading of log-scale figures.

## Incremental Communication vs Pirouette's Evaluation Keys

iSimplePIR's incremental offline communication (1.26 MB per 1% update of 1 GB) is fundamentally different from Pirouette's 1.2 GB evaluation keys:
- Pirouette's keys: one-time download, FHE evaluation keys enabling server computation
- iSimplePIR's per-update communication: incremental hint delta, re-downloaded per database update

These are not comparable concepts and should not be conflated in comparisons.

## Provenance

All benchmark data extracted from Table 2, page 18 of 2026-030.pdf using pdfplumber extract_text(). All rows marked `approximated=False` (direct table extraction, no derivation required). Row-level col-major server_time (97.23 ms) calculated from throughput 10.3 GB/s at 1 GB.
