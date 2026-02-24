# WhisPIR Data Extraction Notes

**Source Paper:** "WhisPIR: Stateless Private Information Retrieval with Low Communication"
**Authors:** Leo de Castro, Kevin Lewi, G. Edward Suh
**Affiliations:** Meta, MIT, Cornell University
**File:** kickstart/papers/2024-266.pdf
**Extracted:** 2026-02-15 (initial), 2026-02-15 (re-extracted with pdfplumber)

## What Was Extracted

### Figures Extracted
- **Figure 1 (p.9):** WhisPIR performance with varying parameters for 1 GB database - bar charts showing different chunk configurations
- **Figure 2 (p.9):** Communication vs. computation trade-off plot - includes explicit values for Spiral and SimplePIR baselines
- **Figure 3 (p.9):** Effect of splitting index representation - demonstrates sub-second latency with <1 MB communication
- **Figure 4 (p.11):** WhisPIR performance for various database sizes (1, 8, 16, 32 GB) with HintlessPIR comparison
- **Figure 5 (p.12):** Comparison between WhisPIR and stateful PIR - reusable vs per-query communication breakdown

### Tables Extracted
- **Table 1 (p.6):** Optimal generators for index expansion - NOT performance benchmarks (rotation counts only)
- **NO OTHER TABLES:** This paper does NOT provide numerical benchmark tables

### Comparison Baselines Captured
The paper benchmarks WhisPIR against:
- **Spiral** - stateful RLWE-based PIR (authors ran on same hardware)
- **SimplePIR** - stateful LWE-based PIR (authors ran on same hardware)
- **HintlessPIR** - stateless PIR (values taken from LMRSW23 paper Tables 1 & 2)

## What Was Skipped

### Detailed Numerical Data
**CRITICAL LIMITATION:** This paper presents virtually all performance data in GRAPHS rather than tables. Only two explicit numerical values are provided in text:
- Spiral: 15800 KB communication, 2.1 seconds for 1 GB (Figure 2 caption)
- SimplePIR: 126000 KB communication, 0.125 seconds for 1 GB (Figure 2 caption)

All WhisPIR-specific values had to be approximated from figure descriptions or inferred from qualitative statements.

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation)
- Security proofs and parameter selection methodology
- BGV homomorphic encryption implementation details

### Application-Specific Results
- Blocklist checking application (Section 5) - demonstrates practical use but no separate benchmarks
- Cuckoo hashing implementation details
- Real-world deployment considerations

### Cryptographic Details
- Index expansion algorithm optimizations (Algorithm 1)
- Non-compact BGV variant details (Section 2.2)
- Rotation key precomputation methodology (Section 3.2)
- Modulus switching techniques (Appendix A.4)

## Approximated Values

**ALL WhisPIR benchmark values are approximated** from figures due to lack of numerical tables:
- Communication sizes (~600 KB, ~800 KB, ~1000 KB) - estimated from Figure 1, 2, 3 visual scales
- Server times (~6 s, ~0.7 s, <1 s, ~21 s, ~29 s, ~20 s) - estimated from Figure 1, 2, 4 visual scales
- Marked with `approximated=true` in benchmarks.csv

**Explicit values from text:**
- Spiral and SimplePIR baselines (Figure 2 caption) - marked `approximated=false`
- "~100 milliseconds per gigabyte" for SimplePIR (text, p.11)
- "120 queries for 1 GiB database" for Spiral break-even (text, p.11)

**HintlessPIR values** referenced from original paper [LMRSW23] - no explicit numbers provided in WhisPIR paper.

## Data Extraction Caveats

### Database Sizes and Entry Sizes
- **Database sizes benchmarked:** 1 GB, 8 GB, 16 GB, 32 GB
- **Entry sizes:** Primarily small entries (≤ 256 bytes), except one 8 GB database with 32 KB entries
- **HintlessPIR comparison databases:**
  - 0.25 GB: 256-byte entries
  - 0.5 GB: 8-byte entries
  - 1 GB: 1-byte entries
  - 8 GB: 32 KB entries
- **Spiral/SimplePIR baselines:** 32-byte entries

### Hardware Environment
- **CPU:** Intel i7 @ 2.5 GHz
- **RAM:** 32 GB
- **Thread model:** All benchmarks single-threaded
- **Compiler:** Not specified in paper

**HintlessPIR hardware (from LMRSW23):**
- CPU: Intel Xeon @ 3.0 GHz (0.5 GHz faster)
- Paper notes this difference but uses exact times from LMRSW23 to avoid inaccuracies

### Performance Metrics

**Communication:**
- Total communication = query upload + response download (no offline state)
- "Minimum communication" points = leftmost points on communication-computation curves
- WhisPIR communication is fully stateless (all communication per-query)
- Spiral/SimplePIR communication includes reusable state + per-query portion

**Computation:**
- Server time measured on single thread
- "Sweet-spot" trade-offs marked with (*) in Figure 4
- Parameter tuning allows wide range: 10× computation savings for 2× communication increase
- "Database scan time" dominates for optimized parameters (depends on log(p), n, modulus size)

**Statelessness:**
- WhisPIR: fully stateless, ephemeral clients, no offline phase
- Spiral/SimplePIR: stateful (large client digests or per-client server state)
- HintlessPIR: stateless (no preprocessing)

### Parameter Variations
WhisPIR has many tunable parameters affecting performance:
- **Chunking:** Database split into 1, 4, 8, 16 chunks (affects communication-computation tradeoff)
- **Plaintext modulus log(p):** 1, 3, 8 (higher = faster database scan, affects rate)
- **Polynomial degree n:** 2^12 or 2^13 (depends on database size)
- **Index splitting:** 1, 2, or 4 index vectors (reduces rotation count)

Figure 1 demonstrates these variations for 1 GB database. All other database sizes have similar shapes.

### Comparison Context

**Statefulness comparison (Figure 5):**
- SimplePIR digest dominates communication (>95% of total)
- Spiral has lower per-query communication than WhisPIR but high reusable state
- WhisPIR is optimal for stateless setting (no opportunity for offline phase)

**Break-even analysis (text, p.11):**
- Spiral outperforms WhisPIR communication after N queries:
  - 1 GB: 120 queries
  - 8 GB: 58 queries
  - 16 GB: 26 queries
- SimplePIR never outperforms WhisPIR communication (even with amortization)

**Entry size sensitivity:**
- WhisPIR optimal for ≤ 256-byte entries
- For 32 KB entries (8 GB database), WhisPIR has lower communication than HintlessPIR but higher computation
- "We leave for future work to determine the smallest database entry size for which WhisPIR can no longer strictly outperform HintlessPIR" (p.10)

## Record-Size-Specific Notes
- Main benchmarks focus on small entries (≤ 256 bytes) suitable for:
  - Blocklist checking (32-byte hashed URLs)
  - Certificate transparency lookups
  - Metadata-hiding messaging
- Single 8 GB benchmark with 32 KB entries shows performance degradation vs HintlessPIR
- Paper does not explore intermediate entry sizes (512 bytes - 16 KB range)

## Cross-Reference Notes
- HintlessPIR values from [LMRSW23, Tables 1 & 2] but not reproduced numerically in WhisPIR paper
- Spiral implementation: https://github.com/menonsamir/spiral
- SimplePIR implementation: https://github.com/ahenzinger/simplepir
- All Spiral and SimplePIR benchmarks run by WhisPIR authors on same hardware

## Extraction Limitations

**MAJOR LIMITATION: Lack of numerical tables**
Unlike YPIR and Respire papers which provide explicit benchmark tables, WhisPIR presents data almost entirely in graphs. This creates several issues:
1. **Low precision:** Visual estimates from graphs have ~5-10% error
2. **Incomplete data:** Many data points visible in figures but no exact values
3. **Missing details:** No query/response size breakdowns, no throughput numbers
4. **Comparison difficulty:** Hard to align WhisPIR data with other papers' table-based data

**Recommended approach for downstream analysis:**
- Use WhisPIR data for **qualitative comparisons only** (orders of magnitude, trends)
- Note that WhisPIR benchmarks are **approximate** when comparing to precise table data from other papers
- For quantitative analysis, consider reaching out to authors for numerical data

**Alternative data source:**
The WhisPIR paper references running Spiral and SimplePIR on their hardware. If needed, could extract more precise SimplePIR/Spiral data from those original papers and adjust for hardware differences (2.5 GHz vs other benchmarks).

## Key Insights from Paper

### Statefulness as Core Contribution
WhisPIR's main innovation is **fully stateless operation**:
- No client-side database digest (unlike SimplePIR)
- No per-client server state (unlike Spiral's uploaded evaluation keys)
- Ephemeral clients appear with only public parameters
- Critical for applications with:
  - Frequent database updates
  - Many clients (storage concerns)
  - New/first-time clients (no opportunity for preprocessing)

### Communication-Computation Tradeoff
WhisPIR provides **wide tunable range**:
- Can achieve sub-second latency with <1 MB communication (1 GB database)
- Can achieve minimum communication (~600 KB for 1 GB) with longer latency (~6 s)
- Tradeoff curve shape is ~1/x (diminishing returns at extremes)
- "Sweet-spot" marked in Figure 4 balances both dimensions

### Index Expansion Optimization
Novel optimization when **only one rotation key is available**:
- Traditional methods: rotate ciphertext iteratively (π, π², π³, ...)
- WhisPIR: "rotate the key, not the ciphertext" - precompute rotations on server side
- Splitting index into multiple shorter vectors reduces rotation count superlinearly
- Example: 4 vectors of 64 elements = 768 rotations vs 1 vector of 256 elements = 7168 rotations (9.3× reduction)

### Application Focus: Blocklist Checking
Section 5 describes concrete use case:
- E2EE messaging services checking URLs against malicious blocklist
- Use Cuckoo hashing to convert keyword lookup to index lookup
- Each query checks 2 locations (Cuckoo hash property)
- "Fine-grain query batching" = single client makes 2 queries per URL
- Requirements match WhisPIR strengths: stateless, low communication, frequent updates
