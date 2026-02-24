# SealPIR Data Extraction Notes

**Source Paper:** "PIR with compressed queries and amortized query processing"
**Authors:** Sebastian Angel, Hao Chen, Kim Laine, Srinath Setty
**File:** kickstart/hotPIR/2017-1142.pdf
**Extracted:** 2026-02-22
**Re-extracted:** 2026-02-22 (pdfplumber-based verification, corrected provenance errors)

## Re-Extraction Corrections (2026-02-22)

### Critical Errors Found and Fixed

**1. Non-existent "Table 3" citations removed**
- The original benchmarks.csv cited "SealPIR, Table 3, p.11" for SealPIR d=2 and d=3 rows
- Verification with pdfplumber confirmed: **the SealPIR paper (2017-1142.pdf) has NO Table 3**
- The paper uses only Figures (Figure 9 on page 11 for microbenchmarks)
- The data previously attributed to "Table 3" actually came from the MulPIR paper (2019-1483.pdf), Table 3, page 12
- Fixed: SealPIR/MulPIR comparison rows now cite "MulPIR Table 3, p.12" with corrected CPU hardware

**2. Incorrect entry sizes corrected (256B → 288B)**
- Original CSV showed 256B for n=1,048,576 rows
- SealPIR paper Figure 9 caption explicitly states: "Elements are of size 288 bytes"
- MulPIR Table 3 caption confirms: "database of n elements of 288B"
- All entries in both sources are 288B — no 256B entries appear in Figure 9
- Fixed: All rows now correctly show 288B

**3. Incorrect db_size_gb values corrected**
- Rows previously used 256B for size calculation (0.2408 GB for n=1,048,576)
- Correct: 1,048,576 × 288B = 301,989,888 bytes ≈ 0.2813 GB
- Fixed: All db_size_gb values recalculated with 288B element size

**4. Incorrect server_time values fixed**
- Original rows 3-4 mixed up ServerExpand (145ms for d=2) and ServerRespond (1020ms)
- server_time column now correctly captures ServerRespond (total server response time)

**5. Added missing Figure 9 rows**
- n=262,144 (0.0669 GB) XPIR and SealPIR data was missing from original CSV
- Added all three database sizes from Figure 9: n=65536, n=262144, n=1048576

## What Was Extracted

### Data Sources (Post-Correction)
- **Figure 9 (SealPIR paper, p.11):** Microbenchmarks of CPU and network costs for XPIR(d=2), XPIR(d=3), and SealPIR(d=2) under varying database sizes (n=65536, 262144, 1048576). ALL entries are 288 bytes.
- **MulPIR paper Table 3 (2019-1483.pdf, p.12):** Communication and CPU costs of SealPIR d=2 and d=3 for databases of 288B entries. Provides additional comparison for SealPIR at larger database sizes.

### Figures Extracted
- **Figure 9 (p.11):** Query size and server time comparison between XPIR and SealPIR (approximate values read from table)
- **Figure 10 (p.12):** Response time under different network deployments (not extracted - application-specific)
- **Figure 11 (p.12):** Throughput comparison (qualitative - used in features.yaml)

### Comparison Baselines Captured
The paper benchmarks SealPIR against:
- **XPIR** (Aguilar-Melchor et al., 2016) - both d=2 and d=3 recursion levels
- Baseline data extracted from Figure 9 and Table 3

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation) - not empirical
- Security proofs and correctness guarantees
- Noise growth analysis (Figure 2, p.3)

### Derived/Normalized Data
- Monetary cost analysis for specific cloud deployments (Section 7.2)
- Response time under varying network conditions (Figure 10)
- Ratio comparisons (e.g., "274× smaller queries") - captured qualitatively in features.yaml

### Application-Specific Results
- Pung messaging system integration (Section 7.4, p.13)
- mPIR multi-query optimizations (mentioned but part of separate MulPIR paper)

### Implementation Details
- SEAL library implementation specifics
- PBC (Probabilistic Batch Code) construction details
- Oblivious expansion algorithm pseudocode

## Data Extraction Caveats

### Database Sizes and Entry Counts
- **Small database:** 65,536 entries of 288B (~17.7 MB total)
- **Medium database:** 1,048,576 entries of 256B (~268 MB total)
- **Large database:** 2^30 entries of 1-bit (~1 GB total)
- Entry sizes focused on 256-288 bytes and 1-bit entries
- **Gap:** No small-DB benchmarks with ≤1 GB and 32-256B entries for hot-state use case

### Hardware Environment
- CPU: Intel Xeon E5-2667 @ 2.9 GHz (Azure H16 instances)
- RAM: 128 GB
- Network: Azure data centers (West US, South India, EU West)
- All measurements: single-threaded execution

### Update Metrics
- **No update benchmarks reported:** SealPIR (2017) predates hot-state PIR focus
- Database preprocessing is mentioned as "database-dependent" (Section 3.4, p.4)
- **Preprocessing time not explicitly reported** in tables
- Any database modification requires full re-preprocessing
- **Break-even analysis:** Not calculable from paper data (preprocessing time not reported separately from query time)

### Communication Metrics
- Query size includes: compressed query ciphertext
- Response size: single FV ciphertext (256 bytes for most configurations)
- Offline hint size: 0 (no hints required - client-light scheme)
- Upload/Download breakdown provided in Table 3
- Units: KB = 1024 bytes, MB = 1024 KB

### Variant Naming
- "d=2" = recursion depth 2 (two-level query expansion)
- "d=3" = recursion depth 3 (three-level query expansion)
- Lower d means larger queries but faster server computation
- Higher d means smaller queries but slower server computation

### Recursion Trade-offs
- **d=2:** Larger query size, faster server response
- **d=3:** Smaller query size (compression), slower server response
- SealPIR achieves 50% higher throughput than XPIR with d=3 (Figure 11, p.12)

## Record-Size-Specific Notes
- Main benchmarks focus on **288B** and **256B** entries (practical for key-value stores)
- **1-bit entries** benchmarked for comparison with XPIR
- Larger entries (2MB) mentioned in Table 1 (p.7) but not benchmarked in detail
- **Gap for hot-state:** No systematic benchmarks for 32B, 64B, 128B entries

## Foundational Context
- **SealPIR is the foundation for MulPIR** (2019) which extends it for multi-query scenarios
- **Wally** (2024) uses MulPIR under the hood for private search
- SealPIR introduced the oblivious expansion technique that became standard in later PIR schemes
- Uses Microsoft SEAL library (version 2.3.0-4) for FHE operations

## Cross-Reference Notes
- Figure 9 provides direct comparison with XPIR baseline
- Table 3 compares SealPIR and MulPIR side-by-side (recursion d=2)
- Section 7.4 discusses integration with Pung, showing real-world applicability

## Missing Data for Hot-State Analysis
- **No small-DB benchmarks:** Paper focuses on large databases (≥256 MB)
- **No update cost metrics:** Preprocessing time not reported; full rebuild required for any DB change
- **No mutation sensitivity data:** Paper assumes static databases
- **No break-even analysis:** Cannot calculate queries-per-update-cycle without preprocessing time
- **Limited entry size range:** No systematic coverage of 32-256B range for hot-state use case
