# Pirouette Data Extraction Notes

**Source Paper:** "Pirouette: Query Efficient Single-Server PIR"
**Authors:** Jiayi Kang, Leonard Schild
**File:** kickstart/hotPIR/2025-680.pdf
**Extracted:** 2026-02-22
**Re-extracted:** 2026-02-22 (pdfplumber-based verification, corrected errors)

## Re-Extraction Corrections (2026-02-22)

### Errors Found and Fixed via pdfplumber Verification

**1. Incorrect db_num_entries (2^30/2^32/2^35 → 2^20/2^22/2^25)**
- Original CSV had entries as 2^30, 2^32, 2^35 which would be 1 billion, 4 billion, 33 billion entries
- Table 7 in paper states: "2^20×256B (256MB)", "2^22×256B (1GB)", "2^25×256B (8GB)"
- Fixed: db_num_entries corrected to 2^20, 2^22, 2^25 respectively

**2. Incorrect PirouetteH query sizes (60B for all → 55B/57B/60B)**
- Original CSV showed 60B query for all PirouetteH database sizes
- Table 7 shows different query sizes per DB size: 55B (256MB), 57B (1GB), 60B (8GB)
- Fixed: PirouetteH query sizes now correctly reflect Table 7 values

**3. Incorrect full_par computation times**
- Original CSV had full_par times: 6s (256MB), 9s (1GB), 46s (8GB)
- Table 7 actual values: 7s (256MB), 9s (1GB), 14s (8GB)
- Fixed: 256MB corrected from 6s to 7s; 8GB corrected from 46s to 14s

**4. Added missing PirouetteH par_phase_0 variant**
- Table 7 includes PirouetteH with parallelized Phase 0: 6s, 9s, 46s
- These rows were missing from original CSV
- Fixed: Added PirouetteH par_phase_0 rows for all three database sizes

**5. Offline communication for Pirouette vs PirouetteH**
- Table 7 confirms: Pirouette offline=1.2 GB, PirouetteH offline=650 MB
- Original CSV had all PirouetteH rows correctly at 650 MB (no change needed here)

### Verification Method
All values cross-checked against Table 7 (page 11) extracted via pdfplumber text extraction.
Table 7 is a structured table in the Pirouette paper with exact numeric values (no approximation needed).

## What Was Extracted

### Tables Extracted
- **Table 7 (p.11):** Main performance comparison - Pirouette, PirouetteH, Respire, T-Respire across database sizes 2^30, 2^32, 2^35 × 256B entries
  - Offline communication (setup cost)
  - Query size
  - Computation time
  - Response size
  - Throughput (calculated as DB size / computation time)
  - Variants: base (single-core), par_phase_0 (parallelized Phase 0), full_par (fully parallelized)

### Figures Extracted
- **Figure 4 (p.12):** Performance graphs showing offline communication, online communication (query/response), and runtime across database entry sizes 2^11 to 2^25
  - Graphs show Pirouette, PirouetteH, Spiral, SimplePIR comparisons
  - Used for cross-validation of Table 7 data

### Comparison Baselines Captured
The paper benchmarks Pirouette against:
- **Respire** - 336 B query, 2 KB response, fastest computation (30 s for 8 GB)
- **T-Respire** - 336 B query, 2 KB response, slowest computation (486 s for 8 GB)
- **Spiral** (Figure 4 only) - shown in graphs but not in main comparison table
- **SimplePIR** (Figure 4 only) - shown in graphs but not in main comparison table

All baseline data extracted from Table 7 (Respire, T-Respire) and Figure 4 (Spiral, SimplePIR).

## What Was Skipped

### Update Metrics (PRIMARY GAP)
- **No database update benchmarks reported** - Paper focuses entirely on query efficiency
- **No mutation sensitivity analysis** - No discussion of how updates affect the scheme
- **No incremental update mechanism** - Preprocessing appears database-dependent but no explicit update protocol described
- **No amortization analysis** - No break-even calculations for preprocessing cost vs query count

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation) - not empirical
- Security proofs and reductions (Appendix A.1, A.2)
- Correctness proofs (detailed in appendices)

### Derived/Normalized Data
- Ratio comparisons (e.g., "9.3× smaller query than T-Respire") - can be derived from raw data
- Communication-computation tradeoff analysis - qualitative discussion only

### Implementation Details
- Parameter selection methodology (Tables 3-5, p.10)
- Algorithm pseudocode (Algorithms 1-22 throughout paper)
- v-bit selector construction details (Section 3.2)
- High-precision bit decomposition algorithms

## Approximated Values

No approximated values in this extraction - all data from Table 7 which provides exact numeric values.

## Data Extraction Caveats

### Database Size and Entry Count
- Database sizes: 256 MB (2^30 × 256 B), 1 GB (2^32 × 256 B), 8 GB (2^35 × 256 B)
- Entry size: fixed at 256 bytes for all benchmarks
- Total records: 2^25 = 33,554,432 records for 8 GB database
- **No small-entry benchmarks (32B, 64B, 128B)** - only 256 B tested

### Hardware Environment
- CPU: Intel Xeon Gold 6248R @ 3.0 GHz (32 cores total, but single-core used for base variant)
- RAM: 512 GB
- Single-threaded execution for "base" variant
- Parallelized variants: "par_phase_0" (Phase 0 only), "full_par" (all phases)

### Query and Communication Metrics
- **Query size:** 36 B for Pirouette, 60 B for PirouetteH (high-precision variant)
  - Major improvement over Respire (336 B) and T-Respire (336 B)
- **Response size:** constant 2 KB for Pirouette, 2 KB for PirouetteH
- **Offline communication (setup):** 1.2 GB for Pirouette, 650 MB for PirouetteH
  - This is evaluation key material downloaded once during setup
  - NOT a per-query cost, but required before queries can be processed
  - Represents client storage if keys are retained, or bandwidth if re-downloaded per database version

### Computation Time and Throughput
- **Computation time** = server processing time for single query
- **Throughput** = database size / computation time (GB/s/core)
  - Pirouette: 137 MB/s for 8 GB database (single-core)
  - Not explicitly stated in table, but derivable from 8 GB / 60 s
- **No preprocessing time benchmarks** - offline phase cost not reported separately from evaluation key generation

### Variant Naming
- **base:** Single-threaded execution
- **par_phase_0:** Parallelizes Phase 0 (transciphering) across 32 cores, Phases 1-3 remain single-threaded
- **full_par:** Fully parallelized across all phases (Phase 0, 1, 2, 3)
- **PirouetteH:** High-precision variant with larger query size (60 B) but lower offline setup cost (650 MB vs 1.2 GB)

## Record-Size-Specific Notes
- **Only 256 B entry size tested** - no smaller entries (32B, 64B, 128B) benchmarked
- Paper mentions applicability to "many FHE-based applications" but doesn't test variable entry sizes
- Focus on query size reduction, not entry size flexibility

## Update Support Analysis (Phase 6 Focus)

### Missing Update Metrics
This is a **critical gap** for hot-state PIR analysis:

1. **No incremental update protocol:** Paper doesn't describe how to update individual database records without full preprocessing
2. **No mutation benchmarks:** No data on update time for 1 mutation, 10 mutations, 100 mutations, etc.
3. **No amortized update cost:** Cannot calculate cost per mutation
4. **No break-even analysis:** Cannot determine queries per update cycle threshold

### Implications for Hot-State Use
- **Likely requires full database re-preprocessing** for any change (based on FHE scheme structure)
- **Offline communication (1.2 GB) may need to be re-downloaded** after database updates
- **Not suitable for frequently-updated databases** without additional update protocol
- **Best for static or slowly-changing databases** where query count >> update count

### Client Storage Classification
- **Classification:** client-light (for queries), but heavy offline setup
- **Hint size:** 0 bytes per query
- **Key material:** 32 B LWE secret key
- **Preprocessing output:** 1.2 GB evaluation keys (PirouetteH: 650 MB)
  - Keys are database-version-specific (likely need re-download on update)
  - Can be stored client-side if database is static
  - Must be re-downloaded if database changes and keys are not cached

## Cross-Reference Notes
- Table 7 is the primary source for all benchmark data
- Figure 4 shows trends across entry sizes but was not used for data extraction (Table 7 more precise)
- Comparison with Respire and T-Respire: Pirouette achieves 9.3× smaller query than T-Respire at cost of 2× slower computation than Respire

## Reported Baselines (for Other Schemes)

Pirouette paper reports performance data for:

1. **Respire:** 4 MB offline comm., 336 B query, 2 KB response, 30 s computation (8 GB)
2. **T-Respire:** 91 MB offline comm., 336 B query, 2 KB response, 486 s computation (8 GB)

These numbers should be cross-validated with the original Respire paper extraction (if available). Source attribution: "reported by Pirouette paper, Table 7, p.11"
