# Spiral Data Extraction Notes

**Source Paper:** "Spiral: Fast, High-Rate Single-Server PIR via FHE Composition"
**Authors:** Samir Jordan Menon, David J. Wu
**File:** kickstart/hotPIR/2022-368.pdf
**Extracted:** 2026-02-22
**Note:** Plan incorrectly listed this as 2021-1081.pdf, but that file contains OnionPIR (2021). This is Spiral published in 2022.

## What Was Extracted

### Tables Extracted
- **Table 1 (p.27):** Parameter sets for Spiral - two database configurations (256B and 100KB records)
- **Table 2 (p.29):** Main performance comparison - Spiral and SpiralStream vs SealPIR, FastPIR, OnionPIR for three database configs
- **Table 3 (p.30):** Comparison of all four Spiral variants (Spiral, SpiralStream, SpiralPack, SpiralStreamPack)
- **Table 4 (p.32):** Streaming setting performance - throughput measurements for various systems
- **Table 5 (p.32):** Maximum-rate and maximum-throughput configurations

### Figures Extracted
- **Figure 2 (p.31):** Server computation time vs database size - used for validation
- **Figure 3 (p.31):** Server throughput in streaming setting - approximated some data points for smaller databases

### Comparison Baselines Captured
The paper benchmarks Spiral against:
- **SealPIR** (Angel et al., 2018)
- **FastPIR** (AYA+21)
- **OnionPIR** (MCR21, 2022)
- All baseline data extracted from Table 2

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation)
- Security proofs and correctness theorems
- Noise analysis formulas

### Derived/Normalized Data
- Rate calculations (ratio of record size to response size) - can be derived from extracted data
- Throughput comparisons as multiples (e.g., "2× faster than OnionPIR") - raw data extracted instead
- Monetary cost estimates (AWS pricing) - application-specific, not raw performance

### Application-Specific Results
- Private video streaming cost analysis (Section 5.3) - application-level analysis
- Private voice calls (Addra application)
- Private Wikipedia access benchmarks

### Implementation Details
- Parameter selection methodology (Section 5.1)
- Algorithm pseudocode
- CRT/SIMD optimization details
- Modulus choice rationale

## Approximated Values

Values read from figures rather than tables:
- **Figure 3:** Streaming throughput for small databases (2^12, 2^16, 2^20 records with 10 KB each)
- Marked with `approximated=True` in benchmarks.csv

## Data Extraction Caveats

### Database Size and Entry Count
- Main configurations: 268 MB (2^20 × 256B), 7.9 GB (2^18 × 30 KB), 1.6 GB (2^14 × 100 KB)
- Spiral designed for moderate-to-large records (256B to 100KB+)
- SpiralPack variant optimized for larger records with packing technique

### Hardware Environment
- CPU: Intel Xeon Platinum 8124M @ 3 GHz (AWS EC2 c5n.2xlarge instance)
- RAM: 21 GB
- All measurements: single-threaded execution
- SIMD: AVX2 and AVX-512 instruction sets enabled
- Compiler: Clang 12

### Performance Metrics
- "Rate" = ratio of record size to response size (higher is better)
- "Throughput" = server processing speed (MB/s or GB/s)
- Public parameter size varies: 14-47 MB for Spiral, up to 125 MB for SpiralStreamPack
- Query size varies significantly: 14 KB for static, 8-344 KB for streaming variants

### Communication Metrics
- Query size: 14 KB (base Spiral), 8-344 KB (SpiralStream), 14-47 MB (SpiralPack variants)
- Response size: varies with record size and variant
- Offline hint size: 0 bytes for all Spiral variants (client-light)
- Public parameters: reusable across queries, database-dependent

### Preprocessing and Updates
- **Critical finding:** Spiral does NOT support incremental database updates
- Public parameters are database-dependent and must be regenerated for any DB change
- No update benchmarks reported in the paper
- Setup phase (Construction 4.1): key generation, Regev-to-GSW conversion keys, automorphism keys
- Preprocessing time not explicitly benchmarked separate from query processing

### Variant Naming
- "Spiral" = base variant optimized for balanced performance
- "SpiralStream" = optimized for streaming setting (query reused across multiple databases)
- "SpiralPack" = uses packing for higher rate at expense of larger public parameters
- "SpiralStreamPack" = combination of streaming and packing optimizations

## Update Metrics Analysis

**Does Spiral support database updates?**
- NO - Spiral assumes static databases
- Public parameters (pp) are generated during Setup phase and are database-dependent
- Any database change requires re-running Setup to generate new public parameters
- No discussion of incremental updates, mutation sensitivity, or update costs in the paper

**What would an update cost?**
- Full rebuild: regenerate all public parameters (14-47 MB depending on variant)
- Setup time not separately benchmarked
- Estimated cost: similar to preprocessing phase (not quantified in paper)

**Why is this a limitation for hot-state PIR?**
- Hot-state use cases (Ethereum state, blockchain indexing) require frequent updates
- Full parameter regeneration for every state change would be prohibitive
- No amortization possible - each update is full cost

## Record-Size-Specific Notes

### Small Records (256 bytes)
- Base Spiral achieves rate of 0.0122 for 268 MB database (2^20 × 256B)
- Query size: 14 KB, Response: 21 KB, Computation: 1.69 s
- Well-suited for this size range

### Moderate Records (30 KB)
- Base Spiral: query 66 KB, response 74 KB, computation 24.46 s for 7.9 GB
- Optimal configuration for OnionPIR comparison

### Large Records (100 KB)
- Base Spiral: query 14 KB, response 242 KB, computation 4.92 s for 1.6 GB
- SpiralPack achieves better rate for large records

### Very Small Records (<256B)
- No benchmarks reported for 32B, 64B, 128B entry sizes
- Gap in data for smallest record sizes relevant to Ethereum use case

## Cross-Reference Notes

- Table 2 provides direct comparison with SealPIR, FastPIR, OnionPIR
- Table 3 shows all four Spiral variants on same databases
- Table 4 focuses on streaming setting with throughput optimization
- Figure 3 visualizes throughput vs database size tradeoffs
- Section 5.2 explains implementation details and experimental setup

## Provenance Notes

All data points include:
- Source: "Spiral" (paper abbreviation)
- Table/Figure: specific location in paper
- Page: page number
- Approximated: True/False flag
- CPU and RAM: hardware specifications
- Notes: clarifying context for each measurement

## Re-Extraction Verification (Plan 06-06, 2026-02-22)

### Methodology
Used pdfplumber text extraction to verify all 15 rows against Table 2 (p.29), Table 3 (p.30), and Table 4 (p.32) of 2022-368.pdf.

### Corrections Made

**1. SpiralPack 7.9GB server_time: 17.07s → 17.69s**
- Table 3 (p.30) clearly shows SpiralPack computation for 2^18×30KB database is 17.69s
- The original value of 17.07s did not match the paper
- pdfplumber extraction: "Computation 52.99s 24.52s 9.00s 17.69s 5.33s" (Table 3 row order: BestPrevious, Spiral, SpiralStream, SpiralPack, SpiralStreamPack)

### Cross-Check Results

All other values verified and confirmed accurate:
- Table 2 (p.29): Spiral base (1.69s/24.46s/4.92s), SpiralStream (0.85s/8.99s/2.38s) — all match
- Table 3 (p.30): SpiralPack (1.37s/17.69s/4.58s), SpiralStreamPack (0.42s/5.33s/1.21s) — match after correction
- Query sizes, response sizes, and DB configurations all verified
- Table 4 (p.32): Streaming setting with 10KB entries — approximated values (Table 4 shows throughput in MB/s, server times ~1.0-1.8s are derived approximations)
- All provenance references (table_figure, page) verified against actual PDF pages

### Note on Table 2 vs Table 3 Minor Differences
Table 2 (p.29) and Table 3 (p.30) show slightly different values for the same schemes due to rounding:
- Spiral base 268MB: 1.69s (Table 2) vs 1.68s (Table 3) — CSV uses Table 2 value, attributed correctly
- SpiralStream 268MB: 0.85s (Table 2) vs 0.86s (Table 3) — CSV uses Table 2 value, attributed correctly
These minor differences are within rounding error and the CSV correctly attributes each to its source table.
