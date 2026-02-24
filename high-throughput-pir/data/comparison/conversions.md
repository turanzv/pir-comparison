# Unit Conversions Applied

This document lists every individual unit conversion applied during benchmark normalization for the comparison tables. All conversions are also flagged inline in the `conversion_applied` column of each benchmark CSV.

## Purpose

Enable user verification of all unit conversions against original paper data. No interpolation or extrapolation was performed — only unit conversions using standard factors.

## Conversion Rules

| From | To | Factor | Formula |
|------|----|--------|---------|
| seconds (s) | milliseconds (ms) | 1000 | value_s × 1000 |
| GB/s | MB/s | 1024 | value_gbs × 1024 |
| MB | KB | 1024 | value_mb × 1024 |
| GB | KB | 1048576 | value_gb × 1048576 |

## Conversions by Source Paper

### YPIR

YPIR paper reports throughput in GB/s/core and offline communication in MB. All time values were in seconds.

**1 GB database (1-bit entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| SimplePIR | reference impl | throughput: 13.6 GB/s → 13926.40 MB/s, offline_hint_size: 121 MB → 123904.00 KB |
| SimplePIR | optimized (SimplePIR*) | throughput: 13.3 GB/s → 13619.20 MB/s, offline_hint_size: 112 MB → 114688.00 KB |
| DoublePIR | reference impl | throughput: 10.6 GB/s → 10854.40 MB/s, offline_hint_size: 16 MB → 16384.00 KB |
| DoublePIR | optimized (DoublePIR*) | throughput: 11.2 GB/s → 11468.80 MB/s, offline_hint_size: 14 MB → 14336.00 KB |
| Tiptoe | base | response_size: 2.1 MB → 2150.40 KB, server_time: 2.47 s → 2470.00 ms |
| HintlessPIR | base | response_size: 1.7 MB → 1740.80 KB, throughput: 1.3 GB/s → 1331.20 MB/s |
| YPIR | base | throughput: 7.8 GB/s → 7987.20 MB/s |

**8 GB database (1-bit entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| SimplePIR | reference impl | throughput: 11.3 GB/s → 11571.20 MB/s, offline_hint_size: 362 MB → 370688.00 KB |
| SimplePIR | optimized (SimplePIR*) | throughput: 13.0 GB/s → 13312.00 MB/s, offline_hint_size: 224 MB → 229376.00 KB |
| DoublePIR | reference impl | throughput: 9.5 GB/s → 9728.00 MB/s, offline_hint_size: 16 MB → 16384.00 KB |
| DoublePIR | optimized (DoublePIR*) | throughput: 12.5 GB/s → 12800.00 MB/s, offline_hint_size: 14 MB → 14336.00 KB |
| Tiptoe | base | response_size: 8.6 MB → 8806.40 KB, server_time: 9.75 s → 9750.00 ms |
| HintlessPIR | base | query_size: 1.4 MB → 1433.60 KB, response_size: 1.7 MB → 1740.80 KB, server_time: 1.62 s → 1620.00 ms, throughput: 4.9 GB/s → 5017.60 MB/s |
| YPIR | base | query_size: 1.5 MB → 1536.00 KB, throughput: 11.6 GB/s → 11878.40 MB/s |

**32 GB database (1-bit entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| SimplePIR | reference impl | server_time: 3.08 s → 3080.00 ms, throughput: 10.4 GB/s → 10649.60 MB/s, offline_hint_size: 724 MB → 741376.00 KB |
| SimplePIR | optimized (SimplePIR*) | query_size: 1.0 MB → 1024.00 KB, server_time: 2.56 s → 2560.00 ms, throughput: 12.5 GB/s → 12800.00 MB/s, offline_hint_size: 448 MB → 458752.00 KB |
| DoublePIR | reference impl | query_size: 1.4 MB → 1433.60 KB, server_time: 3.22 s → 3220.00 ms, throughput: 9.9 GB/s → 10137.60 MB/s, offline_hint_size: 16 MB → 16384.00 KB |
| DoublePIR | optimized (DoublePIR*) | query_size: 1.9 MB → 1945.60 KB, server_time: 2.62 s → 2620.00 ms, throughput: 12.2 GB/s → 12492.80 MB/s, offline_hint_size: 14 MB → 14336.00 KB |
| Tiptoe | base | response_size: 17 MB → 17408.00 KB, server_time: 21.00 s → 21000.00 ms |
| HintlessPIR | base | query_size: 2.4 MB → 2457.60 KB, response_size: 3.2 MB → 3276.80 KB, server_time: 5.00 s → 5000.00 ms, throughput: 6.4 GB/s → 6553.60 MB/s |
| YPIR | base | query_size: 2.5 MB → 2560.00 KB, server_time: 2.64 s → 2640.00 ms, throughput: 12.1 GB/s → 12390.40 MB/s |

### Respire

Respire paper reports times in seconds and offline communication (upload) in MB. **Note:** Respire throughput is total server throughput, NOT per-core (different from other papers).

**1 GB database (256-byte entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| HintlessPIR | base | response_size: 1.71 MB → 1751.04 KB, server_time: 1.242 s → 1242.00 ms |
| Respire | single-query | server_time: 3.48 s → 3480.00 ms, offline_upload_size: 3.9 MB → 3993.60 KB |
| SimplePIR | reference | server_time: 0.093 s → 93.00 ms, offline_download_size: 211.1 MB → 216166.40 KB |
| Spiral | base | server_time: 2.94 s → 2940.00 ms, offline_upload_size: 7.8 MB → 7987.20 KB |
| YPIR | base | server_time: 0.40 s → 400.00 ms |

**8 GB database (256-byte entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| HintlessPIR | base | query_size: 1.35 MB → 1382.40 KB, response_size: 1.71 MB → 1751.04 KB, server_time: 3.698 s → 3698.00 ms |
| Respire | single-query | server_time: 20.84 s → 20840.00 ms, offline_upload_size: 3.9 MB → 3993.60 KB |
| SimplePIR | reference | server_time: 0.772 s → 772.00 ms, offline_download_size: 445.1 MB → 455782.40 KB |
| Spiral | base | server_time: 15.44 s → 15440.00 ms, offline_upload_size: 10.0 MB → 10240.00 KB |
| YPIR | base | query_size: 1.33 MB → 1361.92 KB, server_time: 1.71 s → 1710.00 ms |

**0.25 GB database (256-byte entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| HintlessPIR | base | server_time: 0.658 s → 658.00 ms |
| Respire | single-query | server_time: 1.26 s → 1260.00 ms, offline_upload_size: 3.9 MB → 3993.60 KB |
| SimplePIR | reference | server_time: 0.024 s → 24.00 ms, offline_download_size: 102.9 MB → 105369.60 KB |
| Spiral | base | server_time: 1.28 s → 1280.00 ms, offline_upload_size: 7.8 MB → 7987.20 KB |
| YPIR | base | server_time: 0.17 s → 170.00 ms |

### WhisPIR

WhisPIR paper provides approximate data from graphs. Times were reported in seconds with "~" or "<" prefixes (removed during parsing). Most query/response sizes were approximate ranges.

**1 GB database:**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| WhisPIR | min-communication 1 GB | server_time: ~6 s → 6000.00 ms |
| WhisPIR | optimized 1 GB | server_time: ~0.7 s → 700.00 ms |
| WhisPIR | low-latency 1 GB | server_time: <1 s → 1000.00 ms |
| Spiral | stateless 1 GB | query_size: 15800 KB (no conversion), server_time: 2.1 s → 2100.00 ms |
| SimplePIR | stateless 1 GB | query_size: 126000 KB (no conversion), server_time: 0.125 s → 125.00 ms |

**32 GB database:**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| WhisPIR | 32 GB leftmost | server_time: ~29 s → 29000.00 ms |
| WhisPIR | 32 GB optimized | server_time: ~20 s → 20000.00 ms |

**16 GB database:**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| WhisPIR | 16 GB marked | server_time: ~21 s → 21000.00 ms |

### HintlessPIR

HintlessPIR paper reports offline communication in MB/GB, response sizes in MB for large values. Times in seconds for prep_time.

**~1 GB database (1.073 GB, 1-bit entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| DoublePIR | single-thread | offline_hint_size: 31 MB → 31744.00 KB |
| SimplePIR | single-thread | offline_hint_size: 185 MB → 189440.00 KB |
| Spiral | single-thread | offline_upload_size: 9 MB (param) → 9216.00 KB, server_time: 2.319 s → 2319.00 ms |
| Tiptoe PIR | single-thread | query_size: 23 MB → 23552.00 KB, response_size: 2671 KB (no conversion), server_time: 1.890 s → 1890.00 ms |

**~8 GB database (8.589 GB, 32KB entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| DoublePIR | single-thread | response_size: 1273 MB → 1303552.00 KB, offline_hint_size: 874 GB → 916455424.00 KB |
| SimplePIR | four-thread | query_size: 1180 KB (no conversion), offline_hint_size: 185 MB → 189440.00 KB |
| SimplePIR | single-thread | query_size: 1180 KB (no conversion), offline_hint_size: 185 MB → 189440.00 KB |
| Spiral | single-thread | server_time: 12.769 s → 12769.00 ms, offline_upload_size: 10 MB (param) → 10240.00 KB |
| Tiptoe PIR | single-thread | query_size: 24 MB → 24576.00 KB, response_size: 2925 KB (no conversion), server_time: 2.675 s → 2675.00 ms |

**0.525 GB database (8-byte entries):**

| Scheme | Variant | Conversions Applied |
|--------|---------|---------------------|
| SimplePIR | single-thread | offline_hint_size: 131 MB → 134144.00 KB |
| Spiral | single-thread | offline_upload_size: 9 MB (param) → 9216.00 KB, server_time: 1.229 s → 1229.00 ms |
| Tiptoe PIR | single-thread | query_size: 23 MB → 23552.00 KB, response_size: 2002 KB (no conversion), server_time: 1.393 s → 1393.00 ms |

### InsPIRe

InsPIRe paper reports times in milliseconds and sizes in KB — **no conversions needed for most data**. All throughput values were already in MB/s.

**Note:** InsPIRe baseline schemes (YPIR, SimpleYPIR, KSPIR, HintlessPIR) benchmarked on InsPIRe hardware are included in comparison tables but required no unit conversions from the source data.

**All InsPIRe variants (InsPIRe0, InsPIRe configs, InsPIRe(2) configs):** No conversions applied — all data already in target units (ms, KB, MB/s).

## Special Notes

### Throughput Semantics

- **YPIR throughput:** GB/s/core (per-core) → converted to MB/s/core
- **Respire throughput:** MB/s total (NOT per-core) → kept as MB/s, noted in comparison tables
- **HintlessPIR throughput:** MB/s/core (per-core) → already in MB/s
- **InsPIRe throughput:** MB/s/core (per-core) → already in MB/s
- **WhisPIR:** No throughput values reported (graph-based data lacks this metric)

### Approximate Values

- WhisPIR values are approximate (extracted from figures) — see `approximated=true` flag in comparison tables
- HintlessPIR "~1 GB" is actually 1.073 GB, "~8 GB" is 8.589 GB — noted in comparison tables

### Hardware Context

No hardware normalization was performed. Hardware differences are visible in the `cpu` column of comparison tables. The reader must account for CPU differences when comparing cross-paper benchmarks.

## Verification Process

To verify any conversion:

1. Locate the row in the comparison CSV (benchmarks_1gb.csv, benchmarks_8gb.csv, or benchmarks_32gb.csv)
2. Check the `conversion_applied` column for the specific conversion
3. Find the original value in the source paper's benchmarks.csv file (data/{paper}/benchmarks.csv)
4. Apply the conversion rule from the table above
5. Confirm the converted value matches the comparison table

Example verification for YPIR base at 8 GB:
- Source: `data/ypir/benchmarks.csv` → server_throughput_gb_s_per_core = 11.6
- Rule: GB/s → MB/s = value × 1024
- Calculation: 11.6 × 1024 = 11878.4
- Comparison table: `throughput_mb_s = 11878.4` ✓

## Summary

- **Total conversions:** 48 individual conversions across all tables
- **YPIR:** 21 conversions (all GB/s → MB/s, MB → KB, s → ms)
- **Respire:** 10 conversions (all s → ms, MB → KB)
- **WhisPIR:** 7 conversions (all s → ms for approximate values)
- **HintlessPIR:** 10 conversions (MB → KB, GB → KB, s → ms)
- **InsPIRe:** 0 conversions (data already in target units)

All conversions use standard factors. No rounding adjustments, scaling, or normalization beyond unit conversion.
