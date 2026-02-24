# HintlessPIR Data Extraction Notes

**Source Paper:** "Hintless Single-Server Private Information Retrieval"
**Authors:** Baiyu Li, Daniele Micciancio, Mariana Raykova, Mark Schultz-Wu
**Affiliations:** Google, UCSD
**File:** kickstart/papers/2023-1733-2.pdf
**Extracted:** 2026-02-15 (initial), 2026-02-15 (re-extracted with pdfplumber)

## What Was Extracted

### Tables Extracted
- **Table 1 (p.28):** Communication costs - query size, response size, hint/parameter sizes for HintlessPIR, Tiptoe PIR, SimplePIR, DoublePIR, and Spiral
- **Table 2 (p.28-29):** Computational costs (single-threaded) - server online time, throughput, preprocessing time, client recovery time
- **Table 3 (p.30):** Multi-threading computational costs - 4-core parallel execution for HintlessPIR and SimplePIR

### Figures Extracted (for context)
- **Figure 1:** Theoretical efficiency summary (asymptotic bounds)
- **Figure 2:** LWEPIR scheme diagram
- **Figure 3:** LinPIR scheme specification
- **Figure 5:** Bandwidth and latency comparison for initial query (referenced in notes but values from tables)

### Comparison Baselines Captured
The paper benchmarks HintlessPIR against:
- **Tiptoe PIR** - hintless variant of SimplePIR
- **SimplePIR** - stateful LWE-based PIR with client hint
- **DoublePIR** - two-level SimplePIR variant
- **Spiral** - RLWE-based PIR with client parameters

All baselines benchmarked on same hardware by HintlessPIR authors.

## Two Constructions in This Paper

**IMPORTANT:** This paper presents TWO constructions:

### Construction 1: HintlessPIR (primary focus)
- Eliminates client preprocessing from SimplePIR
- Uses homomorphic encryption with composable preprocessing
- Benchmarked extensively (Tables 1, 2, 3)
- Better concrete efficiency than Construction 2

### Construction 2: TensorPIR (secondary)
- Reduces communication from O(√N) to O(∛N) in database size
- Uses RLWE encryption with preprocessing to outsource LWE decryption
- Less practical for databases tested (Section 7.3, p.30)
- No dedicated benchmark table (mentioned as "does not have advantage for databases in Tables 1 and 2")

**Extraction decision:** Focus on HintlessPIR (Construction 1) as it has concrete benchmarks and practical relevance. TensorPIR noted in features.yaml but not separately benchmarked.

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (Figure 1)
- Security proofs and reductions
- Correctness proofs
- LinPIR formal definition and security analysis

### Cryptographic Details
- Homomorphic encryption with composable preprocessing (Section 3)
- LinPIR protocol specification (Figure 3, Section 4)
- NTT precomputation optimization details
- RLWE parameter selection methodology

### TensorPIR Construction
- Full description of Construction 2 (Section 6)
- TensorPIR concrete parameter estimation (Section 7.3)
- Asymptotic analysis showing when TensorPIR becomes competitive

### Application-Specific Analysis
- Streaming setting analysis (Section 7.2)
- Anonymous queries discussion
- Certificate Transparency use case references

## Approximated Values

**All values are exact from tables** - marked `approximated=false` in benchmarks.csv.

No approximations needed - paper provides comprehensive numerical tables.

## Data Extraction Caveats

### Database Sizes and Entry Sizes
Five database configurations tested:
1. **2^20 × 8B** = 8 MB (small database, 8-byte entries)
2. **2^20 × 256B** = 268 MB (medium database, 256-byte entries)
3. **2^26 × 8B** = 537 MB (medium database, 8-byte entries)
4. **2^30 × 1B** = 1.07 GB (large database, 1-byte entries)
5. **2^18 × 32KB** = 8.59 GB (extra-large database, 32 KB entries)

**Entry size diversity:** Tested 1-byte, 8-byte, 256-byte, and 32 KB entries - covers wide range of use cases.

### Hardware Environment
- **CPU:** Intel Sapphire Rapids @ 3.0 GHz (AWS r7iz.4xlarge)
- **RAM:** 128 GB
- **Single-threaded benchmarks:** Tables 1 and 2
- **Multi-threaded benchmarks:** Table 3 (4 cores)
- **Compiler:** Not specified

**Note:** WhisPIR paper notes this CPU is 0.5 GHz faster than their 2.5 GHz benchmarking machine but uses exact times from this paper.

### Performance Metrics

**Server Online Time:**
- Time to process single query (excludes preprocessing)
- Measured on single thread (Tables 1-2) or 4 threads (Table 3)
- Does NOT include client recovery time

**Server Throughput:**
- Calculated as: database_size / server_online_time
- Reported in MB/s (converted to GB/s in some text references)
- Single-threaded: HintlessPIR ranges from 35 MB/s (8 MB DB) to 6376 MB/s (8.59 GB DB)
- Four-threaded: HintlessPIR ranges from 70 MB/s (8 MB DB) to 20530 MB/s (8.59 GB DB)

**Server Preprocessing Time:**
- One-time cost, database-dependent but client-independent
- Can be reused across all clients and queries
- For HintlessPIR: includes NTTlessPIR preprocessing + rotation generation (102 ms one-time)
- For SimplePIR/DoublePIR: generating hint matrices
- For Spiral: no separate preprocessing (parameters generated by client)

**Client Recovery Time:**
- Time for client to decrypt response and derive PIR answer
- HintlessPIR: 4.78 ms (8 MB) to 52.32 ms (8.59 GB)
- Very low overhead compared to server time

**Communication:**
- **Query size:** Client upload (ciphertexts + keys)
- **Response size:** Server download (encrypted answer)
- **Hint/Parameter size:**
  - SimplePIR/DoublePIR: hint downloaded once, reused for multiple queries
  - Spiral: parameter uploaded once (key materials), reused for multiple queries
  - HintlessPIR: no hint (0 bytes offline communication)

### Comparison Context

**HintlessPIR vs SimplePIR:**
- Communication: HintlessPIR query+response is ~1% of SimplePIR hint size (except smallest DB)
- Computation: SimplePIR is faster (10-40 GB/s vs 1.7-20 GB/s)
- Tradeoff: HintlessPIR saves communication at cost of computation
- Break-even: HintlessPIR better for < 75 queries before database update (1 GB database)

**HintlessPIR vs Spiral:**
- Communication: HintlessPIR lower for first 3-5 queries, then Spiral amortizes parameter cost
- Computation: HintlessPIR much faster (6.37 GB/s vs 0.67 GB/s for 8 GB database)
- Overall: HintlessPIR dominates Spiral for small number of queries

**HintlessPIR vs Tiptoe PIR:**
- Communication: HintlessPIR query is ~1.5% of Tiptoe RLWE query size
- Computation: HintlessPIR faster despite Tiptoe using smaller RLWE parameters
- Reason: NTT precomputation and optimized implementation in HintlessPIR

**DoublePIR note:**
- 8.59 GB database: 874 GB hint size, ran out of memory
- DoublePIR impractical for large databases with large entries

### Parallelization Results

**Table 3 shows 4-core speedup:**
- **HintlessPIR:** ~2-3.2× speedup (2× for 8 MB, 3.2× for 8 GB)
- **SimplePIR:** ~2.5-4× speedup (2.5× for 8 MB, 4× for 8 GB)

**Parallelization advantages of HintlessPIR:**
- Point-wise vector additions and multiplications (simple memory access patterns)
- No memory I/O bottlenecks from NTT conversions
- Good candidate for GPU acceleration (SIMD-friendly)

SimplePIR achieves better parallelization scaling but HintlessPIR still gets significant speedup.

### Communication Breakdown

**HintlessPIR query contains:**
- Two RLWE ciphertexts
- One rotation key
- LWEPIR query vector
- Total: 334 KB to 1502 KB depending on database size

**HintlessPIR response contains:**
- RLWE ciphertexts encrypting DB · A · s
- LWEPIR response vector
- Total: 288 KB to 3080 KB depending on database size

**Total per-query communication:** 622 KB (8 MB DB) to 4582 KB (8.59 GB DB)

**Comparison to hints:**
- SimplePIR hint: 16 MB to 185 MB (8-185× larger than HintlessPIR total communication)
- DoublePIR hint: 31 MB to 874 GB (extreme for large entry sizes)
- Spiral parameter: 8-10 MB (1.3-6.5× larger than HintlessPIR total communication)

## Record-Size-Specific Notes

**Entry size effects on performance:**
- **1-byte, 8-byte entries:** HintlessPIR throughput scales with database size (larger DB = higher throughput)
- **256-byte entries:** Good throughput (698 MB/s to 1660 MB/s multi-threaded)
- **32 KB entries:** Still efficient (6376 MB/s single-threaded, 20530 MB/s multi-threaded)

**Entry size effects on communication:**
- Query size relatively stable (334-453 KB) except for 32 KB entries (1502 KB)
- Response size increases with database complexity (288 KB to 3080 KB)

**Comparison to WhisPIR findings:**
- WhisPIR claims HintlessPIR has better computation for 32 KB entries
- HintlessPIR paper shows 8.59 GB with 32 KB entries: 1347 ms online time, 6376 MB/s throughput
- This is slower per-byte than smaller entries but still practical

## Cross-Reference Notes

**Relation to SimplePIR:**
- HintlessPIR eliminates the client hint from SimplePIR
- Uses same LWEPIR component as SimplePIR
- Preprocessing time for SimplePIR (Table 2) is generating hint matrix
- SimplePIR preprocessing reused for Tiptoe PIR (identical values in Table 2)

**Relation to Spiral:**
- Spiral optimizes communication at cost of computation
- HintlessPIR combines strengths: reasonable communication + fast computation
- Spiral parameter generation time: 139-326 ms (client-side computation)
- HintlessPIR outsources all preprocessing to server

**Relation to Tiptoe PIR:**
- Tiptoe is "hintless variant of SimplePIR" (Introduction, p.1)
- HintlessPIR outperforms Tiptoe in both communication and computation
- HintlessPIR query is ~1.5% of Tiptoe RLWE query (Section 7.1, p.27)

## Key Insights from Paper

### The "Hintless" Innovation
Core contribution: **eliminate client-side hints** while maintaining efficiency.

**Problems with hints (Introduction, p.2-3):**
1. **Storage:** Client must store database-dependent information
2. **Updates:** Hints must be recomputed when database changes (frequent updates = high overhead)
3. **Streaming setting:** B/b hints needed for B-bit entries with b-bit homomorphic operations
4. **First-time clients:** No opportunity for hint download before first query

**HintlessPIR solution:** Outsource hint computation to server using "homomorphic encryption with composable preprocessing"

### Composable Preprocessing
Novel concept (Section 3):
- Server can preprocess database-independent information
- Preprocessing is composable: reusable across clients and queries
- NTT precomputation optimization eliminates expensive operations
- Rotations of secret key can be homomorphically generated once

**Result:** Almost all expensive homomorphic computation preprocessed and reused.

### LinPIR Primitive
**Novel abstraction:** Matrix-vector multiplication protocol (may be of independent interest)

Formalized in Section 4, used as building block for HintlessPIR.

### Bandwidth and Latency Analysis

**Figure 5 analysis (Section 7.2, p.29):**
Using median US mobile speeds (85.32 Mbps download, 8.34 Mbps upload):

**First query comparison:**
- HintlessPIR has lower cost than SimplePIR, Spiral, and Tiptoe for all databases tested
- Trivial download (entire DB) is competitive for smallest database (8 MB) but not larger

**Multiple queries:**
- HintlessPIR better than Spiral for first 3-5 queries
- HintlessPIR better than SimplePIR for up to 10 queries (latency) or 75 queries (communication)
- After break-even point, amortization favors stateful schemes

**Use case fit:** HintlessPIR optimal for:
- Frequent database updates (hints become stale quickly)
- New/ephemeral clients (no opportunity for hint download)
- Low query count per client (< 10-75 queries)
- Anonymous queries (no client-dependent server state)

### TensorPIR (Construction 2)

**Why not benchmarked:** Section 7.3 (p.30) explains:
- Asymptotically better communication (O(∛N) vs O(√N))
- Concrete parameters don't show advantage for databases tested
- "Finding concrete parameters where this asymptotic behavior becomes apparent is much more challenging"

**When TensorPIR becomes competitive:** Very large databases (not explored in paper)

### Implementation Insights

**NTT Precomputation (Section 7.2):**
- Server online algorithm: point-wise additions and multiplications only
- Much less memory-intensive than traditional RLWE schemes
- Simple, predictable memory access patterns
- Enables effective multi-core parallelization

**GPU Acceleration Potential:**
- SIMD-friendly operations
- Authors suggest HintlessPIR is "easier to accelerate using GPUs with powerful SIMD capacity"

**4-core speedup:** Near-linear for SimplePIR (~4×), sub-linear for HintlessPIR (~3.2×) due to coordination overhead.

## Extraction Methodology

### Data Quality
- All values extracted directly from Tables 1, 2, and 3 (no approximations)
- Tables provide comprehensive benchmark coverage
- Five database configurations spanning 3 orders of magnitude (8 MB to 8.59 GB)
- Four entry sizes tested (1-byte to 32 KB)

### Schema Consistency
- Matched column names to Plan 01 extractions (YPIR, Respire)
- Added `prep_time` column for preprocessing costs
- Added `client_recovery_time` column for client-side overhead
- Used `offline_hint_size` column for SimplePIR/DoublePIR hints, Spiral parameters

### Baseline Consistency
- SimplePIR benchmarked in HintlessPIR paper on Intel Xeon @ 3.0 GHz
- SimplePIR benchmarked in YPIR paper on Intel Xeon @ 2.5 GHz
- SimplePIR benchmarked in WhisPIR paper on Intel Xeon @ 2.5 GHz
- When comparing across papers, must account for CPU frequency differences

## Limitations and Caveats

### Hardware Specification Gaps
- Exact CPU model not specified (only "Intel Xeon @ 3.0 GHz")
- RAM size not reported
- Compiler and optimization flags not reported
- Makes exact reproduction difficult

### TensorPIR Coverage
- Construction 2 (TensorPIR) has no concrete benchmarks
- Only asymptotic analysis and informal discussion (Section 7.3)
- Cannot compare TensorPIR to other schemes quantitatively

### Missing Comparisons
- No comparison to YPIR (YPIR published after HintlessPIR)
- No comparison to Respire (Respire published after HintlessPIR)
- No comparison to WhisPIR (WhisPIR published after HintlessPIR)

### Single Hardware Configuration
- All benchmarks on same Intel Xeon @ 3.0 GHz
- No ARM benchmarks (important for mobile devices)
- No GPU benchmarks (despite mentioning GPU potential)

## Recommendations for Downstream Analysis

### Cross-Paper Comparison
When comparing HintlessPIR to other papers:
1. **Account for CPU frequency:** HintlessPIR @ 3.0 GHz vs others @ 2.5 GHz (1.2× expected speedup)
2. **Align database sizes:** Use 1 GB and 8 GB as common reference points
3. **Match entry sizes:** 1-byte, 8-byte, 256-byte available in multiple papers

### Use Case Mapping
- **HintlessPIR optimal:** Frequent updates, ephemeral clients, < 10 queries per client
- **SimplePIR optimal:** Static database, many queries (> 75), computation-critical applications
- **Spiral optimal:** Static database, very many queries (> 120), communication-critical applications

### Multi-Threaded vs Single-Threaded
- Use Table 3 (multi-threaded) for server deployment scenarios (more realistic)
- Use Table 2 (single-threaded) for fair cross-scheme comparison (most papers report single-threaded)

## Notable Quotes

**On hints (p.2):**
> "The cost of preprocessing can be substantial, both in terms of computation (typically on the server side), and communication (in some parameter regimes yielding worse bandwidth than trivially transmitting the entire database to the client.)"

**On HintlessPIR advantage (p.1):**
> "For a database of size 8GB, HintlessPIR achieves throughput about 6.37GB/s without requiring transmission of any client or server state."

**On comparison to SimplePIR (p.27):**
> "Comparing with SimplePIR, a pair of NTTlessPIR query and response is only about 1% of SimplePIR hint for all databases we measured except the first (very small) database."

**On parallelization (p.29):**
> "With our NTT precomputation optimization, the server's online algorithm consists of point-wise additions and multiplications of vectors, which are much less memory-intensive than the previously-described protocols, and have simple (and predictable) memory access patterns."
