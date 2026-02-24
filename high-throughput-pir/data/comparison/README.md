# Comparison Data Coverage

This directory contains cross-scheme benchmark comparison tables organized by database size, enabling direct numeric comparison of PIR scheme performance at matching database sizes.

## Files

- **benchmarks_1gb.csv** — Benchmark comparison at 1 GB database size (60 rows)
- **benchmarks_8gb.csv** — Benchmark comparison at 8 GB database size (53 rows) — **strongest comparison point**
- **benchmarks_32gb.csv** — Benchmark comparison at 32 GB database size (47 rows)
- **conversions.md** — Complete log of all unit conversions applied, for user verification
- **build_tables.py** — Python script used to build comparison tables from source data

## Benchmark Tables by DB Size

### benchmarks_1gb.csv

Coverage: **All 5 papers** (InsPIRe own schemes + baselines; YPIR baselines only)

| Scheme | Included | Actual db_size_gb | Entry Sizes | Notes |
|--------|----------|-------------------|-------------|-------|
| Respire | ✓ Yes | 1.000 | 256B | Exact match; includes baselines (Spiral, SimplePIR, HintlessPIR, YPIR) |
| WhisPIR | ✓ Yes | 1.000 | various | Exact match; approximate data from graphs; includes baselines (Spiral, SimplePIR) |
| HintlessPIR | ✓ Yes | 1.073 | 1-bit | ~1 GB approximate match; includes baselines (SimplePIR, DoublePIR, Tiptoe, Spiral) |
| InsPIRe | ✓ Yes | 1.000 | 1-bit, 64B, 32KB | InsPIRe own schemes (InsPIRe0, InsPIRe configs, InsPIRe(2) configs) AND baselines (YPIR, SimpleYPIR, KSPIR, HintlessPIR) |
| YPIR | ✓ Yes (baselines only) | — | — | YPIR paper benchmarks at 8 GB and 32 GB only; YPIR appears as a baseline measured by other papers (InsPIRe, Respire) |

**Row count:** 60 rows
**Papers contributing data:** Respire, WhisPIR, HintlessPIR, InsPIRe (own schemes + baselines), YPIR (baselines from other papers)

### benchmarks_8gb.csv

Coverage: **All 5 papers** — **This is the strongest cross-paper comparison point.**

| Scheme | Included | Actual db_size_gb | Entry Sizes | Notes |
|--------|----------|-------------------|-------------|-------|
| YPIR | ✓ Yes | 8.000 | 1-bit | Exact match; includes baselines (SimplePIR, DoublePIR, Tiptoe, HintlessPIR) and YPIR |
| Respire | ✓ Yes | 8.000 | 256B | Exact match; includes baselines (Spiral, SimplePIR, HintlessPIR, YPIR) and Respire |
| WhisPIR | ✓ Yes | 8.000 | various | Exact match; includes baseline (HintlessPIR comparison) |
| HintlessPIR | ✓ Yes | 8.589 | 1-bit, 8B, 32KB | ~8 GB approximate match; includes baselines (SimplePIR, DoublePIR, Tiptoe, Spiral) |
| InsPIRe | ✓ Yes | 8.000 | 1-bit, 64B, 32KB | Exact match; includes baselines (YPIR, SimpleYPIR, KSPIR, HintlessPIR) and InsPIRe variants (InsPIRe0, InsPIRe configs, InsPIRe(2) configs) |

**Row count:** 53 rows
**Papers contributing data:** All 5 papers with substantial coverage
**Why strongest:** Only DB size with data from all 5 papers, enabling the most complete cross-scheme comparison.

### benchmarks_32gb.csv

Coverage: **3 of 5 papers** (Respire and HintlessPIR excluded)

| Scheme | Included | Actual db_size_gb | Entry Sizes | Notes |
|--------|----------|-------------------|-------------|-------|
| YPIR | ✓ Yes | 32.000 | 1-bit (own paper); 1-bit, 64B, 32KB (as baseline in InsPIRe) | Exact match; YPIR paper benchmarks 1-bit only, but InsPIRe paper benchmarks YPIR/SimpleYPIR at additional entry sizes |
| WhisPIR | ✓ Yes | 32.000 | various | Exact match; approximate data from graphs |
| InsPIRe | ✓ Yes | 32.000 | 1-bit, 64B, 32KB | Exact match; includes baselines (YPIR, SimpleYPIR, KSPIR, HintlessPIR) and InsPIRe variants (all configs) |
| Respire | ✗ No | — | — | Respire paper benchmarks at 0.25 GB, 1 GB, and 8 GB only |
| HintlessPIR | ✗ No | — | — | HintlessPIR paper benchmarks at 0.008 GB, 0.262 GB, 0.525 GB, 1.073 GB, and 8.589 GB only |

**Row count:** 47 rows
**Papers contributing data:** YPIR (7 schemes), WhisPIR (2 WhisPIR variants), InsPIRe (4 baselines + 34 InsPIRe variants)

## DB Sizes Available Per Paper

This section documents all db_size_gb values present in each paper's source benchmarks.csv file.

### YPIR Paper

**Available sizes:** 8 GB, 32 GB
**Entry sizes:** 1-bit only
**Schemes benchmarked:** SimplePIR (reference + optimized), DoublePIR (reference + optimized), Tiptoe, HintlessPIR, YPIR
**Note:** YPIR focuses on large database scenarios

### Respire Paper

**Available sizes:** 0.25 GB, 1 GB, 8 GB
**Entry sizes:** 256-byte only
**Schemes benchmarked:** Spiral, SimplePIR, HintlessPIR, YPIR, Respire (single-query)
**Excluded from comparison:** Batch query rows (Vectorized BatchPIR, Respire batch T=32/256) — batch-amortized metrics not comparable to single-query

### WhisPIR Paper

**Available sizes:** 0.5 GB, 1 GB, 8 GB, 16 GB, 32 GB
**Entry sizes:** various (not consistently reported)
**Schemes benchmarked:** WhisPIR (multiple configs), Spiral, SimplePIR, HintlessPIR (qualitative only)
**Note:** WhisPIR data is approximate (extracted from figures); HintlessPIR baselines from WhisPIR paper excluded (no numeric data)

### HintlessPIR Paper

**Available sizes:** 0.008 GB, 0.262 GB, 0.525 GB, 1.073 GB (~1 GB), 8.589 GB (~8 GB)
**Entry sizes:** 1-bit, 8B, 256B, 32KB
**Schemes benchmarked:** HintlessPIR (single-thread + four-thread), SimplePIR, DoublePIR, Tiptoe PIR, Spiral
**Note:** HintlessPIR uses non-round DB sizes; 1.073 GB and 8.589 GB treated as ~1 GB and ~8 GB matches

### InsPIRe Paper

**Available sizes:** 1 GB, 8 GB, 32 GB
**Entry sizes:** 1-bit, 64B, 32KB
**Schemes benchmarked:** InsPIRe0, InsPIRe (6 configs), InsPIRe(2) (3-5 configs), YPIR, SimpleYPIR, KSPIR, HintlessPIR (baselines)
**Note:** InsPIRe includes extensive parameter sweep showing communication-computation tradeoffs

## Additional DB Sizes Not Compared

These database sizes exist in only 1-2 papers, providing insufficient coverage for meaningful cross-scheme comparison:

| DB Size | Papers | Reason for Exclusion |
|---------|--------|----------------------|
| 0.008 GB | HintlessPIR only | Single paper; too small for cross-scheme relevance |
| 0.25 GB | Respire only | Single paper |
| 0.262 GB | HintlessPIR only | Single paper; non-standard size |
| 0.5 GB | WhisPIR only | Single paper |
| 0.525 GB | HintlessPIR only | Single paper; non-standard size |
| 16 GB | WhisPIR only | Single paper |

These sizes are preserved in the individual paper directories (`data/{paper}/benchmarks.csv`) but not included in cross-scheme comparison tables.

## Inclusion Criteria

A scheme appears in a comparison table if:

1. **DB size match:** The paper reports benchmarks at (or very close to) the target DB size
   - Exact matches preferred (1.000 GB, 8.000 GB, 32.000 GB)
   - HintlessPIR's 1.073 GB and 8.589 GB accepted as approximate matches
2. **Numeric data exists:** Row has at least one of: server_time, throughput, or query_size
3. **Single-query metrics:** Batch-amortized metrics excluded (not comparable to single-query)
4. **Primary scheme or baseline:** Includes both the paper's primary scheme AND baselines benchmarked in that paper

**Why include baselines?** When YPIR paper benchmarks SimplePIR on YPIR hardware, or Respire paper benchmarks HintlessPIR on Respire hardware, these measurements provide valuable hardware-normalized comparisons. Each paper's baselines show their own reference points.

## Column Schema

All three comparison CSVs share this 15-column unified schema:

| Column | Description | Units | Notes |
|--------|-------------|-------|-------|
| `scheme` | Scheme name | — | Primary scheme (YPIR, Respire, etc.) |
| `variant` | Variant/config | — | e.g., "base", "config-1", "optimized", "single-thread" |
| `db_entry_size` | Entry size | — | "1-bit", "8B", "256B", "32KB", etc. |
| `db_num_entries` | Number of entries | — | e.g., "2^33" |
| `query_size_kb` | Query size | KB | Normalized to KB from source units |
| `response_size_kb` | Response size | KB | Normalized to KB from source units |
| `server_time_ms` | Server computation time | ms | Normalized to ms from source units |
| `throughput_mb_s` | Server throughput | MB/s | Normalized to MB/s; semantics vary (per-core vs total — see notes) |
| `offline_comm_kb` | Offline communication | KB | Sum of hint/upload/download sizes |
| `cpu` | Hardware | — | CPU model as reported in source paper |
| `source_paper` | Source paper | — | YPIR, Respire, WhisPIR, HintlessPIR, or InsPIRe |
| `table_figure` | Provenance | — | Source table/figure from paper |
| `approximated` | Approximation flag | true/false | true if extracted from graph (WhisPIR) |
| `conversion_applied` | Conversions | — | Comma-separated list of conversions, or "none" |
| `notes` | Caveats | — | Implementation details, special notes |

## Hardware Context

**No hardware normalization was performed.** Hardware differences are visible in the `cpu` column. When comparing benchmarks across papers, the reader must account for:

- **YPIR:** Intel Xeon Platinum 8375C @ 2.9 GHz, 512 GB RAM
- **Respire:** Intel Xeon Platinum 8488C @ 2.4 GHz, 256 GB RAM
- **WhisPIR:** Intel i7 @ 2.5 GHz, 32 GB RAM (consumer-grade)
- **HintlessPIR:** Intel Sapphire Rapids @ 3.0 GHz, 128 GB RAM
- **InsPIRe:** Intel Xeon CPU @ 2.6 GHz (model not specified)

Hardware differences affect absolute performance but not the relative communication-computation tradeoffs that characterize each scheme.

## Usage Recommendations

### For direct numeric comparison:

1. **Start with 8 GB table** (all 5 papers) for broadest comparison
2. Filter by entry size (1-bit, 8B, 256B, 32KB) to compare like-to-like
3. Compare schemes on similar hardware when possible (check `cpu` column)
4. Check `approximated=true` for WhisPIR rows (less precise than table-based data)

### For tradeoff analysis:

1. Sort by `server_time_ms` to find fastest schemes
2. Sort by `query_size_kb + response_size_kb` to find lowest-communication schemes
3. Plot communication vs computation to visualize Pareto frontier
4. Compare InsPIRe configs to see communication-computation tuning spectrum

### For hardware-normalized comparison:

1. Use same-paper baselines (e.g., YPIR's SimplePIR vs YPIR's YPIR)
2. Cross-paper comparison requires caution due to hardware differences
3. Throughput semantics vary: YPIR/InsPIRe report per-core, Respire reports total

## Verification

All unit conversions are documented in `conversions.md` with step-by-step verification instructions. To verify:

1. Find the row in the comparison CSV
2. Check `conversion_applied` column
3. Locate original value in `data/{paper}/benchmarks.csv`
4. Apply conversion rule from `conversions.md`
5. Confirm converted value matches

Example: YPIR base at 8 GB reports `11.6 GB/s` → conversion rule `×1024` → `11878.4 MB/s` ✓

## Preprocessing Data Notes

### YPIR: prep_time empty but preprocessing exists

YPIR **does** require server-side preprocessing — it's in the paper's title ("Silent Preprocessing"). The paper reports preprocessing **throughput** (39-48 MB/s/core across DB sizes) but not an absolute preprocessing **time**. One could derive time as `db_size / throughput`, but per project convention we only report values directly stated in papers — no derived metrics. The `preprocessing.csv` table leaves `prep_time` empty for YPIR and records the throughput in the `notes` column instead.

This is a reporting gap in the paper, not an absence of preprocessing.

## Limitations

1. **Hardware not normalized** — absolute performance comparisons affected by CPU differences
2. **Approximate data** — WhisPIR values extracted from graphs (approximated=true)
3. **Different entry sizes** — papers benchmark different entry sizes at same DB size
4. **Throughput semantics** — per-core (YPIR, InsPIRe) vs total (Respire)
5. **Missing sizes** — not all papers benchmark at all sizes (see coverage tables above)

## Next Steps

After reviewing comparison tables, users can:

1. **Filter by use case:** Match entry size to application requirements
2. **Plot tradeoffs:** Visualize communication vs computation Pareto frontier
3. **Select candidates:** Identify 2-3 schemes matching use case constraints
4. **Deep dive:** Read source papers for selected candidates
5. **Prototype:** Implement top candidates for application-specific benchmarking

For a qualitative comparison of PIR scheme properties (stateless, client storage, cryptographic assumptions), see `data/comparison/features.csv` (Phase 2 Plan 1 output).
