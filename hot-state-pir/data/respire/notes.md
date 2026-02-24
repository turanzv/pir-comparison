# Respire Data Extraction Notes

**Source Paper:** "RESPIRE: High-Rate PIR for Databases with Small Records"
**Authors:** Alexander Burton, Samir Jordan Menon, David J. Wu
**File:** kickstart/hotPIR/2024-1165-2.pdf
**Extracted:** 2026-02-22

## Fresh Re-Extraction for Hot-State Analysis

This is a **fresh extraction** focused on update metrics and small-DB data, **not copied from v1.0**. The v1.0 Respire extraction (from high-throughput-pir/data/respire/) focused on high-throughput characteristics for large databases. This Phase 6 extraction emphasizes:

1. **Update-related metrics**: Preprocessing times (which equal full rebuild costs)
2. **Small-DB benchmarks**: 256 MB, 1 GB, 8 GB (vs v1.0's focus on larger sizes)
3. **Batch query support**: Table 2 batch benchmarks not extracted in v1.0
4. **Client storage requirements**: Detailed classification for hot-state use cases

## What Was Extracted

**Construction Features (features.yaml):**
- Server model: single-server
- Preprocessing: server-side database packing into ring elements with NTT transformation
- Cryptographic assumptions: RLWE, circular security for key-switching matrices
- Database model: (1 + v2 + v3)-dimensional hypercube with record packing
- Key innovation: Ring switching for compression (leveraging subrings), dimension reduction
- Batch query support: Single-client batching via probabilistic batch codes
- Performance characteristics: 200-400 MB/s throughput, 5.9× communication reduction vs Spiral
- Response compression: 3.9× query reduction, 10× response reduction vs Spiral
- Optimized for small records (256 bytes)

**Benchmarks (benchmarks.csv):**
- Table 1 (p.19): Single-query performance for 256 MB, 1 GB, 8 GB databases
- Table 2 (p.21): Batch query performance (batch sizes 32 and 256) for 256 MB and 1 GB
- 7 data points total
- DB sizes: 256 MB (2^20 × 256B), 1 GB (2^22 × 256B), 8 GB (2^25 × 256B)
- Entry size: 256 bytes (only size benchmarked - paper's focus)
- Query sizes: 4.1 KB (single), 7.7 KB (single, 1GB), 14.8 KB (single, 8GB), 67-513 KB (batched)
- Response sizes: 2.0 KB (single), 31.8-234 KB (batched)
- Offline communication (client-specific public parameters): 3.9 MB (single-query), 4.6 MB (batch)
- Throughput: 204-393 MB/s for single queries
- Hardware: AWS EC2 r7i.8xlarge (Intel Xeon Platinum 8175M, 32 GB RAM)

**Update Support:**
- No incremental update mechanism
- Server preprocessing (SetupDB) packs database records into ring elements and applies NTT
- Preprocessing time: 16.8s for 256 MB, 569s for 8 GB (scales linearly with DB size)
- Any database change requires full re-preprocessing
- Client storage: 3.9-4.6 MB client-specific public parameters (reusable across queries for same client)

## What Was Skipped

**Not Reported:**
- Small-entry benchmarks (<256 bytes): Paper focuses exclusively on 256-byte records
- Large-entry benchmarks (>256 bytes): Paper is optimized for small records; large records mentioned as less suitable
- Very small DBs (≤128 MB): Smallest reported is 256 MB
- Very large DBs (>8 GB): No benchmarks beyond 8 GB reported
- Incremental update costs: No discussion of partial updates
- Per-query preprocessing breakdown: Only total preprocessing time given
- Amortized update cost per mutation: Not calculated or reported

**Out of Scope:**
- Asymptotic complexity: Reported in paper but not extracted per Phase 6 guidelines
- Security parameter tuning: Extensive discussion in Section 4.1 and Appendix E but not benchmark data
- Formal proofs: Appendices A-D contain security proofs (out of scope for empirical extraction)
- Microbenchmark breakdowns: Figures 6, 8 show component costs but not extractable as discrete data points
- Comparison to hint-based schemes (SimplePIR, YPIR): Reported in Table 1 but those schemes require offline hints (out of scope for client-light focus)

## Extraction Decisions

**Fresh Re-Extraction Rationale:**
The v1.0 extraction (2024) focused on Respire as a high-throughput scheme for large databases. Phase 6 requires re-extracting with a hot-state lens:
- **Update metrics**: v1.0 did not extract preprocessing times; these are critical for hot-state (preprocessing = full rebuild cost)
- **Small-DB focus**: v1.0 emphasized larger DBs; hot-state cares about ≤1 GB
- **Batch support**: v1.0 did not capture batch query capabilities
- **Client storage detail**: v1.0 classified as "client-light" but didn't quantify public parameter size

**Preprocessing as Update Cost:**
Section 4.2 (p.20) reports "Server preprocessing" times: 16.8s for 256 MB, 569s for 8 GB. This is the SetupDB algorithm that packs database records into ring elements. Since Respire has no incremental update mechanism, any database change requires re-running SetupDB. Therefore:
- `update_time` = preprocessing time (for full rebuild)
- `update_type` = "full-rebuild"
- `mutation_sensitivity.type` = "global" (any change requires full rebuild)

**Client-Specific Public Parameters:**
Table 1 shows "Offline Comm." of 3.9 MB. Section 2.1 (p.3) clarifies this is a "reusable query key" uploaded by the client in an offline phase (Definition 2.1). This is:
- **Not** a database-dependent hint (unlike SimplePIR's hints)
- **Not** stored client-side (can be sent with each query or stored server-side)
- Client-specific (depends on client's secret key, not database)
- Reusable across queries

Classified as "client-light" because:
1. No offline hints required (0 bytes)
2. Public parameters can be server-stored or query-embedded
3. No database-dependent client state

**Batch Query Handling:**
Table 2 (p.21) shows batch performance for T=32 and T=256 queries. Used `variant` column to distinguish: "batch-32", "batch-256". Throughput not computed for batches (paper reports total time, not per-query throughput).

**DB Size Representation:**
Paper specifies databases as "2^20 × 256B" (2^20 records of 256 bytes each). Converted to:
- `db_size_gb`: 0.25 GB (256 MB)
- `db_num_entries`: 2^20
- `db_entry_size`: 256B

**Offline Communication vs Hints:**
Respire's "offline communication" (3.9-4.6 MB) is **not** a hint in the traditional sense:
- SimplePIR/YPIR hints: Database-dependent, downloaded and stored client-side, must be refreshed on DB updates
- Respire public parameters: Client-specific, reusable, not database-dependent

This distinction is critical for hot-state classification. Respire remains client-light despite non-zero offline communication.

## Data Gaps

**Missing Small-Entry Data:**
Paper states it's "tailored for databases of small records" (Abstract) and benchmarks only 256-byte records. No data for:
- 32-byte entries
- 64-byte entries
- 128-byte entries

This gap is intentional (Respire's compression techniques are optimized for this entry size range).

**Missing Update Metrics:**
- No incremental update benchmarks (scheme doesn't support incremental updates)
- No per-mutation update costs
- No break-even analysis (queries per update cycle)
- Preprocessing time for 1 GB not reported (only 256 MB and 8 GB)

**Missing Very Small DB Data:**
No benchmarks for DBs ≤128 MB. Paper's focus is on "databases with over a million 256-byte records" (Abstract), which corresponds to 256 MB.

## Reported Baselines

Table 1 (p.19) includes performance data for other schemes as reported by Respire:

**Spiral (MW22a):**
- 256 MB: 16.0 KB query, 20.0 KB response, 200 MB/s throughput
- 1 GB: 16.0 KB query, 20.0 KB response, 348 MB/s throughput
- 8 GB: 16.0 KB query, 60.0 KB response, 530 MB/s throughput
- Source: Respire Table 1, p.19

**SimplePIR (HHC+23):**
- 256 MB: 32.0 KB query, 102.0 KB response, 10.4 GB/s throughput, 7.8 MB hint
- 1 GB: 64.0 KB query, 211.2 KB response, 10.8 GB/s throughput, 7.8 MB hint
- 8 GB: 256.0 KB query, 445.0 KB response, 10.4 GB/s throughput, 10.0 MB hint
- Source: Respire Table 1, p.19

**HintlessPIR (LMRS24):**
- 256 MB: 424 KB query, 964 KB response, 0.658 s computation
- 1 GB: 488 KB query, 1.71 MB response, 1.242 s computation
- 8 GB: 1.35 MB query, 1.71 MB response, 3.698 s computation
- Source: Respire Table 1, p.19

**YPIR (MW24):**
- 256 MB: 574 KB query, 60 KB response, 1.49 GB/s throughput
- 1 GB: 686 KB query, 120 KB response, 2.50 GB/s throughput
- 8 GB: 1.33 MB query, 228 KB response, 4.69 GB/s throughput
- Source: Respire Table 1, p.19

**Vectorized BatchPIR (MR23) - reported in Table 2:**
- 256 MB, batch 32: 578 KB query, 128 KB response, 8.83 s computation, 9.3 MB offline comm
- 256 MB, batch 256: 1156 KB query, 1028 KB response, 27.59 s computation, 9.3 MB offline comm
- 1 GB, batch 32: 578 KB query, 128 KB response, 32.54 s computation, 9.3 MB offline comm
- 1 GB, batch 256: 1735 KB query, 771 KB response, 44.53 s computation, 9.3 MB offline comm
- Source: Respire Table 2, p.21

These could be extracted separately if cross-scheme comparisons are needed in Phase 7, but not included in Respire's primary benchmarks.csv (source attribution principle).

## Differences from v1.0 Extraction

**What's New in This Extraction:**
1. Preprocessing times extracted (16.8s, 569s) - not in v1.0
2. Batch query benchmarks (Table 2) - not in v1.0
3. Detailed client storage breakdown (3.9-4.6 MB public parameters) - v1.0 had binary classification only
4. Update support analysis - v1.0 didn't address mutability
5. Fresh focus on small-DB sizes (256 MB, 1 GB) - v1.0 emphasized larger sizes

**What's Unchanged:**
- Single-query performance numbers (Table 1) should match v1.0 extraction
- Hardware platform (AWS EC2 r7i.8xlarge)
- Entry size focus (256 bytes)

**Verification Note:**
To verify independence, cross-check that v1.0's `high-throughput-pir/data/respire/benchmarks.csv` was **not** copy-pasted. File paths differ (`hot-state-pir/data/respire/` vs `high-throughput-pir/data/respire/`), and this extraction includes update metrics and batch data absent from v1.0.

## Provenance Verification

All data points traceable to:
- Table 1, p.19: Single-query benchmarks, offline communication
- Table 2, p.21: Batch query benchmarks
- Section 4.2, p.20: Server preprocessing times (16.8s for 256 MB, 569s for 8 GB)
- Section 3.1, p.10: Database structure (hypercube with record packing)
- Section 2.1, p.3: PIR definition with reusable query key (offline communication explanation)
- Abstract, p.1: Communication reduction claims (5.9×, 3.9× query, 10× response)

## Implementation Notes

- Implementation available at: https://github.com/AMACB/respire/
- Uses Rust 1.77.0, gcc 11.4.0 for C++ components
- Single-threaded execution (all measurements have at most 1% standard deviation)
- AVX2 and AVX-512 support (but implementation only uses AVX2, not AVX-512 per Section 4.2)
- PRG: ChaCha20

## Re-Extraction Verification (Plan 06-06, 2026-02-22)

### Methodology
Used pdfplumber text extraction to verify all 7 rows against Table 1 (p.19), Table 2 (p.21), and Section 4.2 (p.20) of 2024-1165-2.pdf.

### Corrections Made

**None required.** All 7 data rows verified exactly as extracted in Phase 06 Plan 02.

### Cross-Check Results

- **Table 1 (p.19):** 3 single-query rows verified
  - 256MB: query=4.1KB, response=2.0KB, offline=3.9MB, compute=1.26s, throughput=204MB/s — all match
  - 1GB: query=7.7KB, response=2.0KB, offline=3.9MB, compute=3.48s, throughput=295MB/s — all match
  - 8GB: query=14.8KB, response=2.0KB, offline=3.9MB, compute=20.84s, throughput=393MB/s — all match

- **Section 4.2 (p.20):** Preprocessing times verified
  - "This precomputation takes 16.8s for a 256MB database, and 569s for an 8GB database" — confirmed in CSV as update_time values

- **Table 2 (p.21):** 4 batch-query rows verified
  - 256MB batch-32: query=67.0KB, response=31.8KB, offline=4.6MB, compute=15.02s — all match
  - 256MB batch-256: query=326KB, response=234KB, offline=4.6MB, compute=60.04s — all match
  - 1GB batch-32: query=113KB, response=31.8KB, offline=4.6MB, compute=28.12s — all match
  - 1GB batch-256: query=513KB, response=230KB, offline=4.6MB, compute=86.90s — all match

- All provenance references (table_figure, page) verified against actual PDF pages.
