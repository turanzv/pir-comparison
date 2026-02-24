# OnionPIR Data Extraction Notes

**Source Paper:** "OnionPIR: Response Efficient Single-Server PIR"
**Authors:** Muhammad Haris Mughees, Hao Chen, Ling Ren
**File:** kickstart/hotPIR/2021-1081.pdf
**Extracted:** 2026-02-22
**Note:** Plan incorrectly listed this as 2022-368.pdf, but that file contains Spiral (2022). This is OnionPIR published in 2021.

## What Was Extracted

### Tables Extracted
- **Table 1 (p.3):** Comparison of computational costs and noise growths of homomorphic operations
- **Table 2 (p.9):** Comparison of response, request and computation of PBSR schemes (StreamPBSR, BatchCodePBSR, OnionPIR PBSR)
- **Table 3 (p.11):** Performance comparison of OnionPIR and SealPIR for different database sizes (N = 2^16, 2^18, 2^20, 2^24)
- **Table 4 (p.11):** Comparison of stateful OnionPIR with Patel et al. scheme for various database sizes

### Figures Extracted
- **Figure 1 (p.3):** Basic single-server PIR protocol - used for understanding construction
- **Figure 2 (p.4):** Basic hierarchical PIR in two dimensions - illustrates OnionPIR approach
- **Figure 5 (p.8):** Benes copy network for stateful PIR

### Comparison Baselines Captured
The paper benchmarks OnionPIR against:
- **SealPIR** (Angel et al., 2018) - main comparison baseline
- **Patel et al. scheme** (stateful PIR with StreamPBSR) - for stateful variant comparison
- All baseline data extracted from Table 3 and Table 4

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds and big-O notation
- Security proofs (Theorems 2.17, 4.6)
- Correctness analysis (Theorem 4.5)
- Noise growth analysis formulas

### Derived/Normalized Data
- Response overhead percentages (e.g., "100× overhead") - raw data extracted instead
- Computation improvement ratios - can be derived from raw times
- Monetary cost comparisons (AWS pricing) - not raw performance

### Application-Specific Results
- Related work comparisons in Section 7
- Future directions in Section 8

### Implementation Details
- Algorithm pseudocode (Algorithms 1, 2, 3)
- Parameter selection methodology
- SEAL library implementation details
- CRT representation details

## Approximated Values

No values approximated from figures - all data extracted from tables.

## Data Extraction Caveats

### Database Size and Entry Count
- Benchmarks use 30-byte entries (30B) for all tests
- Database sizes: 2^16 (65,536), 2^18 (262,144), 2^20 (1,048,576), 2^24 (16,777,216) entries
- Approximate GB sizes calculated: 2^16 × 30B ≈ 2 MB, 2^18 × 30B ≈ 8 MB, 2^20 × 30B ≈ 30 MB, 2^24 × 30B ≈ 500 MB
- **Gap:** No benchmarks for very small entries (32B, 64B, 128B, 256B) or very large entries (>1 KB)

### Hardware Environment
- CPU: Amazon EC2 c5.2xlarge instance (Intel Xeon Platinum 8124M @ 3 GHz)
- RAM: 32 GB
- All measurements: single-threaded execution
- SIMD: AVX instruction set enabled
- Compiler: standard (not specified in detail)

### Performance Metrics
- "Response size" = size of server's response to client (OnionPIR achieves 128 KB for all measured sizes)
- "Request size" = size of client's query
- "Computation" = server-side computation time for processing query
- OnionPIR maintains constant 128 KB response size across all database sizes (key achievement)

### Communication Metrics
- Query size: 64 KB for stateless OnionPIR (up to 2^24 entries)
- Response size: 128 KB (constant) for stateless OnionPIR
- Offline hint size: 0 bytes for stateless variant
- Stateful variant: response increases to 256 KB (amortized), request size 75-131 KB

### Preprocessing and Updates
- **Critical finding:** OnionPIR (like SealPIR) does NOT support incremental database updates
- Stateful variant has an "offline phase" that must be re-run for database changes
- Offline phase time benchmarked separately in Table 4
- **Offline phase = update cost for stateful variant:**
  - 2^16 entries: 10.6s
  - 2^18 entries: 23.2s
  - 2^20 entries: 25.0s
  - 2^24 entries: 87.1s
- No discussion of mutation sensitivity or partial updates

### Variant Naming
- "stateless" = standard OnionPIR without offline phase (client-light, no preprocessing)
- "stateful-online" = online query phase of stateful OnionPIR (after offline phase complete)
- "stateful-offline" = offline preprocessing phase (Private Stateful Information Retrieval setup)
- "stateful-total" = amortized cost (offline + online phases)

## Update Metrics Analysis

**Does OnionPIR support database updates?**
- NO for stateless variant - fully client-light but no optimization for updates
- PARTIAL for stateful variant - has offline preprocessing that must be re-run for DB changes
- Section 8 (Conclusion, p.13) explicitly states: "One limitation of the stateful PIR framework is that it currently only applies to the static database. An interesting direction is to explore how to support updates to the database in stateful PIR."

**What would an update cost?**
- Stateless variant: no specific update cost (regenerate everything from scratch)
- Stateful variant: offline phase time = update cost
  - Scales sub-linearly with database size (10.6s for 2^16 to 87.1s for 2^24)
  - Must download new subset sums to client (hint download)
  - Offline phase uses Benes copy network (Section 5.2, p.8-9)

**Stateful variant client storage:**
- Client must store subset sums from offline phase
- Size depends on subset count k and subset size c
- Paper uses k = √N/2 for different database sizes
- Actual hint sizes: 2^16: 8 entries, 2^18: 16 entries, 2^20: 64 entries (Table 4 note)

**Why is this a limitation for hot-state PIR?**
- Ethereum state updates are frequent (every 12 seconds)
- Offline phase taking 25-87 seconds for moderate databases would be too slow
- No support for incremental/partial updates
- Client must re-download hints after every update

## Record-Size-Specific Notes

### 30-byte entries (only size tested)
- All benchmarks use 30B entries
- This is smaller than typical Ethereum account state (96B for balance + nonce + code hash + storage root)
- Also smaller than common key-value pairs (64B, 128B, 256B)

### Missing entry sizes
- **No data for 32B:** Closest to minimal Ethereum value (32-byte hash)
- **No data for 64B:** Common for simple key-value pairs
- **No data for 128B:** Mid-range entry size
- **No data for 256B:** Larger entry size used by Spiral benchmarks
- **No data for larger entries (1KB+):** OnionPIR may not be optimized for large records

### Implications
- Cannot directly compare with Spiral (which uses 256B, 30KB, 100KB)
- Need to extrapolate or note "not reported" for hot-state relevant sizes
- 30B may be too small for practical Ethereum use cases

## Cross-Reference Notes

- Table 3: Direct comparison with SealPIR on identical hardware
- Table 4: Stateful variant broken down into offline/online phases
- OnionPIR achieves ~2× response size reduction vs SealPIR
- Computation cost is similar to SealPIR (within 10% for most sizes)
- Section 5 discusses integration with Patel et al. stateful PIR framework
- Section 6 provides implementation details (SEAL library, NFLlib for NTT)

## Provenance Notes

All data points include:
- Source: "OnionPIR" (paper abbreviation)
- Table/Figure: specific location in paper
- Page: page number
- Approximated: False (all from tables)
- CPU and RAM: hardware specifications
- Notes: variant details and phase information

## Data Gaps for Hot-State PIR

1. **No small-DB benchmarks:** Smallest tested is ~2 MB (2^16 × 30B)
2. **No entry size variation:** Only 30B tested, missing 32B, 64B, 128B, 256B
3. **No update frequency analysis:** Offline phase time given, but no analysis of update rates
4. **No incremental update support:** Acknowledged limitation in paper
5. **No mutation sensitivity:** No analysis of partial vs. full updates

These gaps mean OnionPIR data is less directly applicable to hot-state PIR requirements (≤1 GB DBs, 32-256B entries, frequent updates).

## Re-Extraction Verification (Plan 06-06, 2026-02-22)

### Methodology
Used pdfplumber text extraction to verify all 16 rows against Table 3 (p.11) and Table 4 (p.11) of 2021-1081.pdf. Critical correction made to stateless server_time.

### Corrections Made

**1. [Critical] Stateless OnionPIR server_time was QueryUnpack only (not TotalComputation)**
- Original CSV had server_time = QueryUnpack values (3.6s, 4.1s, 4.6s, 5.5s) for stateless rows
- Table 3 reports three components: QueryUnpack(sec), Dot-Products(sec), TotalComputation(sec)
- The relevant benchmark for comparison is TotalComputation (end-to-end server processing time)
- pdfplumber extraction confirmed: TotalComputation for N=2^16, 2^18, 2^20, 2^24 is 24.9s, 101.1s, 400.9s, 6416.2s
- Fixed: stateless server_time now uses TotalComputation values
- Notes column preserves breakdown: "TotalComputation (QueryUnpack Xs + DotProducts Ys)"

### Cross-Check Results

- **Table 3 (p.11), stateless rows:** After correction, all 4 rows match TotalComputation from paper
  - N=2^16: 24.9s (was 3.6s), query=64KB, response=128KB — all match after fix
  - N=2^18: 101.1s (was 4.1s) — all match after fix
  - N=2^20: 400.9s (was 4.6s) — all match after fix
  - N=2^24: 6416.2s (was 5.5s) — all match after fix

- **Table 4 (p.11), stateful rows:** All 12 rows verified accurate (no corrections needed)
  - stateful-online: 3.1s/6.3s/25.1s/200.5s — all confirmed
  - stateful-offline: 10.6s/23.2s/25.0s/87.1s — all confirmed
  - stateful-total: 13.7s/29.5s/50.1s/287.6s — all confirmed
  - Query sizes, response sizes, and DB configurations all verified

- All provenance references (table_figure, page) verified as accurate (both tables on page 11)
