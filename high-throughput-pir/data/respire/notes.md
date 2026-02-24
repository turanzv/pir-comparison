# Respire Data Extraction Notes

**Source Paper:** "Respire: High-Rate PIR for Databases with Small Records"
**Authors:** Alexander Burton, Samir Jordan Menon, David J. Wu
**File:** kickstart/papers/2024-1165.pdf
**Extracted:** 2026-02-15 (initial), 2026-02-15 (re-extracted with pdfplumber)

## What Was Extracted

### Tables Extracted
- **Table 1 (p.18):** Main single-query performance comparison - Respire vs Spiral, SimplePIR, HintlessPIR, YPIR for 256 MB/1 GB/8 GB databases
- **Table 2 (p.20):** Batch query comparison - Respire vs Vectorized BatchPIR for batch sizes T=32 and T=256
- **Table 3 (p.23):** Database dimensions (ν1, ν2, ν3) - used for understanding parameter choices
- **Table 4 (p.53):** Batching parameters with hashing - details on batch codes configuration
- **Table 5 (p.54):** Gadget parameters - implementation details

### Figures Referenced
- **Figure 5 (p.19):** Server throughput vs database size comparison with Spiral
- **Figure 6 (p.19):** Server computation breakdown (first dimension, folding, query expansion)
- **Figure 7 (p.21):** Batch query performance vs batch size
- **Figure 8 (mentioned p.21):** Batch computation breakdown by batch size

### Comparison Baselines Captured
The paper benchmarks Respire against:
- **Spiral** (Menon & Wu, 2022) - previous state-of-the-art RLWE-based scheme with client-specific parameters
- **SimplePIR** (Henzinger et al., 2023) - high-throughput scheme with offline hint download
- **HintlessPIR** (Lazzaretti et al., 2024) - no offline communication
- **YPIR** (Menon & Wu, 2024) - silent preprocessing scheme
- **Vectorized BatchPIR** (Mughees & Ren, 2023) - batch PIR comparison

All baseline data extracted from Table 1 and Table 2.

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity analysis
- Security proofs and RLWE hardness reductions
- Correctness error bounds (per-query error ≤ 2^-40)
- Noise growth analysis

### Derived/Normalized Data
- Communication-computation tradeoff curves
- Ratio comparisons (e.g., "4.5× smaller communication")
- Amortization analysis across multiple queries

### Implementation Details
- Parameter selection methodology (Section 4.1)
- Algorithm pseudocode (Constructions 3.2, 3.3)
- Query packing/unpacking details (Appendix B)
- Response compression details (Appendix C)
- Ring switching implementation

### Application-Specific Results
- Private blocklist lookup scenarios
- Private DNS query use cases
- Comparison with number-theoretic schemes (Gentry-Ramzan) - only mentioned qualitatively

## Approximated Values

No values were approximated from figures for the main benchmarks - all data came from Tables 1 and 2.

## Data Extraction Caveats

### Database Size and Entry Count
- Database sizes: 256 MB (2^20 records), 1 GB (2^22 records), 8 GB (2^25 records)
- Entry size: Fixed at 256 bytes for all benchmarks
- Scheme is optimized for small records (tens to hundreds of bytes)

### Hardware Environment
- CPU: Intel Xeon Platinum 8488C @ 2.4 GHz (AWS EC2 r7i.8xlarge)
- RAM: 256 GB
- Compiler: Not specified in extracted sections
- All measurements from reference implementations run on same system

### Throughput Metrics
- "Server throughput" = ratio of database size to server computation time (MB/s, not GB/s like YPIR)
- Throughput calculated as: DB_size / server_time
- Does not include client-side computation or communication time

### Communication Metrics
- **Offline upload**: Client sends public parameters (query key) to server once, reusable across queries
- **Offline download**: 0 for Respire (unlike SimplePIR which requires hint download)
- **Online query size**: Client to server per query
- **Online response size**: Server to client per query
- Total online communication = query_size + response_size

### Batch Query Metrics
- Batch sizes tested: T = 4, 8, 16, 32, 64, 128, 256
- Table 2 reports per-query metrics (total time/batch size, total communication/batch size)
- Uses probabilistic batch codes to amortize first dimension processing
- Query expansion cost scales linearly with batch size (becomes bottleneck for large batches)

### Preprocessing
- Server preprocessing: Packs database records into ring elements, applies NTT
- Preprocessing throughput not reported in tables
- Preprocessing cost: 16.8s (256 MB), 569s (8 GB)

### Client Computation
- Setup: max 80 ms (generates keys, parameters)
- Query generation: max 148 ms
- Response decoding: max 7 ms
- All client costs much smaller than server computation

### Variant Naming
- "single-query" = base Respire construction (Construction 3.2)
- "batch T=X" = batched Respire (Construction 3.3) with batch size X

### Units
- KB = 2^10 bytes, MB = 2^20 bytes, GB = 2^30 bytes
- Time in seconds (s)
- Throughput in MB/s (megabytes per second)

## Record-Size-Specific Notes
- All benchmarks use 256-byte records (representative of DNS queries, hash values, small metadata)
- Respire is specifically designed and optimized for small records
- Techniques (subring embedding, dimension reduction) become less beneficial for large records
- Paper notes that for large records (few KB), Respire ≈ Spiral

## Comparison with Other Papers
- SimplePIR, HintlessPIR, YPIR numbers in Table 1 are measured on Respire's hardware (Intel Xeon Platinum 8488C)
- These differ from numbers in original papers due to different hardware
- YPIR numbers here differ slightly from YPIR paper (which used 8481C CPU)

## Key Design Decisions Captured
- Ring dimensions: d1 = 2048 (main ring), d2 = d3 = 512 (reduced ring for records)
- Plaintext modulus: p = 2^4 = 16
- Main modulus: q1 ≈ 2^56
- Reduced moduli: q2 ≈ 2^24, q3 = 2^8
- Database hypercube dimensions vary by DB size (see Table 3)

## Cross-Reference Notes
- Table 3 provides parameter breakdown (ν1, ν2, ν3 dimensions) for each database size
- Table 4 extends to batch setting with hashing parameters
- Appendices B and C contain full algorithm specifications
- Comparison numbers consistent with claims in abstract and introduction
