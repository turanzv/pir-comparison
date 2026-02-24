# Wally Light Treatment Notes

**Source Paper:** "Scalable Private Search with Wally"
**Authors:** Hilal Asi, Fabian Boemer, Nicholas Genise, Muhammad Haris Mughees, Tabitha Ogilvie, Rehan Rishi, Kunal Talwar, Karl Turbe, Akshay Wadia, Ruiyu Zhu, Marco Zuliani
**File:** kickstart/hotPIR/2406.06761v6.pdf
**Extracted:** 2026-02-22
**Extraction Depth:** Light treatment (notes only, no full YAML/CSV)

## Paper Summary

Wally is a **complete private search system** that provides standard PIR privacy guarantees while maintaining high efficiency. It is built on top of **MulPIR** as the underlying PIR protocol, with additional layers for differential privacy, fake queries, and anonymous networking.

### System Architecture
- **Database size:** 3.2 million entries (production scale)
- **Query performance:** 7-28x higher QPS than Tiptoe
- **Communication:** 6.69-31x smaller than Tiptoe
- **Privacy guarantee:** (ε, δ)-differential privacy
- **Underlying PIR:** MulPIR (2019)

## How Wally Uses MulPIR

Wally is **not a PIR scheme itself** but a complete private search system that uses MulPIR as its core PIR primitive. Key aspects:

1. **MulPIR as foundation:** Wally uses MulPIR for the actual PIR queries
2. **Differential privacy layer:** Adds (ε, δ)-DP via fake queries and query randomization
3. **Anonymous network:** Uses anonymous network hops to prevent server from linking queries
4. **Clustering:** Divides database into K clusters, uses semantic embeddings for approximate nearest neighbor search
5. **SHE optimization:** Uses BFV homomorphic encryption for efficient dot-product computation

### Differential Privacy Mechanism
- Each client makes **fake queries** in addition to real queries
- Number of fake queries sampled from negative binomial distribution
- Fake queries mask the client's true query pattern
- Queries sent via random schedule across time slots (epochs)

## Why Full YAML/CSV Were Skipped

**Reason:** Wally reports **end-to-end system performance**, not raw PIR benchmarks.

### What Wally Reports
- **Total system latency:** Includes embedding computation, clustering, PIR query, and network overhead
- **QPS (queries per second):** System-level throughput for 3.2M entry database
- **Communication cost:** Total including embeddings, cluster metadata, and PIR response

### What's Missing for Raw PIR Extraction
- **No isolated MulPIR benchmarks:** PIR performance is intertwined with embedding computation
- **No breakdown of PIR vs non-PIR costs:** Paper focuses on end-to-end system performance
- **Application-specific optimizations:** Clustering, fake queries, and DP are specific to Wally's design

If the paper had reported **raw MulPIR query time** separate from embedding/clustering overhead, we would have extracted it. Since it doesn't, the data would not be comparable to other PIR schemes.

## Key MulPIR-Relevant Findings

### Performance Context
- Wally achieves **7-28x higher QPS than Tiptoe** for 3.2M entry database
- Communication is **6.69-31x smaller than Tiptoe**
- These improvements come from **both MulPIR efficiency and system-level optimizations**

### MulPIR Configuration in Wally
- Uses **BFV SHE** (Brakerski-Fan-Vercauteren Somewhat Homomorphic Encryption)
- Supports **dot-product computation** via homomorphic operations
- Enables **vectorized ciphertext-plaintext multiplication** for efficiency
- Uses **rotation operations** for alignment (BSGS optimization)

### SHE Parameters (Table 1, p.3)
Operation | Time (ms) | Noise added (bits)
----------|-----------|-------------------
PtCtAdd   | 0.001     | 0.7
PtCtMult  | 0.012     | 20
CtCtMult  | 0.77      | 20
CtRotate  | 0.5       | 0.5

- Plaintext modulus Q: 53 bits
- Ciphertext modulus t: 4096
- **These are Wally-specific parameters**, not necessarily optimal for standalone MulPIR

## MulPIR Comparison Context

### What Wally Tells Us About MulPIR
1. **Real-world deployment:** MulPIR can support 3.2M entry databases in production
2. **Scalability:** Works well with clustering (database divided into K clusters)
3. **Communication efficiency:** MulPIR's low communication overhead is critical for Wally's performance
4. **Integration:** MulPIR integrates well with differential privacy mechanisms (fake queries)

### Limitations for Direct Comparison
- **Cannot extract MulPIR-only benchmarks:** System latency includes embedding computation (~tens of ms)
- **Different threat model:** Wally adds DP, fake queries, and anonymous network on top of PIR privacy
- **Application-specific:** Search use case with semantic embeddings, not general key-value retrieval

## Relevant to Phase 7 Hot-State Analysis

### Insights for MulPIR
- **MulPIR scales to 3.2M entries:** Confirms it can handle moderate-size databases
- **Communication-efficient:** Wally's low communication overhead demonstrates MulPIR's efficiency
- **Integration-friendly:** Can be combined with additional privacy layers (DP, anonymous network)

### Not Relevant for Phase 7
- **Fake queries:** Specific to Wally's DP mechanism, not inherent to MulPIR
- **Clustering:** Application-specific optimization for semantic search
- **Embedding computation:** Not part of PIR, but part of search system

## Data Gaps Documented

**For MulPIR understanding:**
- Wally provides **system-level validation** that MulPIR works at scale (3.2M entries)
- Does NOT provide **raw PIR performance data** comparable to other schemes
- Confirms MulPIR's **communication efficiency** is suitable for real-world deployment

**For hot-state PIR:**
- Wally's 3.2M entries is larger than typical hot-state use case (≤1 GB)
- No data on **update costs** or **mutation handling** (Wally assumes static database per epoch)
- No data on **small-entry sizes** (32-256B) typical for blockchain state

## Extraction Decision Summary

**Decision:** Light treatment (notes.md only) per CONTEXT.md guidance.

**Rationale:**
1. Wally reports **end-to-end system metrics**, not raw PIR benchmarks
2. MulPIR performance is **not separated** from embedding/clustering overhead
3. Creating features.yaml/benchmarks.csv would be **misleading** - metrics are not comparable to other PIR schemes
4. Paper is valuable for **context** (MulPIR real-world usage) but not for **quantitative comparison**

**What was captured:**
- MulPIR usage context (how Wally deploys it)
- SHE parameter choices
- System-level performance insights
- Differential privacy mechanism (fake queries, random scheduling)

**What was not captured:**
- No raw MulPIR benchmarks (not reported separately)
- No features.yaml (would duplicate MulPIR 2019 paper data)
- No benchmarks.csv (system metrics not comparable to raw PIR benchmarks)
