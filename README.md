# PIR Scheme Comparison

Single-server Private Information Retrieval (PIR) scheme analysis for Ethereum, comparing construction features, empirical benchmarks, and update overhead across two analysis tracks.

## Deliverables

| Document | Track | Description |
|----------|-------|-------------|
| [Hot-State PIR Comparison](hot-state-pir/docs/hot-state-pir-comparison.md) | Hot-State | Main comparison of 11 schemes for frequently-updated small databases |
| [Hot-State Scheme Profiles](hot-state-pir/docs/hot-state-pir-scheme-profiles.md) | Hot-State | Per-scheme deep-dive profiles with update overhead analysis |
| [High-Throughput PIR Comparison](high-throughput-pir/docs/pir-comparison.md) | High-Throughput | Main comparison of 5 schemes across large-database benchmarks |
| [High-Throughput Scheme Profiles](high-throughput-pir/docs/pir-scheme-profiles.md) | High-Throughput | Per-scheme profiles with scaling and Pareto analysis |

## Figure Previews

**Hot-State PIR — Overview of all 11 analyzed schemes:**

![Hot-state PIR scheme profiles overview](hot-state-pir/figures/static/profiles_overview_light.png)

**High-Throughput PIR — Scaling behavior across database sizes:**

![High-throughput PIR scaling (server time)](high-throughput-pir/figures/static/scaling_throughput_light.png)

## Repository Structure

```
pir-comparison/
├── hot-state-pir/
│   ├── data/          # Per-scheme YAML features + CSV benchmarks
│   ├── docs/          # Comparison document + scheme profiles
│   └── figures/
│       └── static/    # PNG and PDF figures (light theme)
└── high-throughput-pir/
    ├── data/          # Per-scheme YAML features + CSV benchmarks
    ├── docs/          # Comparison document + scheme profiles (MD + HTML)
    └── figures/
        ├── static/    # PNG and PDF figures (light theme)
        └── interactive/ # Interactive HTML figures (30 plots)
```

## Analysis Tracks

### Hot-State PIR

Analyzes 11 PIR schemes — SealPIR, MulPIR, Spiral, OnionPIR, OnionPIRv2, Respire, NPIR, Pirouette, YPIR, iSimplePIR, and VIA — targeting small, frequently-updated databases (up to 1 GB, entries of 32–256 bytes). The analysis focuses on update overhead relative to the Ethereum 12-second block time threshold and client-side communication costs. All schemes are evaluated for suitability in a stateless-client Ethereum access pattern.

### High-Throughput PIR

Analyzes 5 schemes — HintlessPIR, InSPIR, Respire, WhiSPIR, and YPIR — across large databases ranging from 1 GB to 128 GB with entry sizes from 1 bit to 32 KB. The analysis covers server computation time, total communication, and throughput under varied workloads, with Pareto frontier analysis for latency vs. communication tradeoffs.

## Data

The `data/` directory in each analysis track contains structured, reusable benchmark data:

- `features.yaml` — construction properties, update model, and metadata for each scheme
- `benchmarks.csv` — empirical timing and communication measurements from published papers
- `notes.md` — extraction notes and data quality observations
- `comparison/` — aggregated CSVs and markdown comparison tables across all schemes

## Attribution

Supported by an Ethereum Foundation grant.
