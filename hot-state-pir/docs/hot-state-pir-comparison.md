# Hot-State Single-Server PIR Scheme Comparison

## Executive Summary

This document compares eleven single-server PIR schemes evaluated through the lens of hot-state performance: the ability to serve queries against a frequently-updated database while keeping update overhead within practical bounds. The analysis is organized around two primary questions — (1) what does a database rebuild cost relative to Ethereum's 12-second block time, and (2) how do these schemes perform on the 300–500 MB hot-state size range relevant to Ethereum?

**Key findings:**

- **VIA is the first scheme with measured preprocessing below the 12-second block time threshold.** VIA (2025) completes server-side offline computation in 1.06 seconds for a 1 GB database — placing it in the *low* update-cost tier. This is the only scheme in this analysis for which the data supports a claim of sub-block-time preprocessing at hot-state scales, though VIA's benchmarks use single-bit records (not the 256-byte hot-state target) and its authors do not frame this as an update cost.

- **iSimplePIR introduces the first formal incremental preprocessing model.** iSimplePIR (2026) enables entry-level updates to SimplePIR's preprocessing: for a 1% update of a 1 GB database, offline computation is 0.77–1.70 seconds (entry-level variants). The incremental mechanism is formally applicable to SimplePIR-family schemes (YPIR, DoublePIR, APIR, VeriSimplePIR). iSimplePIR requires a 121 MB offline hint (inherited from SimplePIR) — it is not client-light.

- **Only three schemes have measured full-rebuild times: Respire, NPIR, and VIA.** Respire rebuilds a 256 MB database in 16.8 seconds; NPIR preprocesses a 1 GB database in 13.32 seconds. Both exceed Ethereum's 12-second block time, placing them in the *medium* update-cost tier. VIA's offline computation (1.06 s at 1 GB) places it in the *low* tier. All remaining schemes use a full-rebuild model but do not report rebuild timing.

- **The update-query frontier is data-sparse.** Of the eleven schemes, only Respire provides a direct rebuild time at a hot-state-relevant database size (256 MB). NPIR provides preprocessing time at 1 GB as a proxy. VIA's offline computation time at 1 GB is the closest proxy for a sub-threshold measurement. For SealPIR, Spiral, OnionPIR, MulPIR, YPIR, OnionPIRv2, and Pirouette, update costs remain unknown from published benchmarks.

- **All eleven schemes except iSimplePIR use full-rebuild preprocessing.** iSimplePIR alone supports incremental preprocessing updates. All other schemes — including the newer YPIR and VIA — require a full server-side rebuild when the database changes.

- **Query latency varies by over three orders of magnitude.** OnionPIR's stateless variant requires 400–6,416 seconds of server computation — 100–1,000× slower than other schemes. Spiral (1.69 s), Respire (1.26–3.48 s), and NPIR (5.84 s) offer the most competitive latency at hot-state database sizes. YPIR achieves 7.8 GB/s and VIA achieves 2.26 GB/s throughput at 1 GB, though both benchmark on single-bit records rather than the 256-byte hot-state target.

- **Ten of eleven schemes are client-light.** iSimplePIR is the exception: it inherits SimplePIR's 121 MB offline hint requirement and is classified as *offline-hint*. All other schemes store 0 bytes of per-query client hints.

For detailed per-scheme construction breakdowns, see the [companion profiles document](hot-state-pir-scheme-profiles.md).

---

## What is Hot-State PIR?

Private Information Retrieval allows a client to retrieve a database record without revealing to the server which record was accessed. The classical PIR setting assumes a static database: data is loaded once, and queries are served against an immutable structure. Single-server PIR schemes based on homomorphic encryption add a preprocessing phase — packing the database into a representation that supports efficient homomorphic evaluation — which must be repeated whenever the database changes.

**Hot-state PIR** refers to the setting where the database is updated frequently. In the Ethereum context, the "hot state" is the subset of account state accessed most recently — approximately 300–500 MB of data that changes with every block, on a 12-second cycle. A PIR scheme intended for hot-state access must answer two questions: how long does it take to rebuild the preprocessed database after an update, and how does that rebuild time compare to the update frequency?

This matters for practical deployment. If rebuilding the preprocessed database takes longer than the block time, the scheme cannot keep up with state changes without additional infrastructure (batching updates, partial rebuilds, or accepting stale preprocessing). Schemes that report explicit rebuild times enable this analysis directly. Schemes that use a full-rebuild model but do not report timing require estimation from preprocessing benchmarks. Schemes that describe no update mechanism at all occupy a separate category: they may be applicable if the database snapshot model (query against a fixed recent snapshot) is acceptable.

---

## Methodology

**Data extraction.** Benchmark data was extracted from eleven papers covering SealPIR (2017), MulPIR (2019), OnionPIR (2021), Spiral (2022), Respire (2024), YPIR (2024), OnionPIRv2 (2025), Pirouette (2025), NPIR (2025), VIA (2025), and iSimplePIR (2026). Each paper benchmarks its own scheme; where a scheme appears as a baseline in another paper, both sets of numbers are retained with provenance tracking. No independent benchmarking was performed.

**Normalization.** Benchmarks were aligned to three target database sizes: 256 MB, 512 MB, and 1 GB. Because papers benchmark different sizes, a nearest-benchmark approach was used: each scheme's actual benchmark closest to the target is assigned to that target row, with a `size_mismatch` flag when the actual size deviates significantly. Interpolation and extrapolation were not performed.

**Size mismatches.** Several schemes have severe size mismatches at hot-state-relevant sizes:
- MulPIR: actual benchmark database is 1.44 MB (5,000 × 288-byte records). All three normalized rows use this value — size_mismatch=True for all targets. MulPIR has no benchmarks at 256 MB or larger.
- OnionPIR at 256 MB target: actual benchmark is 30 MB (size_mismatch=True). The 512 MB and 1 GB targets use the 500 MB actual benchmark.
- SealPIR at 1 GB target: uses 281 MB actual benchmark (size_mismatch=True).
- NPIR at 256 MB and 512 MB targets: uses 1 GB actual benchmark (size_mismatch=True).
- YPIR: all benchmarks use 1-bit entry size (size_mismatch=True for all targets at 256B entry size).
- VIA: all benchmarks use 1-bit entry size (size_mismatch=True for all targets at 256B entry size). Smallest database is 1 GB.
- iSimplePIR: benchmarks 1 GB database; no 256 MB or 512 MB targets (size_mismatch=True for sub-1 GB targets).

**Hardware heterogeneity.** Papers span 2017 to 2026 and use different server hardware. Absolute performance numbers across papers are not directly comparable — a scheme benchmarked in 2025 on a contemporary server appears faster than it would on 2017-era hardware. Communication metrics are hardware-independent and more reliable for cross-scheme comparison. Throughput ratios between schemes from the same paper are more trustworthy than ratios across papers. This caveat applies throughout the document; it is not repeated per comparison.

**Variant selection.** Several schemes define multiple variants with distinct performance characteristics. For comparison figures, one primary variant per scheme was selected:
- **SealPIR:** d=2 (dimension-2, the scheme's default configuration)
- **Spiral:** base (excludes SpiralStream, SpiralPack, and SpiralStreamPack)
- **OnionPIR:** stateless (zero preprocessing; the stateful variant with offline hints is shown separately in scheme profiles)
- **MulPIR:** base (the paper's primary MulPIR configuration)
- **Respire:** base (single variant)
- **YPIR:** base (single-bit records, primary contribution)
- **OnionPIRv2:** n=2048 (RLWE ring dimension 2048, with 3.75 KB native entries — more relevant to hot-state than n=4096 with 22.5 KB entries)
- **Pirouette:** base (single variant)
- **NPIR:** base (single variant)
- **VIA:** no-offline (VIA without offline communication — the primary contribution; VIA-C variant with 14.8 MB offline hint shown in profiles)
- **iSimplePIR:** entry-level-row (entry-level granularity, row-major storage layout; preferred for update-frequent scenarios)

Where multiple variants provide meaningfully different tradeoffs (OnionPIR stateless vs. stateful, OnionPIRv2 n=2048 vs. n=4096, VIA vs. VIA-C), both are shown in the per-scheme profile charts in the [companion profiles document](hot-state-pir-scheme-profiles.md). Comparison figures show only the primary variant to avoid visual clutter.

**Update cost tiers.** Update cost classification uses the following thresholds, chosen relative to Ethereum's 12-second block time:
- **Low:** rebuild_time ≤ 12 seconds (within one block time)
- **Medium:** rebuild_time ≤ 120 seconds (within 10 block times)
- **High:** rebuild_time > 120 seconds
- **Unknown:** no rebuild timing data available (all schemes are full-rebuild; "unknown" refers to unmeasured rebuild time, not absence of update model)

**Rate metrics.** Communication rate (entry_size / total_online_communication) is calculated for 256-byte entries. Data is available only for Spiral, OnionPIR, Respire, and Pirouette at 256B; all others have no 256B entry-size benchmark data.

---

## Schemes Under Comparison

The eleven schemes are presented in chronological order by publication year. Each scheme is summarized with a hot-state tradeoff descriptor reflecting its update model, query latency profile, and communication behavior. For full construction details, cryptographic assumptions, and per-scheme performance breakdowns, see the [companion profiles document](hot-state-pir-scheme-profiles.md).

**SealPIR (2017).** SealPIR (Angel, Chen, Laine, Setty) is a foundational single-server PIR scheme based on BV/FV homomorphic encryption over RLWE. Its key contribution is oblivious expansion — compressing queries by a factor of up to 274× for 288-byte entries, reducing upload communication substantially relative to the XPIR baseline. SealPIR requires database-dependent server-side preprocessing, which must be fully rerun for any database change. The paper does not report rebuild timing, placing SealPIR in the *unknown* update-cost tier. Benchmarks are available at approximately 256–281 MB database sizes; at these sizes, server response time is approximately 2–3.5 seconds. Hot-state tradeoff profile: *Established full-rebuild scheme — competitive latency, unknown update cost.*

**MulPIR (2019).** MulPIR (Ali et al.) extends SealPIR by incorporating multiplicative homomorphism alongside additive, enabling up to 80% communication reduction relative to SealPIR while maintaining comparable server computation. MulPIR supports cross-client batch queries. However, the only published benchmark database is 1.44 MB (5,000 × 288-byte records) — the smallest of any scheme in this comparison. All normalized entries for MulPIR use this benchmark with size_mismatch=True; MulPIR's performance at 256 MB or larger databases is not available from the paper. Hot-state tradeoff profile: *Established full-rebuild scheme — communication-efficient, no large-DB benchmarks.*

**OnionPIR (2021).** OnionPIR (Mughees, Chen, Ren) focuses on response compression using RGSW external products, achieving a 2× smaller response than SealPIR for equivalent databases. The stateless variant requires no preprocessing, while the stateful variant trades offline setup for improved query-time performance. This analysis uses the stateless variant's TotalComputation metric (QueryUnpack + DotProducts), which is the correct server computation benchmark per the paper — not the QueryUnpack-only value. Server response time for the stateless variant is 400.9 seconds at ~30 MB and 6,416.2 seconds at ~500 MB, making OnionPIR an extreme outlier: 100–1,000× slower than other schemes at comparable database sizes. This is a consequence of the stateless design: the server pays full query-time computation cost rather than amortizing it over preprocessing. Hot-state tradeoff profile: *Stateless architecture, extreme query cost — outlier in all server-time comparisons.*

**Spiral (2022).** Spiral (Menon, Wu) achieves a 4.5× query-size reduction over OnionPIR and a 2× throughput improvement through FHE composition — translating between Regev and GSW ciphertexts for controlled noise growth. Spiral uses database-independent public parameters that can be reused across queries, but any database change requires regenerating the preprocessing. Rebuild time is not benchmarked in the paper. Server response time at approximately 268 MB is 1.69 seconds — among the lowest in this comparison. Spiral's benchmarks use 256-byte entries, enabling direct rate comparison. Hot-state tradeoff profile: *Established full-rebuild scheme — lowest latency of the 2017-2022 generation, unknown update cost.*

**Respire (2024).** Respire (Burton, Menon, Wu) builds on Spiral with subring embedding and ring switching, achieving 5.9× lower online communication than Spiral for 256-byte records. Critically for hot-state analysis, Respire is the only scheme in this comparison to explicitly benchmark rebuild time: 16.8 seconds for a 256 MB database and 569 seconds for 8 GB, scaling linearly with database size. The 16.8-second figure places Respire in the *medium* update-cost tier (exceeds the 12-second block time threshold). Respire supports batch queries (single-client), achieving 3.4–7.1× communication reduction for batch sizes up to 128. Communication: 4.1 KB query, 2.0 KB response at 256 MB; 7.7 KB query, 2.0 KB response at 1 GB. Offline hint: 3.9 MB (client-specific public parameters, one-time reusable). Hot-state tradeoff profile: *Full-rebuild with measured cost — best update-time data at hot-state-relevant sizes, medium update-cost tier.*

**YPIR (2024).** YPIR (Menon, Wu — same authors as Spiral) achieves high-throughput PIR with *silent preprocessing*: the server precomputes a query-independent hint server-side, with no offline communication to the client. This eliminates the offline hint download that schemes like Respire (3.9 MB) and Pirouette (1.2 GB) require, while achieving 7.8 GB/s throughput at 1 GB. YPIR is built on SimplePIR/DoublePIR with LWE-to-RLWE packing for response rate improvement. Preprocessing throughput is 39 MB/s at 1 GB, implying a full rebuild time of approximately 26 seconds at 1 GB — medium update-cost tier. YPIR's primary benchmarks use single-bit records; direct comparison with 256-byte hot-state records requires caution. Cross-client batching is supported (1.3× throughput improvement at batch size 4). Hot-state tradeoff profile: *Silent-preprocessing scheme — no offline hint, high throughput, medium update-cost tier, entry-size mismatch.*

**OnionPIRv2 (2025).** OnionPIRv2 (Chen, Ren) improves on OnionPIR by combining BFV and RGSW with external products for noise control, achieving 1,100–1,600 MB/s server throughput — an 11× improvement over the OnionPIR prototype. OnionPIRv2 reports throughput rather than per-query latency; server_time_s data is N/A in the normalized benchmark table. The paper does not discuss database updates or mutations. OnionPIRv2's preprocessing is database-independent (key material only, 0.63–2.9 MB), making it architecturally the most favorable for hot-state among the 2025 schemes: the preprocessing state does not need to be rebuilt when the database changes. However, the paper provides no update benchmarks to confirm this inference. OnionPIRv2's native entry sizes are 3.75–22.5 KB (not 256-byte records), and its smallest benchmarked database is 0.9 GB. These factors limit direct comparison with other schemes in this document. Hot-state tradeoff profile: *High-throughput recent scheme — DB-independent preprocessing (architecturally favorable for updates), throughput-only reporting.*

**Pirouette (2025).** Pirouette (Kang, Schild) achieves the smallest query size of any scheme: 36 bytes for a database of up to 2^25 records, accomplished via a novel v-bit RLWE selector construction for homomorphic bit decomposition. This is 420× smaller than Respire's query. The tradeoff is a substantial one-time offline setup: 1.2 GB of evaluation keys must be downloaded by the client before queries can be issued. Server response time at 256 MB is 19 seconds and at ~1 GB is 26 seconds, positioning it in the mid-range for latency. Pirouette's hypercube polynomial packing encodes database content (full-rebuild model), but the paper provides no update benchmarks. It is unclear whether the 1.2 GB client evaluation keys must be re-downloaded after a database rebuild. The "client-light" classification applies to per-query client state (0 bytes stored between queries); the 1.2 GB offline setup is a one-time initialization cost, not a recurring per-query hint. Hot-state tradeoff profile: *Query-minimizing scheme — extreme one-time setup cost, full-rebuild model with no measured update cost.*

**NPIR (2025).** NPIR (Lin, Wang, Wang, Chen) is the only NTRU-based scheme in this comparison, using a novel NTRU packing technique to reduce response size for moderate-size records (2–128 KB). NPIR achieves 715 MB/s throughput for a 32 GB database with 32 KB records. NPIR's preprocessing is database-dependent (polynomial encoding + NTT conversion), so database changes require a full server-side rebuild. The preprocessing time (13.32 seconds for a 1 GB database with 32 KB records) serves as a rebuild proxy, placing it in the *medium* update-cost tier (marginally above the 12-second threshold). NPIR's client secret key is DB-independent — clients require no action after a server-side rebuild. NPIR's benchmarks are at 32 KB entry sizes, which do not match the 256-byte entry sizes of schemes like Spiral and Respire — direct communication-rate comparison is not available. Supports cross-client batch queries (NPIR_b variant). Hot-state tradeoff profile: *Novel NTRU-based scheme — full-rebuild with measured preprocessing proxy at 1 GB, medium update-cost tier.*

**VIA (2025).** VIA (Liu, Wang, Zhang) achieves O(log N) online communication complexity without any offline communication — the response size grows logarithmically with database size rather than polynomially. The scheme is built on RLWE with DMux-CMux operations and LWE-to-RLWE conversion. At 1 GB with single-bit records, VIA achieves 2.26 GB/s online computation throughput, 473 KB query size, and 15.5 KB response. Crucially, the VIA paper reports *offline computation* time of 1.06 seconds at 1 GB (Table 1, page 18) — the server preprocessing cost. This is the only scheme in this analysis with published preprocessing data below the Ethereum 12-second threshold, placing VIA in the *low* update-cost tier. A second variant, VIA-C, adds a fixed 14.8 MB offline hint to further reduce query size to 0.568 KB; VIA-C's offline computation is 2.09 s at 1 GB (also *low* tier). Both VIA benchmarks use single-bit records; behavior at 256-byte entry sizes is not reported. Hot-state tradeoff profile: *Silent-preprocessing scheme — first measured preprocessing below 12 s block time, O(log N) communication, single-bit entry size only.*

**iSimplePIR (2026).** iSimplePIR (Lu, Xu, Li, Wang, Cui) provides the first formal definition of single-server incremental PIR. It extends SimplePIR with entry-level incremental preprocessing: when a fraction of the database is updated, only the affected hint segments are recomputed rather than the full database. For a 1% update of a 1 GB database, the entry-level row-major variant requires 1.70 s offline computation and 1.26 MB offline communication; the column-major variant requires 0.77 s but 28.50 MB offline communication. Online performance inherits SimplePIR (~10 GB/s at 1 GB). **Critical caveat: iSimplePIR inherits SimplePIR's 121 MB offline hint requirement.** The client must download 121 MB once before queries can begin; after incremental updates, only the modified hint segments (1.26 MB for 1% row-major update) need re-downloading. iSimplePIR is classified as *offline-hint* — not client-light. The incremental mechanism is formally applicable to SimplePIR-family schemes: YPIR, DoublePIR, APIR, and VeriSimplePIR. Hot-state tradeoff profile: *Incremental preprocessing — first formally incremental single-server PIR, sub-second update cost for small mutations, but requires 121 MB offline hint.*

---

## Query Performance

Server response time is the primary query performance metric: the time from receiving a query to returning the response. This section covers single-query latency at hot-state-relevant database sizes.

![Server response time scaling across database sizes](../figures/static/scaling_server_time_light.png)

The scaling plot above shows server response time as a function of database size. Note the log-scale y-axis: OnionPIR's values (400–6,416 s) are 2–3 orders of magnitude above the cluster formed by all other schemes. YPIR and VIA appear in this plot with significant database size mismatches relative to the 256-byte hot-state target — their benchmarks cover 1–32 GB with single-bit records.

**OnionPIR is an extreme outlier.** The stateless OnionPIR variant requires TotalComputation — QueryUnpack plus all DotProducts — at query time. At a 30 MB actual database (normalized to 256 MB target), this is 400.9 seconds; at 500 MB, it is 6,416.2 seconds. This is a structural consequence of the stateless design: no preprocessing is amortized, so the server pays full cost per query. The stateless model that eliminates preprocessing overhead entirely does so by shifting all cost to query time — a tradeoff that is impractical for latency-sensitive applications.

![Query latency at approximately 1 GB database](../figures/static/bars_query_latency_1gb_light.png)

Excluding OnionPIR from the narrative (its values dominate any shared scale), the bar chart above shows server latency at approximately 1 GB. Respire achieves 3.48 seconds at an actual 1 GB database; Spiral achieves 4.92 seconds at 1.6 GB actual (size_mismatch); NPIR achieves 5.84 seconds at 1 GB actual; Pirouette achieves 26 seconds at ~1 GB actual. SealPIR's nearest benchmark is 281 MB (3.52 s) with size_mismatch for the 1 GB target. YPIR achieves 129 ms at 1 GB (7.8 GB/s throughput) and VIA achieves 0.442 s (2.26 GB/s throughput) — both with single-bit records, which differ from the 256-byte hot-state target. iSimplePIR inherits SimplePIR's online performance (~95 ms server computation at 1 GB, 10.5 GB/s), but this is not independently benchmarked as a distinct scheme.

**OnionPIRv2 is excluded from server-time comparisons.** The paper reports throughput (1,109 MB/s at 0.9 GB with 3.75 KB entries) but not per-query latency. The server_time_s column is N/A in the normalized benchmarks. OnionPIRv2's throughput figure — derived from 0.9 GB / ~0.83 seconds — implies competitive latency, but this is an approximation, not a directly reported value.

**MulPIR's benchmark database is 1.44 MB.** All three normalized rows for MulPIR (256 MB, 512 MB, 1 GB targets) use the same 1.44 MB actual benchmark (server time: 3.91 s). These values should not be used as predictors of MulPIR's performance at hot-state-relevant database sizes.

**YPIR and VIA benchmarks have entry-size mismatches.** YPIR's 129 ms at 1 GB and VIA's 0.442 s at 1 GB use single-bit record retrieval. The computational cost of retrieving a 256-byte record may differ; these figures should not be treated as definitive hot-state latency predictions.

---

## Update Overhead

Update overhead is the primary hot-state concern. This section addresses what is known and, equally importantly, what is not known about rebuild costs for each scheme.

![Update Cost Scaling -- Rebuild/preprocessing time vs database size for schemes with measured data](../figures/static/bars_update_cost_scaling_light.png)

The figure above shows update/rebuild/preprocessing time as a function of database size for schemes with available measurements: Respire (measured rebuild time), NPIR (preprocessing as rebuild proxy), OnionPIR stateful-offline (offline phase as preprocessing cost proxy), SealPIR SETUP times (extracted from benchmark notes), MulPIR ServerExpand times (extracted from benchmark notes), VIA offline computation, and iSimplePIR incremental offline computation. The Ethereum 12-second block time is marked as a reference line.

**What is known:**

*Respire* is the only scheme with a directly measured rebuild time at a hot-state-relevant database size. The paper reports 16.8 seconds to rebuild the preprocessed database for a 256 MB database (16.8 s > 12 s → medium tier). For 8 GB, rebuild time is 569 seconds, with the paper noting linear scaling with database size. Extrapolating linearly (following the paper's stated scaling law): a 512 MB database would require approximately 33.6 seconds; a 1 GB database approximately 67.2 seconds. These are the paper's implied values, not measured values.

*NPIR* reports preprocessing time of 13.32 seconds for a 1 GB database with 32 KB records (13.32 s > 12 s → medium tier). The preprocessing step (polynomial encoding + NTT conversion) is database-dependent and would be re-run for database updates. NPIR's preprocessing time functions as a rebuild proxy, though the paper does not explicitly frame it as an update cost.

*VIA* reports offline computation time of 1.06 seconds for a 1 GB database with single-bit records (Table 1, page 18 of VIA paper). VIA's offline computation is the server-side preprocessing step analogous to Respire's rebuild time — it is database-dependent and must be re-run when the database changes. At 1 GB, 1.06 s < 12 s → low tier. This is the only scheme in this comparison where the published data supports a claim of sub-block-time preprocessing at a 1 GB scale. The VIA-C variant has 2.09 s at 1 GB (also low tier). Two important caveats: (a) VIA's benchmark uses single-bit records, not 256-byte hot-state records; (b) the paper does not discuss hot-state applicability, and the update scenario is inferred from the preprocessing cost structure.

*iSimplePIR* reports incremental offline computation of 0.77–1.70 seconds for a 1% update of a 1 GB database (Table 2, page 18 of iSimplePIR paper). This is *incremental* update cost — only the affected fraction is reprocessed. For a fresh database or complete database replacement, iSimplePIR falls back to SimplePIR's full rebuild (~270 seconds at 1 GB, derived from SimplePIR's 3.7 MB/s preprocessing throughput per YPIR paper Table 2). The incremental mode is the scheme's primary contribution; the full-rebuild fallback is medium-to-high tier.

**What is not known:**

*SealPIR, Spiral, OnionPIR, MulPIR, YPIR, OnionPIRv2, and Pirouette* all use a full-rebuild model: any database change requires re-running the database-dependent preprocessing. None of these papers benchmark the preprocessing time as a rebuild cost at hot-state-relevant database sizes. SealPIR and MulPIR note that preprocessing time "varies by database size" without providing absolute numbers at 256 MB or larger. YPIR's preprocessing throughput (39 MB/s at 1 GB) allows a derived estimate of ~26 seconds full rebuild at 1 GB (medium tier), but this is an approximation, not a measured value. OnionPIRv2's database-independent preprocessing implies negligible rebuild cost, but the paper provides no update benchmarks.

**Inferred full-rebuild category:**

*Pirouette* and *OnionPIRv2* do not describe database update mechanisms in their papers, but are classified as `update_type: full-rebuild` because their architectures imply database-dependent server-side state that must be refreshed when the database changes. Pirouette's hypercube polynomial packing encodes database content, requiring server re-encoding on any update. OnionPIRv2 is architecturally distinct: its preprocessing generates key material only (no database-dependent computation), meaning the preprocessing itself does not need to be repeated on database updates — only the underlying database data needs to be swapped. Neither paper provides benchmarks for the update scenario.

**Update cost table across all eleven schemes:**

| Scheme | Update Cost Tier | Measured Value | Notes |
|--------|-----------------|----------------|-------|
| SealPIR | Unknown | — | Full-rebuild; preprocessing time not reported |
| MulPIR | Unknown | — | Full-rebuild; only 1.44 MB benchmark |
| OnionPIR | Unknown | — | Stateless: trivially zero; stateful: not timed |
| Spiral | Unknown | — | Full-rebuild; preprocessing time not reported |
| Respire | Medium | 16.8 s (256 MB) | Directly measured rebuild time |
| YPIR | Medium | ~26 s (1 GB, derived) | Derived from 39 MB/s prep throughput |
| OnionPIRv2 | Unknown | — | DB-independent preprocessing; no update benchmark |
| Pirouette | Unknown | — | Full-rebuild inferred; no update benchmark |
| NPIR | Medium | 13.32 s (1 GB) | Preprocessing as rebuild proxy |
| VIA | Low | 1.06 s (1 GB) | Offline computation; first below 12 s threshold |
| iSimplePIR | Low (incremental) | 0.77–1.70 s (1% of 1 GB) | Incremental only; full rebuild ~270 s |

**Partial preprocessing picture across multiple schemes:**

While explicit rebuild benchmarks are rare, preprocessing or setup timing data is available for several schemes. SealPIR SETUP times (0.23 s at approximately 17K entries, 1.04 s at 262K entries, 4.26 s at 1M entries with 288-byte records) and MulPIR ServerExpand times (145 ms to 3,560 ms) were extracted from benchmark notes in the original papers and were not previously surfaced as update-cost proxies. OnionPIR's stateful-offline variant (10.6 s to 87.1 s across its benchmarked database range) provides a proxy for preprocessing cost when offline hints are used. These measurements, combined with Respire's directly measured 16.8 s, NPIR's preprocessing proxy of 13.32 s, VIA's offline computation of 1.06 s, and iSimplePIR's incremental 0.77–1.70 s, give the best available picture of preprocessing overhead across the eleven schemes.

![Preprocessing Time Comparison -- Setup/rebuild cost across schemes at available database sizes](../figures/static/bars_preprocessing_time_light.png)

The figure above shows preprocessing and setup times for schemes with available measurements. SealPIR and MulPIR SETUP/ServerExpand times were extracted from benchmark notes; OnionPIR stateful-offline server times represent offline preprocessing cost; Respire and NPIR provide explicit rebuild and preprocessing benchmarks; VIA contributes the first sub-threshold measurement; iSimplePIR contributes incremental update benchmarks.

**Ethereum block-time context:**

Ethereum's 12-second block time is the operational constraint for hot-state PIR. A scheme that can rebuild its preprocessed database within 12 seconds could, in principle, maintain an up-to-date PIR-accessible hot state on every block boundary. Respire at 256 MB (16.8 s) and NPIR at 1 GB (13.32 s) both miss this threshold by small margins. VIA at 1 GB (1.06 s) meets it, but benchmarks on single-bit records. Whether any scheme can stay within 12 seconds for 256-byte records at 256–500 MB hot-state size is an open empirical question for all schemes except Respire (where the direct measurement confirms it misses by 4.8 seconds).

---

## Communication Costs

Online communication per query is the total data transferred: query size (client to server) plus response size (server to client). Offline communication — one-time setup costs — is reported separately where applicable.

![Communication rate at 256-byte entries](../figures/static/bars_comm_rate_256b_light.png)

The bar chart above shows communication rate (entry_size / total_online_bytes) at 256-byte entries. Higher rate means the response is more efficient relative to the entry size being retrieved. Data is available for only four schemes at 256B: Spiral (rate = 140.0, 268 MB actual), Respire (rate = 38.8, 1 GB actual), OnionPIR (rate = 6,144 at 30B entry size — note: OnionPIR has no 256B benchmark; this is a 30-byte entry size data point), and Pirouette (rate = 8.14, 977 MB actual). YPIR and VIA have no 256-byte entry-size rate data; their benchmarks use single-bit records.

![Communication scaling across database sizes](../figures/static/scaling_communication_light.png)

The scaling plot shows total online communication (query + response) across database sizes. Spiral achieves 35 KB (14 KB query + 21 KB response) at 256 MB; Respire achieves 6.1 KB (4.1 KB query + 2.0 KB response) at 256 MB — the lowest online communication of any scheme with data at this size. Pirouette achieves 2.036 KB total online (36 B query + 2 KB response) at 244 MB but requires 1.2 GB offline setup. VIA achieves 488.6 KB (473.1 KB query + 15.5 KB response) at 1 GB with single-bit records; YPIR achieves 858 KB (846 KB query + 12 KB response) at 1 GB with single-bit records.

**VIA and YPIR communication data.** VIA no-offline: 473 KB query + 15.5 KB response at 1 GB (single-bit records). VIA-C: 0.568 KB query + 1.439 KB response at 1 GB with 14.8 MB offline hint. YPIR: 846 KB query + 12 KB response at 1 GB (single-bit records; query includes 462 KB key-switching parameters). iSimplePIR inherits SimplePIR's online communication profile (~240 KB at 1 GB with single-bit records).

**Offline communication.** Four schemes have non-zero offline communication:
- *Respire:* 3.9 MB (client-specific public parameters, one-time reusable across queries)
- *Pirouette:* 1.2 GB (evaluation keys, one-time downloaded by client)
- *OnionPIRv2:* 0.63–2.9 MB (key material, stored on server rather than client)
- *VIA-C:* 14.8 MB fixed (query-parameter keys; not database-content-dependent; does NOT need refresh after database updates)
- *iSimplePIR:* 121 MB offline hint (inherited from SimplePIR; must be downloaded once; incremental updates require only partial re-download of 1.26–28.50 MB per 1% update of 1 GB)

The "client-light" classification applies to per-query stored state — all eleven schemes except iSimplePIR store 0 bytes of per-query hints on the client side. iSimplePIR requires 121 MB stored client-side for the SimplePIR offline hint; after incremental updates, only the modified hint segments (1.26 MB for row-major 1% update) need re-downloading.

**Query and response sizes.** Among schemes with 256B entry data:
- Pirouette: 36 B query, 2 KB response (total: 2.036 KB online, 1.2 GB offline)
- Respire: 4.1 KB query, 2.0 KB response at 256 MB (total: 6.1 KB)
- Spiral: 14 KB query, 21 KB response at 256 MB (total: 35 KB)
- SealPIR: 61.4 KB query, 307 KB response at 281 MB (total: 368 KB)
- OnionPIR: 64 KB query, 128 KB response at stateless variant (total: 192 KB)
- MulPIR, OnionPIRv2, NPIR, YPIR, VIA, iSimplePIR: no 256B entry-size communication data available

---

## Preprocessing

Ten of eleven schemes are classified as *client-light*: clients store 0 bytes of per-query hints. iSimplePIR is the exception, inheriting SimplePIR's 121 MB offline hint — it is classified as *offline-hint*. Client-light is a meaningful property in the Ethereum context, where clients may be resource-constrained and persistent client-server relationships for hint management are undesirable.

The "client-light" classification, however, refers specifically to per-query client state — not one-time setup. Several clarifications are important:

1. *Pirouette* requires a 1.2 GB one-time offline download of evaluation keys. This is a significant setup cost, but the evaluation keys are not re-downloaded per query. The 36-byte query size applies once the 1.2 GB offline phase is complete.

2. *Respire* requires clients to upload 3.9 MB of client-specific public parameters once per client. These parameters are reusable across subsequent queries without re-upload.

3. *OnionPIRv2* stores 0.63–2.9 MB of key material on the server (not client-side), requiring a one-time upload.

4. *iSimplePIR* requires the client to download SimplePIR's 121 MB offline hint before the first query. This is a large one-time cost. After incremental updates, only modified hint segments need re-downloading. iSimplePIR is not client-light by the project's definition.

5. *VIA-C* requires the client to download a 14.8 MB fixed offline hint. VIA-C's hint is query-parameter-dependent (not database-content-dependent), meaning it does not need to be re-downloaded when the database changes.

**Server preprocessing models:**

| Scheme | Preprocessing Type | Database-Dependent | Reusable After Update |
|--------|-------------------|--------------------|----------------------|
| SealPIR | Database-dependent server-side | Yes | No — full rebuild required |
| MulPIR | Database-dependent server-side | Yes | No — full rebuild required |
| OnionPIR | Stateless: none; Stateful: offline phase | Stateful: Yes | No — rebuild required |
| Spiral | Server-side public parameter generation | Yes | No — rebuild required |
| Respire | Database packing + NTT transformation | Yes | No — rebuild required |
| YPIR | Silent preprocessing (server-side hint) | Yes | No — full rebuild required |
| OnionPIRv2 | Key material only (minimal) | No | Yes — parameters don't change with DB |
| Pirouette | Server-side encoding + client key download | Likely yes | Unknown — not specified |
| NPIR | Database encoding + NTT conversion | Yes | No — rebuild required |
| VIA | Offline computation (database-dependent) | Yes | No — full recomputation required |
| iSimplePIR | Incremental hint update (SimplePIR extension) | Yes (partial) | Partial — incremental re-download |

OnionPIRv2 is notable for requiring no database-dependent preprocessing: the 0.63–2.9 MB key material is query-parameter-dependent, not database-content-dependent. This means OnionPIRv2's preprocessing does not need to be re-run when the database changes — but the paper provides no explicit update mechanism to reload the underlying database data into the server's query pipeline.

VIA-C's 14.8 MB offline hint is fixed across all database sizes (same at 1 GB, 4 GB, and 32 GB), suggesting it is query-parameter-dependent rather than database-content-dependent — analogous to OnionPIRv2's server-side key material, but stored client-side.

**Preprocessing and reusability.** For schemes with database-dependent preprocessing, the preprocessing output becomes invalid whenever the database changes. In the hot-state setting (12-second update cycle), preprocessing must either (a) complete faster than the update rate, (b) be batched so updates are amortized, or (c) be accepted as producing a stale-data window. VIA provides the first data point supporting option (a) at 1 GB scale, though with entry-size caveats. Respire provides the most complete direct measurement confirming the 256 MB case misses by 4.8 seconds. iSimplePIR's incremental mode is specifically designed for option (b) — small mutations can be processed in sub-second time, avoiding full rebuilds for frequent small updates.

---

## Tradeoff Profiles

The eleven schemes cluster into five groups based on their hot-state-relevant properties: update mechanism type, query latency, communication profile, and benchmark completeness.

![Hot-state PIR scheme profiles overview](../figures/static/profiles_overview_light.png)

The overview plot above shows per-scheme radar profiles across five dimensions: server time, query size, response size, update tier, and benchmark completeness. Groups are described below.

### Group 1: Established Full-Rebuild Schemes (SealPIR, Spiral, OnionPIR, MulPIR)

SealPIR (2017), MulPIR (2019), OnionPIR (2021), and Spiral (2022) share a common update model: full-rebuild on any database change, with no reported rebuild timing. They represent the first generation of practical single-server PIR schemes, each advancing the state of the art in query compression, communication efficiency, or response size.

Within this group, query latency diverges sharply. Spiral achieves 1.69 s at 256 MB; SealPIR achieves 2.0–3.52 s. OnionPIR is an extreme outlier (400–6,416 s) due to its stateless architecture paying full query-time computation. MulPIR has no benchmark at hot-state-relevant sizes (its only data point is a 1.44 MB database).

For hot-state deployment, this group's defining characteristic is the uncertainty of update cost. The full-rebuild model implies that any database change triggers a full preprocessing cycle, but without timing data, the practical feasibility at 256–512 MB scales is unknown.

### Group 2: Full-Rebuild with Measured Cost (Respire, NPIR)

Respire and NPIR are the two schemes with measured rebuild cost data. Respire has explicitly benchmarked rebuild time at a hot-state-relevant database size: 16.8 seconds at 256 MB, placing it 4.8 seconds above the 12-second block time threshold. This positions Respire as the best-documented candidate for hot-state deployment analysis — not because it necessarily meets the threshold, but because it is the only scheme for which the question can be evaluated numerically from paper data at 256 MB. NPIR's preprocessing time (13.32 s at 1 GB) provides a second data point, though with caveats around entry size mismatch.

Respire's communication profile is also among the most favorable for small-record databases: 6.1 KB total online communication at 256 MB with 256-byte entries. Its 3.9 MB offline hint is manageable as a one-time client setup cost.

The Pareto-optimal question on the update-query plane — is Respire dominated by another scheme simultaneously better on both rebuild time and query latency? — cannot be answered for most of the comparison set because rebuild times are not reported.

![Respire performance profile](../figures/static/profile_respire_light.png)

NPIR joins Respire in Group 2 as a scheme with measured rebuild cost data. NPIR's preprocessing time (13.32 s at 1 GB with 32 KB records) is a proxy for rebuild cost, and 13.32 s is close to the 12-second threshold. NPIR's preprocessing is database-dependent (polynomial encoding + NTT conversion), so this figure represents a reasonable estimate of update cost. The 32 KB entry size, however, does not match the 256-byte hot-state target, so scaling behavior at smaller entry sizes is unknown.

![NPIR performance profile](../figures/static/profile_npir_light.png)

### Group 3: Inferred Full-Rebuild (OnionPIRv2, Pirouette)

OnionPIRv2 (2025) and Pirouette (2025) are classified as full-rebuild based on architectural analysis, though neither paper discusses database updates. Both are distinct from Group 1 and Group 2 in that they lack any measured rebuild benchmarks.

OnionPIRv2's throughput-focused design (1,109 MB/s at 0.9 GB) and DB-independent preprocessing give it an architecturally favorable position for hot-state: the preprocessing does not encode database content, so server-side database swaps do not require preprocessing to be repeated. This makes OnionPIRv2 architecturally the most favorable scheme for hot-state among those surveyed. The caveat: the paper provides no update benchmarks to confirm this inference in practice.

Pirouette's hypercube polynomial packing encodes database content, requiring full server-side re-encoding on any database change. The paper provides no update benchmarks. Whether the 1.2 GB client evaluation key download must be repeated after a server-side database rebuild is unspecified — this ambiguity is the critical open question for Pirouette hot-state deployment.

### Group 4: Silent Preprocessing (YPIR, VIA)

YPIR (2024) and VIA (2025) share a defining characteristic: neither requires any offline communication from server to client. The server precomputes preprocessing (YPIR: server-side hint; VIA: offline computation) entirely on the server side, and the client receives no large hint download before queries begin. This distinguishes them from schemes like Pirouette (1.2 GB client download) and Respire (3.9 MB client hint), and from iSimplePIR (121 MB SimplePIR hint).

Within this group, update cost differs meaningfully. VIA's offline computation at 1 GB (1.06 s) is the only published measurement below the Ethereum 12-second threshold — placing VIA in the *low* update-cost tier. YPIR's derived preprocessing time (~26 s at 1 GB) places it in the *medium* tier. Both schemes benchmark on single-bit records, not the 256-byte hot-state target. Extrapolation to 256-byte records and 256–512 MB database sizes is not supported by the published data.

VIA achieves O(log N) online communication — response size grows logarithmically with database size rather than polynomially. This is a theoretical advance but comes with 473 KB query size at 1 GB (large relative to Respire's 4.1 KB or Spiral's 14 KB at similar scales). YPIR achieves 7.8 GB/s throughput at 1 GB — among the highest in this comparison — at the cost of an 846 KB query (dominated by 462 KB key-switching parameters).

### Group 5: Incremental Update (iSimplePIR)

iSimplePIR (2026) stands alone as the only scheme with formal incremental preprocessing support. While all other ten schemes require a full server-side rebuild when the database changes, iSimplePIR enables entry-level preprocessing updates: for a 1% mutation of a 1 GB database, offline computation is 0.77–1.70 s and offline communication is 1.26–28.50 MB (depending on storage layout).

The key limitation is iSimplePIR's 121 MB offline hint requirement, inherited from SimplePIR. This is a significant client-side cost that all other schemes in this comparison do not impose. For hot-state deployment, the tradeoff is: incremental updates that stay well below the 12-second block time for small mutations, at the cost of a 121 MB initial client setup that must be maintained and incrementally updated.

iSimplePIR's incremental mechanism is formally applicable to other SimplePIR-family schemes (YPIR, DoublePIR, APIR, VeriSimplePIR) but not to the other nine schemes in this comparison, which use different preprocessing architectures (BFV-based, NTRU-based, RLWE subring-based, etc.).

---

## Incremental Update Mechanisms

All ten non-iSimplePIR schemes in this comparison use full-rebuild preprocessing: when the database changes, the server must reprocess the entire database before serving new queries. iSimplePIR (2026) introduces the first formal incremental preprocessing model for single-server PIR — enabling the server to update only the affected portions of the preprocessed hint when a fraction of the database changes.

### iSimplePIR Mechanism

iSimplePIR extends SimplePIR's offline preprocessing phase to support entry-level granularity. SimplePIR's preprocessing generates a *hint matrix* from the database: when the database changes, the corresponding hint segments can be selectively updated rather than recomputed from scratch.

Two storage layout variants determine the tradeoff between offline computation and offline communication:

- **Row-major storage:** Minimizes offline communication at the cost of more computation. For a 1% update of a 1 GB database: 1.70 s offline computation, 1.26 MB offline communication.
- **Column-major storage:** Minimizes offline computation at the cost of more communication. For a 1% update of a 1 GB database: 0.77 s offline computation, 28.50 MB offline communication.

Two granularity levels are available:

- **Entry-level:** Finest granularity — each database entry can be updated independently. This is the primary contribution of iSimplePIR and the preferred mode for hot-state scenarios.
- **Row-level:** Coarser granularity — updates at the row level of the hint matrix. Row-level column-major is a degenerate case with 172.45 s offline computation (essentially full rebuild cost) and 120.75 MB communication — not suitable for incremental scenarios.

**iSimplePIR incremental update benchmarks (1% update of 1 GB database):**

| Variant | Offline Computation | Offline Communication | Online Communication | Server Time | Throughput |
|---------|--------------------|-----------------------|---------------------|-------------|------------|
| Entry-level, row-major | 1.70 s | 1.26 MB | 240 KB | 94.62 ms | 10.6 GB/s |
| Entry-level, col-major | 0.77 s | 28.50 MB | 240 KB | 95.63 ms | 10.5 GB/s |
| Row-level, row-major | 1.77 s | 1.26 MB | 241 KB | 95.73 ms | 10.4 GB/s |
| Row-level, col-major | 172.45 s | 120.75 MB | — | — | — |

Source: iSimplePIR, Table 2, page 18. All benchmarks for 1% mutation of 1 GB database on Intel i7 @ 3.3 GHz with 1-bit entries.

The online performance (server time ~95 ms, throughput ~10.5 GB/s) is inherited from SimplePIR and does not change between the incremental update variants.

### Applicability Analysis

The iSimplePIR mechanism is formally applicable to schemes that share SimplePIR's LWE-based hint matrix structure. The iSimplePIR paper explicitly states applicability to DoublePIR, APIR (Authenticated PIR), VeriSimplePIR, and YPIR.

Applicability of iSimplePIR's incremental mechanism to each of the eleven schemes in this comparison:

| Scheme | Crypto Basis | SimplePIR-Family | Applicable? | Notes |
|--------|-------------|------------------|-------------|-------|
| SealPIR | BV/FV + RLWE | No | No | Different preprocessing structure (BFV-based) |
| MulPIR | BFV + RLWE | No | No | Different preprocessing structure |
| OnionPIR | BFV + RGSW + RLWE | No | No | RGSW external products, not LWE hint matrix |
| Spiral | RLWE + GSW | No | No | Matrix Regev/GSW, different hint structure |
| Respire | RLWE (subring) | No | No | Subring embedding, not hint-based |
| YPIR | LWE + RLWE | **Yes** | **Yes** | Explicitly stated in iSimplePIR paper |
| OnionPIRv2 | LWE + RLWE + BFV + RGSW | No | No | Different preprocessing structure |
| Pirouette | FHE + LWE + RLWE | No | No | Hypercube polynomial structure |
| NPIR | NTRU | No | No | NTRU-based; not LWE hint matrix |
| VIA | RLWE (DMux-CMux) | Unclear | Unclear | Uses LWE-to-RLWE, but DMux-CMux preprocessing differs from SimplePIR hint |
| iSimplePIR | LWE (SimplePIR) | **Yes** | Self | The scheme itself |

The applicability boundary is the SimplePIR hint matrix structure: schemes that generate a different preprocessing representation (BFV-based, NTRU-based, subring-based, RGSW-based) cannot directly use iSimplePIR's incremental mechanism. NPIR, despite being close to the LWE family conceptually, uses NTRU packing and is not applicable.

VIA's applicability is uncertain. VIA uses LWE-to-RLWE conversion as part of its construction, but its preprocessing is based on the DMux-CMux framework rather than SimplePIR's hint matrix structure. Whether the incremental hint update mechanism can be adapted to VIA's preprocessing structure requires architectural analysis beyond what the papers report.

### Implications for Hot-State

For Ethereum hot-state, incremental preprocessing is significant because the database updates happen every 12 seconds. A scheme that can update its preprocessing in sub-second time for small mutations (1–10% of entries) avoids the full-rebuild bottleneck that characterizes all other schemes.

iSimplePIR's incremental update times (0.77–1.70 s for 1% of 1 GB) are well below the 12-second block time threshold, even for the row-major variant. For smaller mutation fractions (e.g., 0.1% of entries modified per block), the update cost would scale proportionally lower.

The key constraint is the 121 MB offline hint. iSimplePIR is not client-light: every client must download and maintain the SimplePIR hint (121 MB for 1 GB database), which scales linearly with database size. For mobile or embedded clients, or for scenarios where client storage is constrained, this is a significant barrier. By contrast, all other ten schemes in this comparison require 0 bytes of client-side hints (or 3.9 MB for Respire, 14.8 MB for VIA-C, 1.2 GB for Pirouette — but those are one-time setup costs, not continuously maintained state).

The Ethereum hot-state context specifically assumes that clients may be resource-constrained (light clients, wallets, embedded devices). A 121 MB client hint that must be maintained and incrementally updated is a deployment consideration that operators would need to evaluate against the benefit of sub-second incremental preprocessing.

---

## At a Glance

The table below renders the full feature comparison across all eleven schemes. Entries marked "unknown" or "N/A" represent genuine data gaps — no imputed or estimated values are used. The update_cost_tier column uses the thresholds defined in the Methodology section (low ≤ 12 s, medium ≤ 120 s, high > 120 s) and "unknown" where no rebuild timing data is available from the paper.

**Benchmark data at hot-state sizes (256 MB / 512 MB / 1 GB):**

| Scheme | Server Time @ 256 MB | Server Time @ 1 GB | Update Time | Offline Comm | Online Comm (256B entry) |
|--------|---------------------|--------------------|-------------|-------------|--------------------------|
| SealPIR | 2.01 s (actual 268 MB) | 3.52 s (actual 281 MB, mismatch) | unknown | 0 | 368 KB (288B entry) |
| MulPIR | 3.91 s (actual 1.44 MB, mismatch) | 3.91 s (actual 1.44 MB, mismatch) | unknown | 0 | no 256B data |
| OnionPIR | 400.9 s (actual 30 MB, mismatch) | 6416 s (actual 500 MB, mismatch) | unknown | 0 | no 256B data |
| Spiral | 1.69 s (actual 268 MB) | 4.92 s (actual 1.6 GB, mismatch) | unknown | 0 | 35 KB (256B entry) |
| Respire | 1.26 s (actual 250 MB) | 3.48 s (actual 1.0 GB) | 16.8 s (256 MB) | 3.9 MB | 6.1 KB (256B entry) |
| YPIR | N/A (mismatch: 1-bit entry) | 0.129 s (1 GB, 1-bit entry) | ~26 s (derived) | 0 | no 256B data |
| OnionPIRv2 | N/A (throughput only) | N/A (throughput only) | N/A | 0.63–2.9 MB | no 256B data |
| Pirouette | 19 s (actual 244 MB) | 26 s (actual 977 MB) | not reported | 1.2 GB | 2.036 KB (256B entry) |
| NPIR | 5.84 s (actual 1.0 GB, mismatch) | 5.84 s (actual 1.0 GB) | 13.32 s (1 GB, 32 KB) | 0 | no 256B data |
| VIA | N/A (mismatch: 1 GB min, 1-bit) | 0.442 s (1 GB, 1-bit entry) | 1.06 s (1 GB) | 0 (VIA) / 14.8 MB (VIA-C) | no 256B data |
| iSimplePIR | N/A (mismatch: 1 GB min) | 0.095 s (1 GB, 1-bit, inherited) | 0.77–1.70 s (1% of 1 GB) | 121 MB hint | no 256B data |

| Scheme | Year | Server Model | Crypto Assumptions | Preprocessing Required | Preprocessing Type | Batch (Single Client) | Batch (Cross Client) | Update Supported | Update Type | Mutation Sensitivity | Client Classification | Hint Size | Rebuild Time | Update Cost Tier | Client Rebuild Action |
|--------|------|-------------|-------------------|----------------------|-------------------|----------------------|---------------------|-----------------|------------|---------------------|----------------------|-----------|--------------|----------------|----------------------|
| SealPIR | 2017 | single-server | BV FHE; FV HE; RLWE | Yes | database-dependent server-side | No | Yes | No | full-rebuild | global | client-light | 0 bytes | varies by DB size | unknown | none |
| MulPIR | 2019 | single-server | BFV SHE; RLWE; SHE | Yes | database-dependent server-side | No | Yes | No | full-rebuild | global | client-light | 0 bytes | varies by DB size | unknown | none |
| OnionPIR | 2021 | single-server | BFV; RGSW; RLWE | No (stateless) | stateless: none; stateful: offline phase | No | No | No | full-rebuild | global | client-light | 0 bytes | not benchmarked | unknown | none or discard hints (stateful) |
| Spiral | 2022 | single-server | RLWE; Regev; GSW | Yes | server-side setup + public params | No | No | No | full-rebuild | global | client-light | 0 bytes | not benchmarked | unknown | none |
| Respire | 2024 | single-server | RLWE; circular security | Yes | server-side DB packing + NTT | Yes | No | No | full-rebuild | global | client-light | 0 bytes | 16.8 s (256 MB), 569 s (8 GB) | medium | none |
| YPIR | 2024 | single-server | LWE; RLWE | Yes | silent preprocessing (server-side hint) | No | Yes | No | full-rebuild | global | client-light | 0 bytes | ~26 s (1 GB, derived) | medium | none |
| OnionPIRv2 | 2025 | single-server | LWE; RLWE; BFV; RGSW | No | key material only | No | No | No | full-rebuild | none | client-light | 0 bytes | N/A (DB-independent preproc) | unknown | none |
| Pirouette | 2025 | single-server | FHE; LWE; RLWE | Yes | server encoding + key download | No | No | No | full-rebuild | global | client-light | 0 bytes | not benchmarked | unknown | unknown |
| NPIR | 2025 | single-server | NTRU; decisional NTRU | Yes | server encoding + NTT | No | Yes | No | full-rebuild | global | client-light | 0 bytes | 13.32 s (1 GB, 32 KB records) | medium | none |
| VIA | 2025 | single-server | RLWE; LWE | Yes | offline computation (database-dependent) | No | No | No | full-rebuild | global | client-light | 0 bytes (VIA) / 14.8 MB (VIA-C) | 1.06 s (1 GB, 1-bit) | low | none |
| iSimplePIR | 2026 | single-server | LWE | Yes | incremental hint update (SimplePIR extension) | No | No | Yes | incremental | entry-level | offline-hint | 121 MB (1 GB DB) | 0.77–1.70 s (1% of 1 GB) | low (incremental) | incremental hint re-download |

---

## Limitations

**Data sparsity across schemes.** The normalized benchmark table has significant N/A coverage. Rate metrics at 256B entry size are available for only four schemes (Spiral, OnionPIR, Respire, Pirouette). Rebuild times are available for only one scheme (Respire) at a hot-state-relevant database size, and for one scheme (NPIR) at 1 GB as a preprocessing proxy. VIA provides the only sub-threshold measurement (1.06 s) but at 1 GB with single-bit records. Cross-scheme comparisons on any single metric typically cover a subset of the eleven schemes.

**Hardware heterogeneity across eras.** Papers span 2017 to 2026. Server hardware, compiler optimizations, and RLWE library implementations have improved substantially over this period. A scheme benchmarked in 2017 on a contemporary server may perform very differently from what a current deployment would achieve. This is particularly relevant for SealPIR (2017) and MulPIR (2019), which predate AVX-512 optimizations that substantially accelerate RLWE arithmetic. YPIR (2024) benchmarks on Amazon EC2 r6i.16xlarge (Intel Xeon Platinum 8375C, 512 GB RAM); VIA (2025) uses AMD Ryzen 9 9950X; iSimplePIR (2026) uses Intel i7 @ 3.3 GHz, 16 GB RAM — these are not comparable hardware baselines.

**Size mismatches in normalization.** MulPIR's sole benchmark at 1.44 MB renders its normalized entries for 256 MB, 512 MB, and 1 GB targets unreliable. OnionPIR's 256 MB target uses a 30 MB actual benchmark (10× mismatch). SealPIR's 1 GB target uses a 281 MB actual. YPIR and VIA have no benchmarks below 1 GB; their 256 MB and 512 MB normalized rows carry size_mismatch=True. iSimplePIR has no benchmarks below 1 GB.

**Entry size mismatch for new schemes.** YPIR and VIA benchmark exclusively with single-bit records; iSimplePIR uses single-bit records for microbenchmarks. The hot-state Ethereum target is 256-byte records. Communication rate, server computation, and preprocessing costs may all differ at 256-byte granularity. These schemes cannot be directly compared on communication rate with Spiral, Respire, and SealPIR, which benchmark at 256–288 bytes.

**No independent benchmarks.** All data comes from the original papers. Authors benchmark their own scheme against selected baselines, potentially with more careful optimization of their own code. Where schemes appear as baselines in other papers (e.g., Spiral and Respire appear as baselines in the VIA paper), the cross-paper comparison provides a partial check — but no fully independent benchmark suite was produced.

**iSimplePIR incremental benchmarks are at 1% mutation fraction.** The paper benchmarks 1% mutation of a 1 GB database. Hot-state mutation fractions may differ; for a block that changes 10% of the hot state, the incremental cost would be approximately 10× higher (scaling with mutation fraction, not database size). The relationship between block-level mutation fraction and hot-state update cost requires empirical characterization.

**VIA update model interpretation.** VIA's "Offline Comp." time (Table 1, page 18) is interpreted here as a preprocessing/rebuild cost analogous to Respire's rebuild time. The VIA paper does not explicitly frame this as an update cost or discuss hot-state applicability. This interpretation is supported by the structure of Table 1 (offline computation appears as a separate column from online computation) but is an inference, not a direct paper claim.

**Scope: single-server, static-snapshot PIR only.** This comparison does not cover multi-server PIR (which achieves information-theoretic security at lower computational cost but requires non-colluding servers), streaming PIR, or PIR schemes designed for append-only rather than fully mutable databases.

**The full-rebuild classification for Pirouette and OnionPIRv2 is an architectural inference.** Pirouette and OnionPIRv2 have not been analyzed for update behavior by their authors. The full-rebuild classification is based on architectural analysis of their constructions. OnionPIRv2's DB-independent preprocessing implies near-zero preprocessing rebuild overhead, but this has not been empirically confirmed.

**Ethereum hot-state applicability.** This comparison does not assess whether any scheme is suitable for Ethereum hot-state deployment. That determination requires matching the actual hot-state database structure (account trie structure, record access patterns, update frequency) to each scheme's operational model — an analysis outside the scope of this document.

---

---

## Per-Scheme Performance Scaling

For detailed per-scheme breakdowns including all entry sizes and all experimental sources, see the individual figures below. Each figure shows one scheme's primary variant, with separate series for each entry size (where multiple sizes were benchmarked) and separate markers/linestyles for data from different tables or experimental setups within the same paper.

The cross-scheme comparison figures earlier in this document show only a single entry size per scheme (the one with the most data points at hot-state-relevant DB sizes). These per-scheme figures bypass that selection heuristic and show the full data picture for each scheme.

### SealPIR

SealPIR's d=2 primary variant has benchmarks from two sources: MulPIR Table 3 (Intel Xeon E5-2695) at approximately 70-280 MB, and SealPIR Figure 9 (Intel Xeon E5-2667) at approximately 18-270 MB. These are different hardware platforms and should not be connected as a single scaling line. The figure below shows each experimental source as a separate series.

![SealPIR performance scaling — all entry sizes and sources](../figures/static/per_scheme_sealpir_light.png)

### Spiral

Spiral's base variant has three data points at 268 MB (256B entries), 1.6 GB (100 KB entries), and 7.9 GB (30 KB entries) — all from the same hardware and paper (Table 2). Entry sizes vary substantially across DB sizes, reflecting the paper's benchmark design rather than a controlled entry-size comparison.

![Spiral performance scaling — all entry sizes](../figures/static/per_scheme_spiral_light.png)

### OnionPIR

OnionPIR's stateless variant uses 30-byte entries exclusively, with four data points from Table 3 spanning approximately 2 MB to 500 MB. The dramatic server time scaling (24.9 s to 6,416 s) is characteristic of the stateless architecture paying full query-time computation cost.

![OnionPIR performance scaling — stateless variant](../figures/static/per_scheme_onionpir_light.png)

### MulPIR

MulPIR's primary benchmark is a single 75.5 MB database (288B entries) from Table 3. The 4 GB benchmark from Table 4 uses 40 KB entries and is not the primary variant (d=2/d=3 base). The per-scheme figure shows the d=2 base variant data available in the benchmarks.

![MulPIR performance scaling — d=2 base variant](../figures/static/per_scheme_mulpir_light.png)

### Respire

Respire's base variant has three data points at 250 MB, 1 GB, and 8 GB — all with 256B entries from the same hardware and Table 1. Server time scales nearly linearly (1.26 s to 20.84 s). Communication costs are notably stable across DB sizes (constant response size of 2 KB; query size grows with DB size).

![Respire performance scaling — base single-query variant](../figures/static/per_scheme_respire_light.png)

### YPIR

YPIR's base variant has three data points at 1 GB, 8 GB, and 32 GB — all with single-bit records from the same hardware and Table 2 (Amazon EC2 r6i.16xlarge). Server time and throughput scale favorably with database size (7.8 GB/s to 12.1 GB/s). The single-bit entry size limits direct comparison with 256-byte hot-state benchmarks. Preprocessing throughput (39–48 MB/s) supports derivation of approximate full-rebuild times.

![YPIR performance scaling — base single-bit variant](../figures/static/per_scheme_ypir_light.png)

### OnionPIRv2

OnionPIRv2's n=2048 variant reports throughput (not per-query latency), so the server time subplot is empty. Communication costs are shown for n=2048 at 0.9 GB (3.75 KB entries) and 7.5 GB (3.75 KB entries). The n=4096 variant uses 22.5 KB entries but is not the primary variant.

![OnionPIRv2 performance scaling — n=2048 variant (throughput-only, no server time)](../figures/static/per_scheme_onionpirv2_light.png)

### Pirouette

Pirouette's base variant has three data points at 244 MB, 977 MB, and 7.8 GB — all with 256B entries from Table 7 (single-threaded). Server time scales moderately (19 s to 60 s). The 36-byte query size is constant across all DB sizes, reflecting the scheme's design goal of minimizing per-query upload.

![Pirouette performance scaling — base single-threaded variant](../figures/static/per_scheme_pirouette_light.png)

### NPIR

NPIR's base variant has benchmark data at multiple DB sizes (1 GB to 32 GB) and multiple entry sizes (2 KB, 32 KB, 128 KB) from different tables. Each entry size appears as a separate series in the figure below. Note that NPIR's benchmarks are at large entry sizes (2-128 KB), far from the 256B hot-state target. Server time depends significantly on entry size.

![NPIR performance scaling — base variant, all entry sizes](../figures/static/per_scheme_npir_light.png)

### VIA

VIA's no-offline primary variant has three data points at 1 GB, 4 GB, and 32 GB — all with single-bit records from the same hardware and Table 1 (AMD Ryzen 9 9950X). Online computation throughput scales with database size (2.26 GB/s to 3.11 GB/s). Offline computation time (1.06 s to 33.34 s) is shown separately as the preprocessing cost. The VIA-C variant (with 14.8 MB offline hint) has lower query sizes (0.568 KB) but higher offline computation (2.09 s at 1 GB); it is shown as a secondary series in the per-scheme figure.

![VIA performance scaling — no-offline primary variant and VIA-C secondary](../figures/static/per_scheme_via_light.png)

### iSimplePIR

iSimplePIR's entry-level-row primary variant is benchmarked for a 1 GB database with 1% mutation fraction. The per-scheme figure shows the incremental update benchmarks from Table 2 (all four variants: entry-level and row-level × row-major and col-major). Online performance (inherited from SimplePIR, ~95 ms server time) is shown separately from incremental offline computation (0.77–172 s depending on variant).

![iSimplePIR performance scaling — incremental update benchmarks, all variants](../figures/static/per_scheme_isimplepir_light.png)

---

## Additional Figures

The full set of figures is available in the `../figures/static/` directory. This includes:
- Per-scheme scaling figures: `per_scheme_{scheme}_light.png` for all 11 schemes (sealpir, spiral, onionpir, mulpir, respire, ypir, onionpirv2, pirouette, npir, via, isimplepir)
- Per-scheme profile plots: `profile_{scheme}_light.png` for all 11 schemes
- PDF versions of all figures for print-quality reproduction
- Scaling and bar chart variants showing additional data cuts
- The profiles_overview figure (`profiles_overview_light.png`) shows all 11 schemes in a 3×4 grid (one panel unused) for rapid comparison

Per-scheme deep dives — including individual performance profiles, cryptographic construction details, and hot-state update mechanism analysis — are in the [companion profiles document](hot-state-pir-scheme-profiles.md).
