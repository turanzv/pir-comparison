# YPIR Extraction Notes

**Paper:** YPIR: Using Rust to Eliminate Side Channels for PIR (2024-270-2.pdf)
**Authors:** Samir Jordan Menon, David J. Wu (same authors as Spiral)
**Key table:** Table 2 (pages 19-20) — verified via pdfplumber extract_text()

## Entry Size Limitation (Critical)

YPIR's primary benchmarks (Table 2) are for **single-bit record retrieval**. The paper explicitly states: "We focus on single-bit retrieval since this is the setting of interest in private SCT auditing and provides a common baseline for comparing different schemes." (Section 4.4, p.19)

This means YPIR's Table 2 benchmarks (7.8–12.1 GB/s throughput) do **NOT** apply to hot-state's 32–256 byte target entries. The `db_entry_size` column in benchmarks.csv correctly marks all primary rows as "1 bit". All normalized comparison rows will have `size_mismatch=True`.

**YPIR+SP variant** (for 32–64 KB records via YPIR with single-point function, Table 7) was not extracted here because 32–64 KB records are also outside the hot-state 32–256 byte target range.

## Silent Preprocessing Mechanism

YPIR's key innovation over SimplePIR/DoublePIR is **silent preprocessing**: the server computes the database-dependent hint locally without sending it to the client. In SimplePIR, the client downloads a 121–724 MB offline hint; in YPIR, this hint exists only on the server and is embedded into the query-processing pipeline.

The trade-off: YPIR's query size (846 KB at 1 GB) is larger than SimplePIR's (120 KB) because the query includes key-switching parameters (pk ≈ 462 KB) that are transmitted at query time. However, YPIR's response (12 KB) is much smaller than SimplePIR's (120 KB) due to LWE-to-RLWE packing.

**For client-light classification:** YPIR is **client-light** — the offline hint download column ("Off. Download") is absent for YPIR in Table 2 (all dashes).

## Preprocessing Throughput → Time Derivation

Table 2 reports preprocessing speed as "Prep. Throughput" in MB/s, not as absolute time. The preprocessing time is derived by:

```
preprocessing_time = database_size / preprocessing_throughput
1 GB / 39 MB/s ≈ 26 seconds    (MEDIUM tier: > 12 s Ethereum block time)
8 GB / 46 MB/s ≈ 174 seconds   (HIGH tier)
32 GB / 48 MB/s ≈ 667 seconds  (HIGH tier)
```

These are **approximated** values — flagged as `approximated=True` in benchmarks.csv. The throughput slightly increases with DB size due to memory bandwidth saturation effects.

For **hot-state sizes** (256 MB, 512 MB):
- 256 MB / 39 MB/s ≈ 6.6 seconds (LOW tier — below 12 s threshold)
- 512 MB / 39 MB/s ≈ 13 seconds (MEDIUM tier — marginally above threshold)

**Note:** The preprocessing throughput at sub-1 GB sizes is not directly reported and may differ from the 39 MB/s at 1 GB. The 256 MB estimate is extrapolated and should be treated with caution.

## YPIR vs SimplePIR: Update Cost Comparison

| DB Size | YPIR Prep Time | SimplePIR Prep Time | Client Hint | YPIR Advantage |
|---------|----------------|---------------------|-------------|----------------|
| 1 GB    | ~26 s          | ~270 s (121 MB / 0.45 MB/s) | 0 vs 121 MB | No hint download; faster rebuild |
| 8 GB    | ~174 s         | slower              | 0 vs 362 MB | No hint download |

The primary update advantage of YPIR over SimplePIR is **no client hint re-download** — after database update, clients do not need to download a new hint. The server rebuilds its preprocessing locally. This is significant for hot-state scenarios where frequent updates would require frequent hint re-downloads in SimplePIR.

## Hardware

Amazon EC2 r6i.16xlarge: Intel Xeon Platinum 8375C @ 2.9 GHz, 64 vCPUs, 512 GB RAM, Ubuntu 22.04, GCC 11, single-threaded benchmarking, AVX2/AVX-512 enabled, minimum 5 sample runs with ≤5% standard deviation.

## Provenance

All primary query benchmark data (server_time, throughput, upload, download) extracted directly from Table 2, pages 19-20 of 2024-270-2.pdf using pdfplumber extract_text(). Preprocessing time rows are derived (approximated=True).
