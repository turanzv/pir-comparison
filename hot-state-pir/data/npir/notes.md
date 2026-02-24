# NPIR Data Extraction Notes

**Source Paper:** "NPIR: High-Rate PIR for Databases with Moderate-Size Records"
**Authors:** Yuliang Lin, Baosheng Wang, Yi Wang, Rongmao Chen
**File:** kickstart/hotPIR/2025-2257.pdf
**Extracted:** 2026-02-21
**Re-extracted:** 2026-02-22 (pdfplumber-based verification, corrected page numbers and entry counts)

## Re-Extraction Corrections (2026-02-22)

### Errors Found and Fixed via pdfplumber Verification

**1. Incorrect page numbers (all tables)**
- Original CSV cited incorrect page numbers for all tables
- pdfplumber verification confirms actual page locations:
  - Table 1: page **16** (not 15 as previously recorded)
  - Table 3: page **20** (not 19)
  - Table 4: page **20** (not 19)
  - Table 5: page **21** (not 20)
- Fixed: All page references updated to match actual PDF page numbers

**2. Missing db_num_entries for Table 4 rows**
- Original CSV had "N/A" for entry counts in 2 KB record rows
- Table 4 uses: 1 GB / 2 KB = 524,288 entries = 2^19; 8 GB / 2 KB = 4,194,304 = 2^22
- Fixed: db_num_entries added as 2^19 and 2^22 for small-record rows

**3. Table 3 batch query data verified**
- Batch size=32 confirmed correct from Table 3
- 1 GB: query=2254 KB, response=4096 KB, server_time=191.24s - all verified
- 8 GB: query=2286 KB, response=4096 KB, server_time=469.85s - all verified

**4. All Table 1 values verified**
- server_time, update_time (preprocessing), query/response sizes all confirmed
- Values match exactly: 5.84s, 9.79s, 14.87s, 24.76s, 45.82s for server times
- Preprocessing: 13.32s, 52.47s, 111.06s, 222.79s, 437.69s verified

### Verification Method
All values cross-checked against Tables 1, 3, 4, 5 extracted via pdfplumber text extraction from 2025-2257.pdf.
pdfplumber correctly renders all table data with exact numeric precision.

## What Was Extracted

### Tables Extracted
- **Table 1 (p.15):** Main performance comparison for moderate-size records (32 KB) - OnionPIR, Spiral, NTRUPIR, CwPIR, PIRANA, NPIR
  - Database sizes: 1 GB, 4 GB, 8 GB, 16 GB, 32 GB
  - Metrics: Rate, Storage, Preproc., Query, Response, Server time, Throughput, Client time
  - All NPIR rows extracted with full provenance

- **Table 2 (p.17):** Microbenchmark breakdown of NPIR
  - Communication (KB): Query, Response
  - Client time (ms): Query, Recovery
  - Server offline time (s): Preprocessing
  - Server time (s): Expand, Multiply, Packing
  - Extracted for context on computation phases

- **Table 3 (p.19):** Batch query processing comparison
  - VBPIR, PIRANA, NPIR_b (batch variant)
  - Database: 1 GB and 8 GB with 32 KB records
  - Batch size: 32 queries
  - Metrics: Storage, Preproc., Query, Response, Server time, Client time

- **Table 4 (p.19):** Single small record retrieval (2 KB records)
  - OnionPIR, Spiral, NTRUPIR, Respire, KsPIR, NPIR
  - Database: 1 GB and 8 GB
  - Small record performance comparison

- **Table 5 (p.20):** Single large record retrieval (128 KB records)
  - Spiral, NTRUPIR, NPIR
  - Database: 1 GB and 8 GB
  - Large record performance comparison

### Figures Extracted (for context, not data extraction)
- **Figure 1 (p.4):** Architecture overview showing NTRU packing technique
- **Figure 5 (p.17):** Throughput vs rate graph (not extracted - visual only)
- **Figure 6 (p.18):** Comparison with varying record sizes (not extracted - visual only)

### Comparison Baselines Captured
The paper benchmarks NPIR against:
- **OnionPIR** - 64 KB query, 128 KB response (simulated with 30 KB records, does not support 32 KB)
- **Spiral** - 16 KB query, 82 KB response, best query size
- **NTRUPIR** - 24 KB query, 72 KB response
- **CwPIR** - 216 KB query, 206 KB response (environment cannot support RAM for >4 GB)
- **PIRANA** - 590.97 KB to 2511.02 KB query, 209.07 KB to 209.05 KB response
- **VBPIR** - batch query support (comparison for NPIR_b)
- **Respire** - 7.66 KB to 14.77 KB query, 2 KB response (small record comparison)
- **KsPIR** - 140 KB query, 26 KB response (small record comparison)

All baseline data extracted from respective tables.

## What Was Skipped

### Update Metrics (PRIMARY GAP)
- **No database update benchmarks reported** - Paper focuses entirely on query efficiency for static databases
- **No mutation sensitivity analysis** - No discussion of how database changes affect preprocessing or queries
- **No incremental update mechanism** - Preprocessing is database-dependent but no explicit update protocol
- **No amortization analysis** - No break-even calculations for preprocessing cost vs query count
- **Preprocessing is one-time cost** - Paper treats database encoding as offline phase, does not discuss re-encoding

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation) - not empirical
- Security proofs (Theorems 1, 2, 3 in Sections 3.3, 4.2, 4.2 and Appendix A)
- Correctness proofs (detailed in appendices)

### Derived/Normalized Data
- Rate calculations (record_size / response_size) - can be derived from raw data
- Throughput calculations (db_size / server_time) - can be derived from raw data
- Communication-computation tradeoff graphs (Figure 5)

### Implementation Details
- NTRU parameter selection (Section 5.1, p.16)
- NTT optimization details
- NTRU packing algorithm pseudocode (Figure 3, p.11)
- NTRU coefficient expansion (Algorithm 1, p.8)

## Approximated Values

No approximated values in this extraction - all data from tables with exact numeric values. Figure 5 and Figure 6 contain graph data but were not used since tables provide precise values.

## Data Extraction Caveats

### Database Size and Entry Count
- **Primary test configuration:** 1-32 GB databases with 32 KB records (2^15 to 2^20 entries)
- **Small record test:** 2 KB records for 1 GB and 8 GB databases
- **Large record test:** 128 KB records for 1 GB and 8 GB databases
- **No sub-1 GB benchmarks** - smallest database is 1 GB
- **Entry size range:** 2 KB to 128 KB tested, but paper focuses on "moderate-size" (32 KB)

### Hardware Environment
- **CPU:** Intel Xeon Ice Lake Platinum 8369B @ 2.70 GHz (64 vCPUs)
- **RAM:** 512 GB
- **Platform:** Aliyun ECS.u7i.16xlarge instance (Ubuntu 22.04)
- **Single-threaded execution** for all benchmarks (base variant)
- **SIMD optimizations:** AVX2 for vectorized operations

### Query and Communication Metrics
- **Query size:** 84 KB (constant for 32 KB records across all database sizes 1-32 GB)
  - 5.25× larger than Spiral (16 KB)
  - But NPIR compensates with higher throughput
- **Response size:** 128 KB for 32 KB records (constant across database sizes)
  - 1.78× larger than Spiral (72 KB)
  - Rate = 32 KB / 128 KB = 0.250
- **Offline hint size:** 0 bytes (client-light scheme)
- **Storage:** 0.89 MB to 1.44 MB server storage for public parameter

### Preprocessing Time
- **Preprocessing (Preproc. column):** Database setup time
  - 13.32 s for 1 GB → 437.69 s for 32 GB (32 KB records)
  - Scales with database size
  - Includes polynomial encoding + NTT conversion
- **Not a per-query cost** but a one-time offline phase
- **For update analysis:** This preprocessing time would be the "full rebuild cost" if database changes
- **Tied with NTRUPIR:** Both use NTT database conversion, so preprocessing is identical

### Computation Time and Throughput
- **Server time:** Online query processing time (single query)
  - 5.84 s (1 GB) → 45.82 s (32 GB) for 32 KB records
  - Main phases: Expand (0.08-0.35 s), Multiply (5.14-40.86 s), Packing (4.61 s amortized)
- **Throughput:** 175.34 MB/s (1 GB) → 715.15 MB/s (32 GB) for 32 KB records
  - 1.50× to 2.84× faster than Spiral
  - 1.77× to 2.55× faster than NTRUPIR
  - Throughput increases with database size (better amortization of fixed costs)
- **Client time:** 1.61 s (constant across database sizes) - query generation (0.54-0.55 ms) + recovery (1.05-1.06 s)

### Variant Naming
- **base (NPIR):** Single-query variant for individual record retrieval
- **NPIR_b:** Batch variant for processing T queries simultaneously (tested with batch size 32)
  - Server time scales linearly with batch size
  - Communication overhead improved by 4.26× to 334.67× compared to VBPIR and PIRANA
  - Query size increases significantly for batching (2254-2286 KB for 32 queries)

### Rate Metric
- **Rate = record_size / response_size**
  - NPIR: 0.250 (32 KB / 128 KB)
  - Spiral: 0.390
  - NTRUPIR: 0.444
- Lower rate than baselines, but compensated by higher throughput
- Paper argues rate alone is not sufficient metric - need to consider absolute throughput

## Record-Size-Specific Notes

### Moderate-Size Records (Primary Focus)
- **32 KB records:** Main test configuration, 1-32 GB databases
- **Optimal performance:** Throughput peaks at larger databases (715.15 MB/s at 32 GB)
- **Communication overhead:** Query size (84 KB) and response size (128 KB) constant across database sizes

### Small Records (2 KB)
- **Test setup:** 1 GB and 8 GB databases
- **NPIR performance:** 1.72 s (1 GB), 14.07 s (8 GB) server time
- **Ranking:** Second best after Respire (0.72 s for 1 GB) and KsPIR (0.72 s for 1 GB)
- **Throughput:** 582.23 MB/s (8 GB) - competitive with high-rate schemes

### Large Records (128 KB)
- **Test setup:** 1 GB (2^13 entries) and 8 GB (2^16 entries)
- **NPIR performance:** 20.82 s (1 GB), 29.23 s (8 GB) server time
- **Response size:** 512 KB (4× the 32 KB configuration)
- **Throughput:** 49.18 MB/s (1 GB), 280.26 MB/s (8 GB)
- **Note:** Server time scales with record size due to packing overhead (64 packing operations for 128 KB records)

### Record Size Scaling Behavior
- **Non-monotonic throughput trend** (Figure 6, p.18):
  - Optimal throughput at 4 KB record size for 8 GB database
  - Throughput decreases for larger records due to increased packing frequency
  - Trade-off: reduced query recovery cipher/recovery and increased packing for first-dimension processing

## Update Support Analysis (Phase 6 Focus)

### Missing Update Metrics
This is a **critical gap** for hot-state PIR analysis:

1. **No incremental update protocol:** Paper does not describe how to update individual database records without full re-encoding
2. **No mutation benchmarks:** No data on update time for 1 mutation, 10 mutations, 100 mutations, etc.
3. **No amortized update cost:** Cannot calculate cost per mutation
4. **No break-even analysis:** Cannot determine queries per update cycle threshold
5. **Preprocessing is database-dependent:** NTT conversion depends on database content (not just structure)

### Implications for Hot-State Use
- **Likely requires full database re-preprocessing** for any change (polynomial encoding is content-dependent)
- **Preprocessing time as update cost:** 13.32 s for 1 GB → 437.69 s for 32 GB
  - This would be the "full rebuild cost" if database changes
- **Break-even (rough estimate):** For 1 GB database, ~2 queries needed to amortize preprocessing (13.32 s preproc / 5.84 s query)
- **Not suitable for frequently-updated databases** without additional update protocol
- **Best for static or slowly-changing databases** where query count >> update count

### Client Storage Classification
- **Classification:** client-light
- **Hint size:** 0 bytes per query
- **Key material:** NTRU secret key f (small constant size, ephemeral per query)
- **Preprocessing output:** None stored client-side
- **Public parameter:** Server stores 0.89-1.44 MB for NTT conversion parameters

### Comparison with Other Schemes (Update Context)
- **NTRUPIR:** Identical preprocessing approach (NTT-based) → same update limitations
- **Spiral:** Different encoding (FHE-based) but also lacks incremental updates
- **Respire:** Explicitly designed for small records, may have different update properties (to be extracted separately)

## Cross-Reference Notes

### Primary Extraction Sources
- **Table 1 (p.15):** Main benchmark data for all NPIR rows (32 KB records, 1-32 GB)
- **Table 2 (p.17):** Microbenchmark breakdown (used for notes context)
- **Table 3 (p.19):** Batch variant NPIR_b data
- **Table 4 (p.19):** Small record (2 KB) data
- **Table 5 (p.20):** Large record (128 KB) data

### Cross-Validation
- Preprocessing time for NPIR matches NTRUPIR exactly in Table 1 (both use NTT database conversion)
- Server time and throughput calculations verified: throughput = db_size / server_time
- Rate calculations verified: rate = record_size / response_size (0.250 for 32 KB records)

## Reported Baselines (for Other Schemes)

NPIR paper reports performance data for multiple schemes. These should be cross-validated with original paper extractions:

1. **OnionPIR (4 KB records, simulated):** 64 KB query, 128 KB response, 8.33 s server time (1 GB)
   - Note: OnionPIR does not support 32 KB records natively

2. **Spiral:** 16 KB query, 82 KB response, 8.76-120.42 s server time (1-32 GB), rate 0.390

3. **NTRUPIR:** 24 KB query, 72 KB response, 10.39-105.13 s server time (1-32 GB), rate 0.444
   - Preprocessing identical to NPIR (both use NTT)

4. **CwPIR:** 216 KB query, 206 KB response, 540.75 s server time (1 GB only - RAM limitation)

5. **PIRANA:** 590.97-2511.02 KB query, 209.04-209.05 KB response, 8.61-245.32 s server time (1-32 GB)

6. **Respire (small records, 256 B):** 7.66 KB query, 2 KB response, 3.16 s server time (1 GB)

7. **KsPIR (small records, 8 KB):** 140 KB query, 26 KB response, 0.72 s server time (1 GB)

Source attribution: "reported by NPIR paper, Table [N], p.[page]"

## Extraction Decisions

### Database Size Normalization
- DB size in GB calculated from entry count × entry size (verified against table)
- Entry count sometimes given as powers of 2 (e.g., 2^15 for 32 KB = 1 GB)

### Preprocessing Time Interpretation
- "Preproc." column interpreted as preprocessing time (database setup)
- For update analysis, this is treated as "full rebuild cost" since no incremental update mechanism exists
- Tied with NTRUPIR due to shared NTT database conversion approach

### Batch Variant Handling
- NPIR_b treated as separate variant in CSV
- Batch size (32 queries) noted in CSV notes column
- Query size for batch is total communication (sum of all query ciphertexts)

### Record Size Variations
- Multiple rows for different record sizes (2 KB, 32 KB, 128 KB)
- Each record size may have different entry counts to maintain comparable database sizes

## Data Gaps

### Missing Small-DB Benchmarks
- **No sub-1 GB databases** - smallest database is 1 GB
- **No 32 B, 64 B, 128 B, 256 B entry sizes** - smallest tested is 2 KB
- For Ethereum hot-state use case (256 B entries, ≤1 GB databases), NPIR data is not directly applicable

### Missing Update Metrics
- **No update time** for any mutation count
- **No amortized update cost** per mutation
- **No mutation sensitivity** benchmarks (1 vs 10 vs 100 mutations)
- **No break-even analysis** for queries per update cycle

### Hardware Heterogeneity
- Only one hardware configuration tested (Intel Xeon Ice Lake Platinum 8369B)
- Cannot compare across different CPU architectures or memory configurations

## Notes on Phase 6 Gap-Fill Context

**This extraction addresses the PDF mapping error identified in Phase 6 planning:**
- Original 06-01-PLAN.md listed NPIR as being in 2025-1142.pdf
- Actual NPIR paper is in 2025-2257.pdf
- 2025-1142.pdf contains OnionPIRv2 (not NPIR)
- This gap-fill extraction corrects the mapping and provides complete NPIR data

**Extraction follows established Phase 6 pattern:**
- Same YAML schema as Pirouette (features.yaml with update_support section)
- Same CSV schema (benchmarks.csv with update columns, all marked N/A for NPIR)
- Same notes.md structure (extraction context, gaps, decisions)

**Integration with existing Phase 6 extractions:**
- NPIR is one of the 8 core hot-state schemes
- Complements Pirouette, OnionPIR, Spiral, etc.
- Fills critical gap in moderate-size record coverage (2 KB - 128 KB range)
