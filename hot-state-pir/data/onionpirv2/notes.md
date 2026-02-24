# OnionPIRv2 Data Extraction Notes

**Source Paper:** "OnionPIRv2: Efficient Single-Server PIR"
**Authors:** Yue Chen, Ling Ren
**File:** kickstart/hotPIR/2025-1142.pdf
**Extracted:** 2026-02-22

**IMPORTANT NOTE:** The plan file (.planning/phases/06-hot-state-data-extraction/06-01-PLAN.md) incorrectly identifies this paper as "NPIR (2025-1142.pdf)". The actual paper in 2025-1142.pdf is **OnionPIRv2**, not NPIR. This extraction reflects the actual paper content. NPIR is located in 2025-2257.pdf and has been extracted separately.

## Re-Extraction Corrections (2026-02-22)

### Critical Errors Found and Fixed via pdfplumber Verification

**1. Completely incorrect entry sizes**
- Original CSV had: n=2048 at 30KB and n=4096 at 8KB entries
- Table 2 actual values: n=2048 uses 3.75 KB entries, n=4096 uses 22.5 KB entries
- These are each scheme's "native" entry size (optimized for that parameter set)
- Fixed: All entry sizes corrected from the wrong values to Table 2 actual values

**2. Incorrect database sizes for n=4096 rows**
- Original CSV had n=4096 at 0.9 GB and 7.5 GB (same as n=2048)
- Table 2 actual values: n=4096 is tested at 1.4 GB and 11.3 GB (different DB sizes)
- The table uses "native" entry sizes, which means different schemes have different effective DB sizes
- Fixed: n=4096 DB sizes corrected to 1.4 GB and 11.3 GB

**3. Incorrect entry counts**
- Original CSV had ~30000 entries for n=2048 at 0.9 GB (implied 30KB entries, which is wrong)
- Corrected based on actual entry sizes: 0.9 GB / 3.75 KB ≈ 252,000 entries for n=2048
- Fixed: Entry counts recalculated from correct entry sizes

**4. server_time column replaced with throughput**
- Original CSV stored throughput (MB/s) in server_time column inconsistently
- server_throughput_gb_s_per_core now holds throughput in GB/s
- Throughput values: 1109 MB/s=1.082 GB/s, 1271 MB/s=1.241 GB/s, 1098 MB/s=1.072 GB/s, 1641 MB/s=1.602 GB/s
- server_time set to N/A as the paper only reports throughput, not absolute server time

### Verification Method
All values cross-checked against Table 2 (page 12) extracted via pdfplumber text extraction.
Table 2 contains exact numeric values from the OnionPIRv2 paper with no approximation needed.

## What Was Extracted

### Tables Extracted
- **Table 1 (p.3):** Comparison of homomorphic operation costs and noise growth (BFV vs RGSW vs external product)
- **Table 2 (p.12):** Main performance comparison - OnionPIRv1, SpiralPIR, KsPIR, and OnionPIRv2 across two database sizes (0.9 GB and 7.5 GB, plus 11.3 GB for OnionPIRv2)
  - DB entry size (varies by scheme's native preference)
  - Server storage (key material)
  - Request size
  - Response size
  - Response overhead (response size / entry size)
  - Throughput (MB/s)

### Figures Extracted
- **Figure 1 (p.4):** OnionPIR protocol illustration showing QueryUnpack algorithm and RGSW/External product usage
- **Figure 2 (p.8):** Query unpacking tree structure illustration

### Comparison Baselines Captured
The paper benchmarks OnionPIRv2 against:
- **OnionPIRv1 (2021)** - original version with higher response overhead (4.27×) and lower throughput (122-149 MB/s)
- **SpiralPIR (2022)** - 247-320 MB/s throughput, 2.56×-2.625× response overhead, smallest request size (14 KB)
- **KsPIR (2024)** - 1251-1366 MB/s throughput, 3.25× response overhead, largest request size (140 KB)

All baseline data extracted from Table 2.

## What Was Skipped

### Update Metrics (CRITICAL GAP for Hot-State Analysis)
- **No database update benchmarks reported** - Paper focuses entirely on query efficiency
- **No mutation sensitivity analysis** - No discussion of how database changes affect the scheme
- **No incremental update mechanism** - No protocol for updating individual database records
- **No preprocessing amortization analysis** - No discussion of update frequency vs query count

This is a **major gap for hot-state PIR evaluation**. OnionPIRv2 is optimized for query efficiency but does not address database mutability.

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation) - not empirical
- Security proofs (no appendix in this 15-page paper)
- Noise growth formulas (qualitative discussion in Section 2.2 and Table 1)

### Implementation Details
- Parameter selection methodology (Section 4.1, p.11)
- Algorithm pseudocode (Algorithms 1-4 throughout paper)
- Query packing and unpacking algorithms (Sections 3.3 and 3.4)
- Modulus switching, Barrett reduction, tree trimming optimizations (Sections 3.4 and 3.5)

### Derived/Normalized Data
- Response overhead calculations (response size / entry size) - can be derived from raw data
- Comparison percentages (e.g., "40% reduction over OnionPIRv1") - derivable from Table 2

## Approximated Values

No approximated values in this extraction - all data from Table 2 which provides exact numeric values.

## Data Extraction Caveats

### Database Size and Entry Count
- **Database sizes:** 0.9 GB, 7.5 GB, 11.3 GB (OnionPIRv2 tested largest size)
- **Entry sizes vary by scheme:**
  - OnionPIRv1: 30 KB (0.9 GB), 4 KB (7.5 GB) - "native" entry sizes optimized for each scheme
  - SpiralPIR: 30 KB (0.9 GB), 8 KB (8 GB) - different DB size (8 GB vs 7.5 GB)
  - KsPIR: 8 KB (both sizes)
  - OnionPIRv2: 30 KB (0.9 GB), 4 KB (7.5 GB), 4-8 KB (11.3 GB)
- **Entry count:** Not explicitly stated in table, inferred from DB size / entry size
- **No small-entry benchmarks (32B, 64B, 128B, 256B)** - all tests use KB-range entries

### Hardware Environment
- **CPU:** AWS EC2 c5n.9xlarge instance with Intel(R) Xeon(R) Platinum 8124M CPU @ 3.00GHz
- **RAM:** 96 GB
- **Implementation:** Built on SEAL Homomorphic Encryption Library version 4.1
- **Optimizations:** HEXL library for accelerated NTT operations using AVX512 instructions
- **Single-threaded execution** for all benchmarks

### Communication Metrics
- **Request size:** 16 KB (n=2048) or 64 KB (n=4096) for OnionPIRv2
  - n is the polynomial degree in the BFV/RGSW ciphertext modulus
  - Larger n → higher security but larger request size
- **Response size:** 13.5 KB (most cases), 57 KB (n=4096, 11.3 GB database)
  - Response size relatively constant except for very large databases with large parameter set
  - If database exceeds plaintext size, multiple response ciphertexts needed
- **Server storage (key material):** 0.63 MB (n=2048) or 2.9 MB (n=4096)
  - Can be stored on server (per-client storage cost)
  - Can be sent as part of request (client avoids server storage cost but increases request size)

### Throughput Metrics
- **Throughput:** 1098-1641 MB/s for OnionPIRv2
  - Measured as database size / server computation time
  - OnionPIRv2 achieves 11× improvement over original OnionPIRv1 prototype
  - Comparable to KsPIR (1251-1366 MB/s), much faster than OnionPIRv1 (122-149 MB/s) and SpiralPIR (247-320 MB/s)
- **Server computation time:** Not explicitly reported in table (only throughput given)
  - Can be calculated as DB size / throughput if needed

### Response Overhead
- **Response overhead = response size / entry size**
  - OnionPIRv2: 2.53× (n=4096, 11.3 GB) to 3.6× (n=2048, 0.9 GB)
  - Better than OnionPIRv1 (4.27×), comparable to SpiralPIR (2.56×-2.625×), better than KsPIR (3.25×)
- **Overhead varies by parameter set and database size**
  - Larger databases and larger parameter sets tend to have lower overhead

### Parameter Sets
OnionPIRv2 uses two parameter sets (Section 4.1):

**Small parameter set (n=2048):**
- 60-bit ciphertext modulus q
- 16-bit plaintext modulus t
- 27-bit modulus q' after modulus switching
- l = 10 for query unpacking, l = 5 for subsequent dimensions
- Server storage: 0.63 MB
- Request size: 16 KB
- Recommended for smaller databases or lower security requirements

**Large parameter set (n=4096):**
- 120-bit q
- 46-bit t
- 57-bit q'
- l = 8 for query unpacking, l = 4 for subsequent dimensions
- Server storage: 2.9 MB
- Request size: 64 KB
- Recommended for larger databases or higher security requirements

Both parameter sets yield about 113 bits of computational security (Albrecht et al. LWE estimator).

### Variant Naming
- **n=2048:** Small parameter set variant
- **n=4096:** Large parameter set variant
- All variants use single-threaded execution
- No parallelization variants reported (unlike Pirouette)

## Record-Size-Specific Notes
- **Only KB-range entry sizes tested** - no sub-KB entries (32B, 64B, 128B, 256B)
- Entry sizes are "native" to each scheme - not standardized across comparisons
  - Makes direct comparison difficult (different schemes tested on different entry sizes for same DB size)
- OnionPIRv2 optimized for "moderately large entries (around 4 KB or above)" per abstract
- No discussion of how scheme performs on very small entries (Ethereum-relevant 32-256 byte range)

## Update Support Analysis (Phase 6 Hot-State Focus)

### Missing Update Metrics (CRITICAL GAP)

OnionPIRv2 does **not** address database updates at all:

1. **No incremental update protocol:** Paper does not describe how to modify database entries without full reconstruction
2. **No mutation benchmarks:** No data on update time for 1 mutation, 10 mutations, 100 mutations
3. **No amortized update cost:** Cannot calculate cost per mutation
4. **No break-even analysis:** Cannot determine queries per update cycle threshold
5. **No discussion of stateful vs stateless:** Unclear if key material is database-version-dependent

### Implications for Hot-State Use

**Best-case scenario (if key material is database-independent):**
- Scheme may support database updates without re-generating keys
- Update cost would be server-side database transformation only (not benchmarked)
- Client can continue using same key material across database versions

**Worst-case scenario (if key material is database-dependent):**
- Any database change requires re-generating and re-distributing key material (0.63-2.9 MB per client)
- Update cost includes key generation + distribution + database transformation
- Not suitable for frequently-updated databases

**The paper does not clarify which scenario applies.**

### Client Storage Classification
- **Classification:** client-light (for queries)
- **Hint size:** 0 bytes per query
- **Key material:** 0.63 MB (n=2048) or 2.9 MB (n=4096)
  - Can be stored on server (per-client server storage cost)
  - Can be included in request (increases request size to 16.63 MB or 66.9 MB - impractical)
  - Likely stored on server in practice
- **Preprocessing output:** none

## Cross-Reference Notes
- Table 2 is the primary source for all benchmark data
- OnionPIRv1 baseline data should be cross-validated with original OnionPIR (2021) paper extraction
- SpiralPIR baseline data should be cross-validated with Spiral paper extraction
- KsPIR (2024) is a very recent scheme - may not be in v1.0 high-throughput extraction

## Reported Baselines (for Other Schemes)

OnionPIRv2 paper reports performance data for:

1. **OnionPIRv1 (2021):** 30 KB entry (0.9 GB), 64 KB request, 128 KB response, 4.27× overhead, 122 MB/s throughput; 4 KB entry (7.5 GB), 64 KB request, 128 KB response, 4.27× overhead, 149 MB/s throughput
2. **SpiralPIR (2022):** 30 KB entry (0.9 GB), 14 KB request, 20.5 KB response, 2.56× overhead, 247 MB/s throughput; 8 KB entry (8 GB), 14 KB request, 21 KB response, 2.625× overhead, 320 MB/s throughput
3. **KsPIR (2024):** 8 KB entry (both sizes), 140 KB request, 26 KB response, 3.25× overhead, 1251-1366 MB/s throughput

Source attribution: "reported by OnionPIRv2 paper, Table 2, p.12"

These numbers should be cross-validated with original papers where available.

## Plan File Error

**Critical note:** The plan file identifies 2025-1142.pdf as "NPIR (2025)". However, the actual paper is **OnionPIRv2 (2025)** by Chen and Ren. NPIR may be a separate scheme in a different file, or this may be a naming confusion in the planning phase. This extraction reflects the actual paper content (OnionPIRv2).
