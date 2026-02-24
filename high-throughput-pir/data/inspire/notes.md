# InsPIRe Data Extraction Notes

**Paper:** "InsPIRe: Communication-Efficient PIR with Server-side Preprocessing" (2025-1352-3.pdf)
**Authors:** Rasoul Akhavan Mahdavi, Sarvar Patel, Joon Young Seo, Kevin Yeo
**Venue:** 2025 (Google and University of Waterloo, Columbia University)
**Extraction Date:** 2026-02-15 (initial), 2026-02-15 (re-extracted with pdfplumber)

## Extraction Methodology

### Data Sources
- **Table 2 (p.20):** 1-bit entry benchmarks across 1 GB, 8 GB, 32 GB databases
- **Table 3 (p.20):** 64-byte entry benchmarks across 1 GB, 8 GB, 32 GB databases
- **Table 4 (p.22):** 32 KB entry benchmarks across 1 GB, 8 GB, 32 GB databases
- **Table 5 (p.22):** Ring packing comparison (InspiRING vs CDKS vs HintlessPIR packing)
- **Table 6 (p.23):** IPFS application benchmarks
- **Figure 1 (p.3):** Communication vs runtime tradeoff visualization
- **Figures 2-3 (p.20):** Parameter tuning and tradeoff analysis

### Extraction Approach
All data extracted from numerical tables (Tables 2-4) with exact values. InsPIRe paper presents three construction variants:
1. **InsPIRe0** — Ring packing on DoublePIR structure (small entries only, 1-bit focus)
2. **InsPIRe(2)** — Double ring packing (two-level packing)
3. **InsPIRe** — Ring packing + homomorphic polynomial evaluation (arbitrary entry sizes)

Each variant offers communication-computation tradeoffs via the interpolation degree parameter `t`.

### Comparison Baselines Captured
InsPIRe paper benchmarks against 4 existing schemes on same hardware:
- **YPIR** [Menon and Wu, USENIX Security 2024]
- **SimpleYPIR** [variation of YPIR]
- **KSPIR** [recent work]
- **HintlessPIR** [Li et al., 2023]

All baselines measured on Intel Xeon @ 2.6 GHz in single-threaded mode, enabling direct comparison.

## Key Construction Features

### Server-Side Preprocessing Focus
InsPIRe's defining characteristic is **server-side preprocessing with zero offline communication**. This differentiates it from:
- **SimplePIR/DoublePIR:** Require client to download database-dependent hints (10-100× query size)
- **Piano:** Requires streaming entire database offline
- **RLWE-based schemes (XPIR, etc.):** Require client to upload cryptographic keys to server (per-client server storage)

InsPIRe avoids all offline communication while maintaining both high throughput and low query communication.

### InspiRING Ring Packing Algorithm
Core technical innovation: transform LWE ciphertexts to RLWE ciphertext using only **2 key-switching matrices** (vs. log(d) matrices in prior CDKS approach).

**Benefits:**
- 84% smaller key material than CDKS packing (84 KB vs 462 KB for d=2048)
- 5 bits less noise growth (33.4 vs 38.5 bit noise magnitude)
- 28% faster online packing time than CDKS (40 ms vs 56 ms)
- More amenable to preprocessing (majority of operations moved offline)

**Tradeoff:** Slower offline preprocessing (36s vs 11s for CDKS), but this is one-time cost reusable across all clients.

### Homomorphic Polynomial Evaluation
InsPIRe (full variant) combines ring packing with homomorphic polynomial evaluation to support arbitrary entry sizes efficiently. Database entries represented as polynomials, evaluated homomorphically to reduce response size.

**Communication formula (Theorem 12):**
```
Total = dℓ_ks log₂(q) + (N/t) log₂(q) + 4ℓ_gsw d log₂(q) + 2d log₂(q)
       └─ key material ─┘   └─ query ──┘   └─ RGSW query ──┘   └─ response ─┘
```

Parameter `t` (interpolation degree) provides communication-computation tradeoff:
- Small `t` → less computation, more communication
- Large `t` → more computation, less communication

## Benchmark Data Structure

### InsPIRe Variants in CSV
Each variant extracted separately with its parameter configuration:

**InsPIRe0 (1-bit entries only, Tables 2):**
- Based on DoublePIR structure with InspiRING packing
- Upload keys: 84 KB (constant across database sizes)
- Query sizes: 384-2048 KB (scales with database size, same as YPIR)
- Response: 36 KB (constant)
- Single parameter config per database size (no tradeoff curve)

**InsPIRe (1-bit, 64B, 32KB entries — Tables 2, 3, 4):**
- Ring packing + homomorphic polynomial evaluation
- Upload keys: 80 KB (1-bit/64B entries) or 84 KB (32KB entries)
- Response: 52 KB (1-bit/64B) or 96 KB (32KB)
- Multiple parameter configs per database size (communication-computation tradeoff)

**InsPIRe(2) (1-bit, 64B entries — Tables 2, 3):**
- Double ring packing (two-level compression)
- Upload keys: 84 KB (constant)
- Response: 12 KB or 96 KB (varies by config)
- Smallest response sizes due to double compression

### Parameterization and Variant Labels
InsPIRe paper presents multiple parameterizations per database size, labeled in CSV as:
- **"min-comm"** — Minimizes total communication (slower computation)
- **"optimized comm"** — Prioritizes low communication
- **"balanced"** — Balances communication and computation
- **"optimized time"** — Minimizes server time (higher communication)

Different `t` values and gamma parameters create these tradeoff points.

### Baseline Scheme Data
Comparison baselines (YPIR, SimpleYPIR, KSPIR, HintlessPIR) extracted from same tables for consistency. All baselines use same hardware and measurement methodology.

**Note on YPIR:** InsPIRe uses identical lattice parameters to YPIR for InsPIRe0 variant to isolate benefits of new ring packing algorithm.

## Data Completeness and Caveats

### What Was Extracted
✅ **Extracted:**
- All InsPIRe variant benchmarks from Tables 2-4 (1-bit, 64B, 32KB entries)
- Comparison baselines (YPIR, SimpleYPIR, KSPIR, HintlessPIR) from same tables
- Key metrics: query size, response size, upload keys, server time, throughput
- Database sizes: 1 GB, 8 GB, 32 GB
- Entry sizes: 1-bit, 64 bytes, 32 KB
- Parameter tradeoffs (multiple configurations per database size)

### What Was NOT Extracted
❌ **Skipped:**
- **Offline preprocessing times** — Table rows include offline time (e.g., "43 s" for InsPIRe(2) 1 GB), but this is server-side one-time cost, not per-query. Not extracted to avoid confusion with per-query metrics.
- **IPFS application data (Table 6)** — Application-specific benchmarks for peer routing, content discovery, content retrieval. Domain-specific, not general-purpose PIR benchmarks.
- **Packing-only data (Table 5)** — Ring packing microbenchmark comparing InspiRING vs CDKS vs HintlessPIR packing. This is a subroutine benchmark, not end-to-end PIR.
- **Asymptotic complexity** — Theorems 9-11 provide complexity bounds but no concrete values.
- **Noise analysis** — Subgaussian parameters and error growth analysis (important for security/correctness, not performance comparison).
- **Secondary database sizes** — Paper mentions support for varying database shapes, but tables focus on powers of 2 (1/8/32 GB).

### Extraction Decisions

**1. Variant Naming Convention**
InsPIRe paper doesn't assign explicit names to parameter configurations. Numbered sequentially:
- "config-1" — Smallest query (minimum communication, maximum server time)
- "config-N" — Largest query (maximum communication, minimum server time)
- Intermediate configs are ordered by increasing query size / decreasing server time

Rationale: Numbered labels are unambiguous. Query size and server time columns identify tradeoff position.

**2. Total Communication Breakdown**
InsPIRe tables separate upload costs into "Upload (Keys)" and "Upload (Query)" plus "Download". For consistency with prior extractions:
- `query_size` column = "Upload (Query)" value
- `response_size` column = "Download" value
- Upload keys noted in `notes` field (e.g., "upload keys = 84 KB")

This matches SimplePIR convention where hint is separate from query.

**3. Entry Count Calculation**
Database sizes given as power-of-2 bits or bytes. Calculated `db_num_entries`:
- 1 GB, 1-bit entries → 2^33 entries (8,589,934,592)
- 1 GB, 64B entries → 2^24 entries (16,777,216)
- 1 GB, 32KB entries → 2^15 entries (32,768)

**4. Throughput Units**
All InsPIRe tables use **MB/s** (not GB/s). Preserved as reported for consistency.

### Known Limitations

**1. Single Hardware Configuration**
All benchmarks: Intel Xeon @ 2.6 GHz, single-threaded. No multi-threaded or GPU results.

**2. Fixed Security Parameter**
All results use 128-bit security (lattice-estimator [2]) and correctness parameter δ = 2^-40. Different security levels not explored.

**3. CRS Model Assumption**
InsPIRe operates in Common Reference String (CRS) model where random ciphertext components are fixed and shared. Security relies on fresh secret keys per query.

**4. Comparison Baseline Limitations**
Baselines (YPIR, HintlessPIR, etc.) use parameters chosen by InsPIRe authors, not necessarily optimal parameters for those schemes. May not reflect absolute best performance of baseline schemes.

**5. Database Shapes**
Tables focus on square-ish database shapes (N/t values shown in Figures 2-3). Very wide or very tall databases not benchmarked.

## Cross-Paper Observations

### InsPIRe vs YPIR (Server-Side Preprocessing Category)
Both schemes have server-side preprocessing with no offline communication. InsPIRe improvements:
- **Communication:** 50% less query communication (e.g., 241 KB vs 858 KB for 1 GB, 1-bit)
- **Throughput:** Up to 25% higher (e.g., 2200 MB/s vs 7420 MB/s for 1 GB optimized variants)
- **Key Material:** 5× smaller cryptographic keys (80-84 KB vs 462 KB)

Key difference: InspiRING uses 2 key-switching matrices vs YPIR's CDKS packing with log(d) matrices.

### InsPIRe vs HintlessPIR (Server-Side Preprocessing Category)
Both schemes avoid offline communication. InsPIRe improvements:
- **Communication:** 67-93% reduction (e.g., 241 KB vs 2236 KB for 1 GB, 1-bit)
- **Throughput:** Comparable or higher (varies by configuration)

HintlessPIR has larger response sizes (1748-6452 KB vs InsPIRe's 12-96 KB).

### InsPIRe vs SimplePIR/DoublePIR (Client Hint Category)
SimplePIR/DoublePIR require client to download database hint (not shown in InsPIRe tables, but discussed in paper as "10-100× larger than single query"). InsPIRe avoids this cost entirely but has higher per-query communication than schemes with amortized hints.

Tradeoff: InsPIRe better for singular/infrequent queries, SimplePIR better for many queries from same client.

### Hardware Consistency Note
InsPIRe benchmarks at **2.6 GHz** vs:
- YPIR original paper: 2.5 GHz
- HintlessPIR original paper: 3.0 GHz
- Respire original paper: 2.5 GHz

InsPIRe baselines re-measured at 2.6 GHz for fair comparison (unlike cross-paper comparisons from prior extractions).

## Parameter Details (Table 1, p.19)

### InsPIRe0 Parameters
- **First layer:** d=1024, log₂(q)=32, σ_χ=6.4, p=256, ℓ_KS=3, z_KS=2^19
- **Second layer:** d=2048, log₂(q)=56, σ_χ=6.4, p=8192, ℓ_KS=3, z_KS=2^19

Uses identical parameters to YPIR to isolate benefits of InspiRING.

### InsPIRe(2) Parameters
- d=2048, log₂(q)=53, σ_χ=6.4, p=65536, ℓ_KS=3, ℓ_GSW=-, z_KS=2^19

### InsPIRe Parameters
- d=2048, log₂(q)=56, σ_χ=6.4, p=65535, ℓ_KS=3, ℓ_GSW=3, z_KS=2^19, z_GSW=2^19

All provide 128-bit security (lattice-estimator) and δ=2^-40 correctness.

## Use Cases Highlighted in Paper

1. **Singular Query** — User makes only one query, no amortization of setup costs
2. **Cold Start** — PIR query at device startup, no time for offline phase
3. **User Anonymity** — Tor-like contexts where per-client state breaks anonymity
4. **Large User Bases** — Millions of users (e.g., browser password leak checks), server storage for per-client keys infeasible
5. **Database Changes** — Frequently updating databases where client hints become stale

InsPIRe optimized for all these scenarios due to zero offline communication requirement.

## Notable Quotes

> "InsPIRe is the first private information retrieval (PIR) construction simultaneously obtaining both high-throughput and low query communication while using only server-side preprocessing (meaning no offline communication)." (Abstract, p.1)

> "Compared to YPIR, InsPIRe requires 5x smaller cryptographic keys, requires up to 50% less online query communication while obtaining up to 25% higher throughput." (Abstract, p.1)

> "InspiRING only requires two key-switching matrices whereas prior approaches needed logarithmic key-switching matrices." (Abstract, p.1)

> "InsPIRe can achieve 78-93% reduction in communication whilst still having better throughput than HintlessPIR and YPIR." (Section 1.2, p.5)

## Future Work Suggestions (from Paper)

- Extension to non-power-of-two interpolation degrees (Appendix G.3)
- Multivariate polynomial evaluation for further optimization (Appendix G.2)
- Approximate gadget decomposition for reduced communication (Appendix G)
- Multi-query batching extensions (Appendix F.1)

## Summary Statistics

**Total benchmark rows extracted:** 108
- InsPIRe0: 3 rows (1-bit entries only, Tables 2)
- InsPIRe: 53 rows (1-bit, 64B, 32KB entries, Tables 2-4, multiple configs per db size)
- InsPIRe(2): 22 rows (1-bit, 64B entries, Tables 2-3, multiple configs per db size)
- Comparison baselines: 30 rows (YPIR: 3, SimpleYPIR: 9, KSPIR: 9, HintlessPIR: 9)

**Database sizes:** 1 GB, 8 GB, 32 GB (3 sizes)
**Entry sizes:** 1-bit, 64 bytes, 32 KB (3 sizes)
**Hardware:** Intel Xeon @ 2.6 GHz, single-threaded
**Security:** 128-bit, δ=2^-40 correctness

**Provenance:** All data from Tables 2-4 with exact table/page references in CSV.
