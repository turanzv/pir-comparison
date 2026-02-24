# High-Throughput PIR Analysis

Comparative analysis of 5 single-server PIR schemes targeting large-database, high-throughput deployments.

## Scope

**Schemes analyzed:** HintlessPIR, InSPIR, Respire, WhiSPIR, YPIR

**Database sizes:** 1 GB to 128 GB

**Entry sizes:** 1-bit to 32 KB

Focus: server computation time, communication overhead, and throughput scaling across varied database sizes and entry types.

## Documents

| Document | Format | Description |
|----------|--------|-------------|
| [PIR Comparison](docs/pir-comparison.md) | Markdown | Main comparison with benchmark tables and scheme analysis |
| [PIR Comparison](docs/pir-comparison.html) | HTML | Same content with rendered interactive figures |
| [Scheme Profiles](docs/pir-scheme-profiles.md) | Markdown | Per-scheme deep-dive profiles |
| [Scheme Profiles](docs/pir-scheme-profiles.html) | HTML | Same content, rendered |

## Figures

Figures are organized by type in `figures/static/` (PNG and PDF) and `figures/interactive/` (HTML).

**Scaling plots** — server time, throughput, and communication across 1–128 GB:
- `scaling_server_*_light.png` — server time by entry size
- `scaling_throughput_*_light.png` — throughput by entry size
- `scaling_communication_*_light.png` — communication by entry size

**Bar charts** — scheme comparisons at fixed database sizes (1 GB, 8 GB, 32 GB):
- `bars_server_time_ms_*_light.png` — server time
- `bars_throughput_mb_s_*_light.png` — throughput
- `bars_communication_*_light.png` — communication cost

**Pareto frontier plots** — latency vs. communication tradeoffs:
- `pareto_latency_comm_*_light.png` — latency-communication Pareto
- `pareto_throughput_comm_*_light.png` — throughput-communication Pareto
- `pareto_throughput_latency_*_light.png` — throughput-latency Pareto

**Scheme profiles** — per-scheme summary cards:
- `profile_*_light.png` — individual scheme profiles

**Interactive figures** (`figures/interactive/`): 30 HTML plots covering scaling, bar charts, and Pareto frontiers. Open in any browser for interactive tooltips and zoom.

## Data

`data/` contains one directory per scheme plus an aggregated `comparison/` directory:

```
data/
├── hintlesspir/
│   ├── features.yaml    # Construction properties and metadata
│   ├── benchmarks.csv   # Empirical measurements from published papers
│   └── notes.md         # Extraction notes
├── inspire/
├── respire/
├── whispir/
├── ypir/
└── comparison/
    ├── comparison_table.csv     # Aggregated benchmark comparison
    ├── comparison_table.md      # Rendered markdown comparison table
    └── features_comparison.csv  # Feature comparison across schemes
```
