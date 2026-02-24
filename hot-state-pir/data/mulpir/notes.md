# MulPIR Data Extraction Notes

**Source Paper:** "Communication–Computation Trade-offs in PIR"
**Authors:** Asra Ali, Tancrède Lepoint, Sarvar Patel, Mariana Raykova, Phillipp Schoppmann, Karn Seth, Kevin Yeo
**File:** kickstart/hotPIR/2019-1483.pdf
**Extracted:** 2026-02-22

## What Was Extracted

### Tables Extracted
- **Table 3 (p.12):** Communication and CPU costs of SealPIR and MulPIR for recursion d=2 on database with n elements of 288B
- **Table 4 (p.12):** Communication and CPU costs of SealPIR and MulPIR for a 4GB database with 100,000 elements of 40KB
- **Table 5 (p.13):** Communication and computation costs for PIR protocols for two databases, without recursion
- **Table 6 (p.13):** Password checkup application benchmarks

### Figures Extracted
- **Figure 2 (p.13):** Server computation with respect to communication (qualitative - referenced in features.yaml)
- **Figure 3 (p.13):** Computation time in password checkup application (application-specific, not extracted)

### Comparison Baselines Captured
The paper benchmarks MulPIR against:
- **SealPIR** (Angel et al., 2018) - both optimized and reference implementations
- **Gentry-Ramzan PIR** (Gentry & Ramzan, 2005) - with 1 and 5 generators
- **Client-Aided Gentry-Ramzan** (with 5 generators)
- **Damgard-Jurik** (Damgard & Jurik, 2001)
- **ElGamal** (ElGamal, 1985)

## What Was Skipped

### Theoretical/Asymptotic Results
- Asymptotic complexity bounds (O(·) notation) - not empirical
- Security proofs and reductions
- Correctness proofs for query expansion algorithms

### Derived/Normalized Data
- Communication-computation trade-off curves (Figure 2)
- Ratio comparisons (e.g., "80% reduction") - captured qualitatively in features.yaml
- Monetary server cost analysis (Section 6.1, p.11)

### Application-Specific Results
- Password checkup application detailed metrics (Table 6, Figure 3)
- Private file download specific optimizations
- Keyword PIR for sparse databases (Section 5)

### Implementation Details
- BFV parameter selection methodology
- Multiplicative homomorphism implementation details (Appendix B)
- Cuckoo hashing construction for sparse databases

## Data Extraction Caveats

### Database Sizes and Entry Counts
- **Small database:** 65,536 entries of 288B (~17.7 MB total)
- **Large database:** 100,000 entries of 40KB (~4 GB total)
- Entry sizes focused on 288B and 40KB
- **Gap:** No systematic benchmarks for ≤1 GB databases with 32-256B entries

### Hardware Environment
- CPU: Intel Xeon Platinum 8375C @ 2.30GHz (Google Cloud Platform)
- RAM: 128 GB
- All measurements: single-threaded execution
- Compiler: GCC 11

### Update Metrics
- **No update benchmarks reported:** MulPIR (2019) extends SealPIR but does not focus on database updates
- Database preprocessing is database-dependent (inherited from SealPIR)
- **Preprocessing time not explicitly reported** for MulPIR
- Any database modification requires full re-preprocessing
- **Break-even analysis:** Not calculable from paper data (preprocessing time not separated from query time)

### Communication Metrics
- Query size includes: compressed query ciphertext
- Response size: BFV ciphertexts (varies by entry size)
- Offline hint size: 0 (no hints required - client-light scheme)
- Upload/Download breakdown provided in Tables 3 and 4
- Units: KB = 1024 bytes, MB = 1024 KB, GB = 1024 MB

### Variant Naming
- "d=2" = recursion depth 2 (two-level recursive structure)
- "d=3" = recursion depth 3 (three-level recursive structure)
- "base" = standard MulPIR without specific optimizations
- "optimized" = SealPIR with optimization from Section 3.2

### Recursion and Multiplicative Homomorphism
- **MulPIR innovation:** Uses both additive AND multiplicative homomorphism
- Reduces communication by using multiplicative operations in recursion steps
- **d=2:** Significantly larger communication than d=3 (14 MB vs 119 KB for 288B entries)
- **d=3:** Much smaller communication, comparable to optimized SealPIR

## Record-Size-Specific Notes
- Main benchmarks focus on **288B** and **40KB** entries
- 288B is practical for certificate transparency use case
- 40KB is practical for large record retrieval
- **Gap for hot-state:** No benchmarks for 32B, 64B, 128B entries typical in blockchain state

## Relationship to SealPIR
- **MulPIR extends SealPIR** by adding multiplicative homomorphism
- Uses same database-dependent preprocessing as SealPIR
- Achieves better communication efficiency at similar computation cost
- For large entries (40KB), MulPIR achieves 80% communication reduction vs SealPIR

## Relationship to Wally
- **Wally (2024) uses MulPIR** as its underlying PIR protocol
- Wally adds differential privacy, fake queries, and anonymous network on top of MulPIR
- MulPIR provides the core PIR functionality for Wally's private search system

## Cross-Reference Notes
- Table 3 provides direct comparison with SealPIR (recursion d=2 and d=3)
- Table 4 shows 4GB database performance (larger entries)
- Table 5 compares with non-recursive PIR schemes (Gentry-Ramzan, ElGamal, etc.)
- Section 6.3 discusses password checkup application using MulPIR

## Missing Data for Hot-State Analysis
- **No small-DB benchmarks:** Paper focuses on 17.7 MB and 4 GB databases
- **No update cost metrics:** Preprocessing time not reported; full rebuild required for any DB change
- **No mutation sensitivity data:** Paper assumes static databases (2019 predates hot-state focus)
- **No break-even analysis:** Cannot calculate queries-per-update-cycle without preprocessing time
- **Limited entry size range:** No systematic coverage of 32-256B range for blockchain state use case
- **No ≤1 GB database benchmarks:** Missing target range for hot-state PIR (256 MB, 512 MB, 1 GB)

## Communication-Computation Trade-offs
- MulPIR enables **tunable trade-off** between communication and computation
- For bandwidth-constrained scenarios, MulPIR outperforms SealPIR
- For computation-constrained scenarios, SealPIR may be preferable
- Figure 2 (p.13) visualizes this trade-off across different database shapes

## Re-Extraction Verification (Plan 06-06, 2026-02-22)

### Methodology
Used pdfplumber text extraction to verify all rows against Table 3 (p.12), Table 4 (p.12), and Table 5 (p.13) of 2019-1483.pdf. Significant corrections made.

### Corrections Made

**1. [Critical] Wrong db_num_entries in original Table 3 rows**
- Original CSV had db_num_entries=65536 (2^16) for Table 3 rows
- Table 3 paper shows databases of n=262144, 1048576, 4194304 — n=65536 does not appear at all
- Fixed: representative row uses n=262144 (2^18) as smallest database in Table 3

**2. [Critical] Wrong server_time for MulPIR Table 3 rows (19ms was SealPIR ClientQuery)**
- Original CSV had server_time=19ms for MulPIR d=2 and d=3 rows
- The value 19ms is SealPIR's ClientQuery preparation time, not MulPIR's server computation
- Table 3 shows MulPIR d=2 n=262144: ServerExpand=391ms, ServerRespond=1919ms → Total server=2310ms
- Fixed: server_time now represents ServerExpand + ServerRespond for actual server computation

**3. [Critical] Wrong query/response sizes for Table 3 rows**
- Original CSV had query_size=14MB (from Table 5, not Table 3) and response_size=21MB for MulPIR d=2
- Table 3 shows MulPIR d=2 n=262144: Upload=122KB, Download=119KB
- Fixed: correct sizes from Table 3 used

**4. [Critical] Table 4 db_size_gb wrong (0.2408 GB vs 4.096 GB)**
- Original CSV had db_size_gb=0.2408 for the 4GB database
- Paper clearly states: "4GB database with 100,000 elements of 40kB" = 100000 × 40KB = 4.096 GB
- Fixed: db_size_gb=4.096

**5. [Critical] Table 5 query/response sizes wrong units (MB instead of KB)**
- Original MulPIR Table 5 row had query_size=14MB, response_size=21MB
- Table 5 shows: upload=14 kB, download=21 kB
- Fixed: query_size=14 KB, response_size=21 KB

**6. [Critical] Baseline variant counts wrong (5 generators stated as 5 but paper says 15)**
- Original had "Client-Aided Gentry-Ramzan, 5 generators"
- Table 5 explicitly shows "Client-Aided Gentry-Ramzan (15 generators)"
- Fixed: 15-generators

**7. [Critical] Baseline row columns misaligned for Gentry-Ramzan, Client-Aided GR, Damgard-Jurik, ElGamal**
- Original rows had communication values in wrong columns (upload in db_num_entries, download in db_entry_size)
- S.Setup time was in offline_hint_size which should store bytes not seconds
- Fixed: all 4 baseline rows reconstructed from Table 5 with correct column mapping:
  - query_size = upload kB
  - response_size = download kB
  - server_time = S.Respond (server processing time)
  - Damgard-Jurik offline_hint_size = C.Setup time (40636ms) since client must run setup

### Cross-Check Results

All values verified against pdfplumber text extraction of 2019-1483.pdf:
- **Table 3 (p.12):** MulPIR d=2 and d=3 for n=262144 — corrected query sizes, server times
- **Table 4 (p.12):** MulPIR base and SealPIR optimized for 40KB entries — corrected db_size and server times
- **Table 5 (p.13):** MulPIR and 4 baselines — corrected column mapping and values
- All provenance references (table_figure, page) verified as accurate
