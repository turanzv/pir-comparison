# Hot-State PIR Analysis

Comparative analysis of 11 single-server PIR schemes targeting small, frequently-updated databases with a focus on Ethereum compatibility.

## Scope

**Schemes analyzed:** SealPIR, MulPIR, Spiral, OnionPIR, OnionPIRv2, Respire, NPIR, Pirouette, YPIR, iSimplePIR, VIA

**Database sizes:** Up to 1 GB (256 MB, 512 MB, 1 GB)

**Entry sizes:** 32–256 bytes

Focus: update overhead relative to the Ethereum 12-second block time threshold, client-side communication costs, and client-light deployability (no large offline hints required).

## Documents

| Document | Description |
|----------|-------------|
| [Hot-State PIR Comparison](docs/hot-state-pir-comparison.md) | Main comparison covering all 11 schemes with benchmark tables, update overhead analysis, and tradeoff profiles |
| [Hot-State Scheme Profiles](docs/hot-state-pir-scheme-profiles.md) | Per-scheme deep-dive profiles with construction details, benchmark data, and update model analysis |

## Figures

All figures are static PNG and PDF (no interactive HTML for this track). Figures are in `figures/static/`.

**Overview:**
- `profiles_overview_light.png` — side-by-side profile cards for all 11 schemes

**Scaling plots** — server time and communication across database sizes:
- `scaling_server_time_light.png` — server time scaling
- `scaling_communication_light.png` — communication cost scaling

**Bar charts** — scheme comparisons at fixed conditions:
- `bars_query_latency_1gb_light.png` — query latency at 1 GB
- `bars_comm_rate_256b_light.png` — communication rate at 256-byte entries
- `bars_preprocessing_time_light.png` — preprocessing/update time
- `bars_update_cost_scaling_light.png` — update cost across database sizes (log-log scale with 12 s Ethereum threshold)

**Per-scheme plots** — individual scheme analysis:
- `per_scheme_*_light.png` — scheme-level benchmark plots

**Profile cards** — per-scheme summary cards:
- `profile_*_light.png` — individual scheme profiles

## Data

`data/` contains one directory per scheme plus an aggregated `comparison/` directory:

```
data/
├── sealpir/
│   ├── features.yaml    # Construction properties, update model, metadata
│   ├── benchmarks.csv   # Empirical measurements from published papers
│   └── notes.md         # Extraction notes and data quality observations
├── mulpir/
├── spiral/
├── onionpir/
├── onionpirv2/
├── respire/
├── npir/
├── pirouette/
├── ypir/
├── isimplepir/
├── via/
└── comparison/
    ├── comparison_table.csv     # Aggregated benchmark comparison
    ├── comparison_table.md      # Rendered markdown comparison table
    └── features_comparison.csv  # Feature comparison across schemes
```

Note: Interactive HTML figures are not available for this analysis track. All visualizations are provided as static PNG and PDF files.
