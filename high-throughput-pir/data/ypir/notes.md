# YPIR Data Extraction Notes

**Source Paper:** "YPIR: High-Throughput Single-Server PIR with Silent Preprocessing"
**Authors:** Samir Jordan Menon, David J. Wu
**File:** kickstart/papers/2024-270.pdf
**Extracted:** 2026-02-15 (initial), 2026-02-15 (re-extracted with pdfplumber)

## What Was Extracted

### Tables Extracted
- **Table 1 (p.18):** YPIR parameters - captured in features.yaml as construction parameters
- **Table 2 (p.19):** Main performance comparison - YPIR vs SimplePIR, DoublePIR, HintlessPIR, Tiptoe for 1/8/32 GB databases
- **Table 3 (p.21):** YPIR server computation breakdown - SimplePIR step, DoublePIR step, packing step
- **Table 4 (p.22):** YPIR query size breakdown - c1, c2, pk components
- **Table 5 (p.24-25):** LWE-to-RLWE packing comparison - Tiptoe, HintlessPIR, Chen et al. approaches
- **Table 6 (p.25):** Certificate Transparency application costs - weekly server costs per client
- **Table 8 (p.41):** Extended comparison including SimplePIR* and DoublePIR* (authors' optimized implementations)

### Figures Extracted
- **Figure 2 (p.21):** Server throughput vs database size - read approximate values for cross-validation
- **Figure 3 (p.22):** Throughput vs communication tradeoffs
- **Figure 4 (p.23):** Cross-client batching throughput - extracted batch size k=4 data point

### Comparison Baselines Captured
The paper benchmarks YPIR against:
- **SimplePIR** (Henzinger et al., 2023) - both reference implementation and authors' optimized version (SimplePIR*)
- **DoublePIR** (Henzinger et al., 2023) - both reference and optimized versions (DoublePIR*)
- **HintlessPIR** (Lazzaretti et al., 2024)
- **Tiptoe** (Henzinger et al., 2023) - hintless variant of SimplePIR

All baseline data extracted from Table 2 and Table 8.

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation) - not empirical
- Security proofs and reductions
- Correctness error formulas and bounds (e.g., δ ≤ 2^-40)

### Derived/Normalized Data
- Communication-computation tradeoff curves (Figure 3) - complex multi-instance configurations
- Ratio comparisons (e.g., "YPIR is 2-6× faster") - can be derived from raw data
- Amortized costs across multiple queries

### Application-Specific Results
- Certificate Transparency cost analysis (Table 6) - AWS pricing, not raw performance
- Password breach checking application (Section 4.6) - mentions YPIR+SP variant but limited benchmark data
- Real-time auditing cost comparisons

### Implementation Details
- Parameter selection methodology (Section 3.2)
- Algorithm pseudocode
- NTT optimization details (Section 4.1)

## Approximated Values

Values read from figures rather than tables:
- **Figure 4:** Cross-client batching throughput for k=4 (~16 GB/s for YPIR, ~17 GB/s for SimplePIR/DoublePIR)
- Marked with `approximated=true` in benchmarks.csv

## Data Extraction Caveats

### Database Size and Entry Count
- Database sizes: 1 GB (2^33 1-bit entries), 8 GB (2^36 1-bit entries), 32 GB (2^38 1-bit entries)
- Entry size: 1-bit records for main benchmarks (except YPIR actually encodes 8-bit elements Z_N where N=256)
- Large record support mentioned for YPIR+SP variant (32-64 KB records) but limited benchmark data

### Hardware Environment
- CPU: Intel Xeon Platinum 8375C @ 2.9 GHz (AWS EC2 r6i.16xlarge)
- RAM: 512 GB
- All measurements: single-threaded execution
- SIMD: AVX2 and AVX-512 instruction sets enabled
- Compiler: GCC 11

### Throughput Metrics
- "Server throughput" = ratio of database size to query processing time (GB/s/core)
- Measured on single core to provide fair comparison
- Memory bandwidth = 14.6 GB/s (measured with STREAM benchmark)
- Effective throughput with cross-client batching = k·ℓ/T where k=batch size, ℓ=DB size, T=time for all k queries

### Communication Metrics
- Query size includes: LWE encodings c1, c2 + packing parameters pk
- Response size: varies by scheme (YPIR has small fixed response, SimplePIR scales with √N)
- Offline hint size: 0 for YPIR/HintlessPIR/Tiptoe, non-zero for SimplePIR/DoublePIR
- Units: KB = 2^10 bytes, MB = 2^20 bytes, GB = 2^30 bytes

### Preprocessing
- Preprocessing throughput = speed of offline server computation (MB/s/core)
- YPIR uses NTT-based approach (10-15× faster than SimplePIR/DoublePIR)
- Preprocessing is one-time cost per database update
- SimplePIR/DoublePIR: ~4.5 MB/s/core (reference), YPIR/optimized: ~48.7 MB/s/core

### Variant Naming
- "reference impl" = official implementation from paper authors
- "optimized" or "*" suffix = YPIR authors' implementation with their parameters
- The * variants (SimplePIR*, DoublePIR*) use YPIR parameters from Table 1 and faster preprocessing

## Record-Size-Specific Notes
- Main benchmarks focus on 1-bit retrieval (relevant for Certificate Transparency SCT auditing)
- YPIR+SP variant mentioned for large records (32-64 KB) in password breach checking application
- YPIR+SP applies packing to SimplePIR instead of DoublePIR to support larger records
- Limited quantitative data for YPIR+SP (only mentioned in text, no full table)

## Cross-Reference Notes
- Table 8 (Appendix D) provides direct comparison with authors' SimplePIR*/DoublePIR* implementations
- These are faster than reference implementations due to parameter tuning and optimizations
- Cross-client batching results (Figure 4) show effective throughput, not raw per-query time
