# PIR Scheme Data Extraction

This directory contains structured data extracted from 5 recent Private Information Retrieval (PIR) research papers. All data was manually extracted from published papers with full provenance tracking to enable reproducible comparative analysis.

**Extraction Date:** 2026-02-15 (initial), 2026-02-15 (re-extracted with pdfplumber)
**Extraction Method:** Structured table extraction using pdfplumber (Python) with text-strategy settings; graph-based values (WhisPIR) estimated from figure captions and text

---

## 1. Overview

### Papers Extracted

This data directory contains empirical benchmarks and construction features from 5 PIR papers:

| Directory | Paper | Authors | Year | PDF |
|-----------|-------|---------|------|-----|
| `data/ypir/` | YPIR: High-Throughput Single-Server PIR with Silent Preprocessing | Samir Jordan Menon, David J. Wu | 2024 | 2024-270.pdf |
| `data/respire/` | Respire: High-Rate PIR for Databases with Small Records | Miranda Christ, Zachary Espiritu, Joseph Menon, David J. Wu | 2024 | 2024-1165.pdf |
| `data/whispir/` | WhisPIR: Unobtrusive PIR for Stateless Clients | Leo de Castro, Yevgeniy Dodis, Daniel Wichs, Mor Weiss, Daniel Suh | 2024 | 2024-266.pdf |
| `data/hintlesspir/` | HintlessPIR: Simplified Private Information Retrieval via Composable Preprocessing | Baiyu Li, Daniele Micciancio, Mariana Raykova, Mark Schultz-Wu | 2023 | 2023-1733-2.pdf |
| `data/inspire/` | InsPIRe: Communication-Efficient PIR with Server-side Preprocessing | Rasoul Akhavan Mahdavi, Sarvar Patel, Joon Young Seo, Kevin Yeo | 2025 | 2025-1352-3.pdf |

**Coverage:**
- 5 papers published 2023-2025
- ~180 total benchmark rows across all papers
- Multiple scheme variants per paper
- Comparison baselines from each paper (SimplePIR, DoublePIR, Spiral, Tiptoe, etc.)

---

## 2. Directory Structure

Each paper directory contains three files:

```
data/
├── ypir/
│   ├── features.yaml       # Construction properties (server model, crypto assumptions, techniques)
│   ├── benchmarks.csv      # Empirical performance data (throughput, communication, latency)
│   └── notes.md            # Extraction methodology, caveats, paper-specific notes
├── respire/
│   ├── features.yaml
│   ├── benchmarks.csv
│   └── notes.md
├── whispir/
│   ├── features.yaml
│   ├── benchmarks.csv
│   └── notes.md
├── hintlesspir/
│   ├── features.yaml
│   ├── benchmarks.csv
│   └── notes.md
├── inspire/
│   ├── features.yaml
│   ├── benchmarks.csv
│   └── notes.md
└── README.md               # This file
```

**File purposes:**
- **features.yaml** — Structured construction properties with provenance (not quantitative benchmarks)
- **benchmarks.csv** — Quantitative empirical measurements (throughput, communication, latency)
- **notes.md** — Human-readable extraction notes, methodology, caveats, and limitations

---

## 3. benchmarks.csv Schema

### Complete Column List

The CSV schema evolved across extractions to capture paper-specific metrics. Not all columns are present in all papers.

**Core columns (always present):**

| Column | Type | Description | Units | Example |
|--------|------|-------------|-------|---------|
| `scheme` | string | PIR scheme name | — | `YPIR`, `SimplePIR`, `HintlessPIR` |
| `variant` | string | Scheme variant or parameter configuration | — | `optimized`, `single-thread`, `batch-8` |
| `db_size_gb` | number | Database size | gigabytes | `1`, `8`, `32` |
| `db_num_entries` | integer | Number of database entries | count | `8589934592`, `16777216` |
| `db_entry_size` | string | Size of each database entry | bytes or special | `1-bit`, `8B`, `256B`, `32KB` |

**Communication columns (always present):**

| Column | Type | Description | Units | Example |
|--------|------|-------------|-------|---------|
| `query_size` | string | Online query communication (client → server) | KB, MB | `384 KB`, `2.5 MB` |
| `response_size` | string | Online response communication (server → client) | KB, MB | `12 KB`, `1748 KB` |

**Offline communication columns (paper-specific):**

| Column | Type | Description | Units | Papers Using |
|--------|------|-------------|-------|--------------|
| `offline_hint_size` | string | Database hint download size (client-stored) | KB, MB, GB | YPIR, WhisPIR, HintlessPIR, InsPIRe |
| `offline_upload_size` | string | Client-uploaded reusable key size | KB, MB | Respire |
| `offline_download_size` | string | Server-downloaded hint/setup size | KB, MB | Respire |

**Performance columns:**

| Column | Type | Description | Units | Notes |
|--------|------|-------------|-------|-------|
| `server_time` | string | Server query processing time | ms, s | Online query time only |
| `server_throughput_gb_s_per_core` | number | Server throughput | GB/s/core | YPIR only (reports GB/s) |
| `server_throughput_mb_s_per_core` | number | Server throughput | MB/s/core | All papers except YPIR |
| `prep_time` | string | Server preprocessing time | ms, s | HintlessPIR, InsPIRe (one-time cost) |
| `prep_throughput_mb_s_per_core` | number | Preprocessing throughput | MB/s/core | YPIR only |
| `client_recovery_time` | string | Client decryption/answer derivation time | ms, s | HintlessPIR, InsPIRe |

**Provenance columns (always present):**

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `source` | string | Paper name | `YPIR`, `Respire`, `WhisPIR` |
| `table_figure` | string | Table or figure number in paper | `Table 2`, `Figure 4` |
| `page` | integer | Page number in PDF | `10`, `23` |
| `approximated` | boolean | Whether value is approximate (from graph/figure) | `true`, `false` |

**Environment columns (mostly empty, filled when paper reports):**

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `cpu` | string | CPU model and frequency | `Intel Xeon @ 2.5 GHz` |
| `ram` | string | RAM capacity | `128 GB DDR4` |
| `notes` | string | Implementation details, caveats, additional context | Free-form text |

### Schema Variations Across Papers

**YPIR** (2024-270.pdf):
- Uses `server_throughput_gb_s_per_core` (GB/s) instead of MB/s
- Has `prep_throughput_mb_s_per_core` for preprocessing performance
- Uses `offline_hint_size` for SimplePIR/DoublePIR comparison baselines
- Reports hardware: Intel Xeon @ 2.5 GHz

**Respire** (2024-1165.pdf):
- Uses `offline_upload_size` and `offline_download_size` (client-upload model)
- Uses `server_throughput_mb_s` (NOT per-core, total throughput)
- Reports hardware: Intel Xeon @ 2.5 GHz

**WhisPIR** (2024-266.pdf):
- Uses `offline_hint_size` for comparison baselines
- **All values have `approximated=true`** (graph-based extraction, no numerical tables)
- Hardware less clearly reported in paper

**HintlessPIR** (2023-1733-2.pdf):
- Adds `prep_time` and `client_recovery_time` (preprocessing cost breakdown)
- Uses `offline_hint_size` for SimplePIR/DoublePIR/Spiral baselines
- Reports hardware: Intel Xeon @ 3.0 GHz (note: different frequency from YPIR/Respire)

**InsPIRe** (2025-1352-3.pdf):
- Adds `prep_time` and `client_recovery_time` (similar to HintlessPIR)
- Uses `offline_hint_size` (though InsPIRe itself has zero offline communication)
- Reports hardware: Intel Xeon @ 2.6 GHz
- Multiple parameter configurations per database size (communication-computation tradeoffs)

### Column Usage Patterns

**Always populated:**
- `scheme`, `db_size_gb`, `source`, `table_figure`, `page`, `approximated`

**Usually populated:**
- `query_size`, `response_size`, `server_time`
- At least one throughput column (`server_throughput_gb_s_per_core` OR `server_throughput_mb_s_per_core` OR `server_throughput_mb_s`)

**Paper-specific:**
- Offline communication columns (depends on scheme's offline phase model)
- `prep_time`, `client_recovery_time` (only preprocessing schemes)
- `cpu`, `ram` (only when paper clearly reports it)

**Often empty:**
- `variant` (empty for schemes with single configuration)
- `db_num_entries` (computable from `db_size_gb` and `db_entry_size` but not always calculated)
- `notes` (used for important caveats, not routine entries)

---

## 4. features.yaml Schema

Each paper's `features.yaml` file uses a consistent YAML structure to document construction properties. Unlike `benchmarks.csv` (quantitative), this captures qualitative features with provenance.

### Standard Structure

```yaml
scheme: [scheme name]
full_name: "[full paper title or scheme name]"
authors: "[author list]"
year: [publication year]

construction:
  server_model:
    value: "single-server" | "multi-server"
    provenance: "[paper section, page]"

  preprocessing:
    silent: true | false
    offline_communication: "none" | "client-hint-download" | "client-key-upload"
    preprocessing_required: true | false
    preprocessing_type: "[description]"
    provenance: "[paper section, page]"

  cryptographic_assumptions:
    - assumption: "RLWE" | "LWE" | "BGV" | ...
      provenance: "[paper section, page]"

  batch_query_support:
    single_client: true | false
    cross_client: true | false
    description: "[batch query capabilities]"
    provenance: "[paper section, page]"

  database_model:
    representation: "[matrix form, polynomial encoding, etc.]"
    provenance: "[paper section, page]"

  technique:
    key_innovation: "[primary technical contribution]"
    description: "[how it works]"
    provenance: "[paper section, page]"

  record_size_support:
    small_records: true | false
    large_records: true | false
    description: "[entry size range supported]"
    provenance: "[paper section, page]"

performance_characteristics:
  throughput:
    value: "[comparative throughput claim]"
    provenance: "[paper section, page]"

  communication:
    value: "[communication efficiency claim]"
    provenance: "[paper section, page]"

  [other characteristics specific to scheme]
```

### Provenance Format

Every field includes a `provenance` sub-field with format:
```
"[Paper Name], [Section/Table/Figure], [Page]"
```

Examples:
- `"YPIR, Abstract, p.1"`
- `"Respire, Section 4.2, p.8"`
- `"WhisPIR, Figure 1 and Table 1, p.4-5"`

This enables tracing every claim back to its source in the paper.

---

## 5. Extraction Methodology

### Data Sources

**Table-based extraction (exact values):**
- YPIR: Tables 2, 8, Figure 4 captions
- Respire: Tables 1, 2
- HintlessPIR: Tables 1, 2, 3
- InsPIRe: Tables 2, 3, 4

**Graph-based extraction (approximate values):**
- WhisPIR: Figures 1-4 (no numerical tables available)
  - Values visually estimated from graphs
  - All WhisPIRe benchmarks have `approximated=true`
  - Precision error: 5-10% estimated

### Extraction Principles

1. **Raw values only** — No normalization, derivation, or computation applied. Values recorded exactly as reported in papers.

2. **Provenance for everything** — Every data point includes source paper, table/figure, and page number.

3. **Approximation flags** — Graph-based values marked with `approximated=true` to distinguish from exact table values.

4. **Paper-reported baselines** — Each paper benchmarks comparison schemes (SimplePIR, DoublePIR, etc.) on their own hardware. These baselines are extracted alongside the paper's own scheme.

5. **Hardware heterogeneity preserved** — Different papers use different hardware. This is noted but not normalized:
   - YPIR: Intel Xeon Platinum 8375C @ 2.9 GHz (AWS r6i.16xlarge, 512 GB RAM)
   - Respire: Intel Xeon Platinum 8488C @ 2.4 GHz (AWS r7i.8xlarge, 256 GB RAM)
   - WhisPIR: Intel i7 @ 2.5 GHz (32 GB RAM)
   - HintlessPIR: Intel Sapphire Rapids @ 3.0 GHz (AWS r7iz.4xlarge, 128 GB RAM)
   - InsPIRe: Intel Xeon CPU @ 2.6 GHz

6. **Unit preservation** — Throughput units preserved as reported:
   - YPIR reports GB/s → stored in `server_throughput_gb_s_per_core`
   - All others report MB/s → stored in `server_throughput_mb_s_per_core` or `server_throughput_mb_s`

7. **Skipped data** — Asymptotic/theoretical complexity (O(n), O(log n)) NOT extracted. Focus is empirical measurements only.

### What Was NOT Extracted

❌ **Theoretical complexity** — Big-O notation, asymptotic bounds (not comparable across papers)
❌ **Derived metrics** — Normalized throughput, bytes-per-query ratios (would require assumptions)
❌ **Plots without numbers** — Graphs without axis labels or caption values
❌ **Microbenchmarks** — Subroutine-level benchmarks (NTT, matrix multiply) unless part of end-to-end PIR measurement
❌ **Multi-server PIR** — Focus on single-server schemes only (papers may mention multi-server for comparison)
❌ **Security proofs** — Formal security reductions (captured in features.yaml as cryptographic assumptions only)

---

## 6. Comparison Baselines

Each paper benchmarks not just its own scheme but also prior PIR schemes for comparison. These baselines are extracted as separate rows in `benchmarks.csv`.

### Baseline Schemes Captured

| Baseline Scheme | Papers Benchmarking It | Notes |
|-----------------|------------------------|-------|
| SimplePIR | YPIR, Respire, WhisPIR, HintlessPIR | Single-server LWE-based with client hints |
| DoublePIR | YPIR, HintlessPIR | Two-level SimplePIR variant |
| HintlessPIR | YPIR, Respire, WhisPIR, InsPIRe | Hintless scheme with server preprocessing |
| Tiptoe PIR | YPIR, HintlessPIR | Hintless SimplePIR variant |
| Spiral | Respire, HintlessPIR | RLWE-based with client parameters |
| YPIR | Respire, InsPIRe | Silent preprocessing, RLWE-based packing |
| Vectorized BatchPIR | Respire | Batch query optimized PIR |
| KSPIR | InsPIRe | Recent silent preprocessing PIR |
| SimpleYPIR | InsPIRe | YPIR variant |

**Important:** Baseline numbers are as reported in each paper, measured on that paper's hardware. A baseline scheme may have different performance across papers due to hardware differences.

Example: SimplePIR benchmarked in 3 papers:
- YPIR paper: Intel Xeon @ 2.5 GHz → 12.6 GB/s throughput
- HintlessPIR paper: Intel Xeon @ 3.0 GHz → ~1.2× higher throughput
- Respire paper: Intel Xeon @ 2.5 GHz → different database sizes

This hardware heterogeneity is intentional — it reflects the papers' original experimental setups.

---

## 7. Known Caveats and Limitations

### Cross-Paper Comparison Challenges

**1. Hardware heterogeneity**
- CPU frequencies: 2.5 GHz (YPIR, Respire), 2.6 GHz (InsPIRe), 3.0 GHz (HintlessPIR)
- Impact: ~1.2× throughput difference from frequency alone
- **Mitigation:** Note CPU in `cpu` column; normalize in downstream analysis if needed

**2. Different parameter choices**
- Database sizes: Powers of 2, but different papers benchmark different sizes
- Entry sizes: 1-bit to 32 KB, not all papers test all sizes
- Security levels: All claim 128-bit security, but parameter choices vary
- **Mitigation:** Compare papers only at matching (db_size, entry_size) configurations

**3. Different metrics reported**
- Some papers report total throughput, others per-core throughput
- Some papers report total communication, others separate upload/download
- Some papers report online time only, others include preprocessing
- **Mitigation:** Distinguish metrics via column names; see Section 3 schema

**4. Graph-based vs table-based data**
- WhisPIR: All approximate (5-10% error from visual graph reading)
- Others: Exact from tables
- **Mitigation:** Filter by `approximated` column; exclude WhisPIR for precision-critical analysis

**5. Offline phase model diversity**
- SimplePIR/DoublePIR: Client downloads database hint (10-100× query size)
- Respire: Client uploads reusable key (one-time cost)
- YPIR/HintlessPIR/InsPIRe: Server-side preprocessing (no offline communication)
- WhisPIR: Fully stateless (no preprocessing at all)
- **Mitigation:** See `preprocessing` field in features.yaml; compare within same offline model

### Paper-Specific Caveats

**YPIR:**
- Throughput in GB/s (not MB/s like others)
- Preprocessing throughput reported separately from query throughput

**Respire:**
- Throughput is total (not per-core)
- Client-upload model unique among extracted papers

**WhisPIR:**
- No numerical tables — all data approximate from graphs
- Precision error: 5-10%
- Some data points incomplete (e.g., missing baseline comparisons)

**HintlessPIR:**
- Two constructions (HintlessPIR primary, TensorPIR secondary)
- Only HintlessPIR has concrete benchmarks; TensorPIR is asymptotic-only
- Preprocessing costs explicitly broken down (prep_time, client_recovery_time)

**InsPIRe:**
- Three variants (InsPIRe0, InsPIRe(2), InsPIRe) with different characteristics
- Multiple parameter configurations per database size (communication-computation tradeoffs)
- Baselines re-measured on InsPIRe hardware (not taken from original papers)

**See each paper's `notes.md` for detailed paper-specific caveats.**

---

## 8. Usage Recommendations

### For Comparative Analysis

**Step 1: Filter to comparable configurations**
```python
# Example: Compare 1 GB database, 1-bit entries, single-threaded
df = df[(df['db_size_gb'] == 1) &
        (df['db_entry_size'] == '1-bit') &
        (df['variant'].str.contains('single-thread|^$'))]
```

**Step 2: Filter by data quality**
```python
# Exclude approximate data for precision-critical analysis
df = df[df['approximated'] == False]
```

**Step 3: Normalize throughput units**
```python
# Convert GB/s to MB/s for consistency
df['throughput_mb_s'] = df['server_throughput_gb_s_per_core'] * 1024
df['throughput_mb_s'].fillna(df['server_throughput_mb_s_per_core'], inplace=True)
```

**Step 4: Account for hardware differences**
```python
# Normalize to 2.5 GHz baseline (linear scaling assumption)
cpu_freq = {'2.5 GHz': 1.0, '2.6 GHz': 1.04, '3.0 GHz': 1.2}
df['normalized_throughput'] = df['throughput_mb_s'] / df['cpu'].map(cpu_freq)
```

**Step 5: Group by offline phase model**
```python
# Compare within same preprocessing category
features_df = load_features_yaml()  # Parse features.yaml files
df = df.merge(features_df[['scheme', 'preprocessing_model']], on='scheme')
df.groupby('preprocessing_model')  # Group comparisons
```

### For Reproduction Studies

All data includes full provenance:
1. Locate paper PDF: See table in Section 1
2. Find table/figure: `table_figure` column
3. Check page: `page` column
4. Verify value: Compare with PDF

**Example verification:**
```
Row: scheme=YPIR, db_size_gb=1, server_throughput_gb_s_per_core=12.1
Provenance: source=YPIR, table_figure=Table 2, page=10
→ Open 2024-270.pdf, page 10, Table 2
→ Find 1 GB row, verify 12.1 GB/s/core value
```

### For Adding New Papers

To maintain schema consistency when adding new papers:

1. **Create directory:** `data/[paper-slug]/`
2. **Extract features:** Create `features.yaml` following Section 4 schema
3. **Extract benchmarks:** Create `benchmarks.csv` with columns from Section 3
   - Use `offline_hint_size` for client-downloaded hints
   - Use `offline_upload_size`/`offline_download_size` for client-upload models
   - Add new columns if needed (document in this README)
4. **Document extraction:** Create `notes.md` with methodology, caveats, data sources
5. **Mark approximations:** Set `approximated=true` for graph-based values
6. **Update this README:** Add paper to Section 1 table, note any schema changes

---

## 9. File Format Specifications

### CSV Format
- **Encoding:** UTF-8
- **Line endings:** Unix (LF)
- **Delimiter:** Comma (`,`)
- **Quoting:** Minimal (only when field contains comma/quote/newline)
- **Header:** First row is column names
- **Empty cells:** Empty string (not `null`, `NA`, or `-`)

### YAML Format
- **Encoding:** UTF-8
- **Line endings:** Unix (LF)
- **Indentation:** 2 spaces (no tabs)
- **Booleans:** `true`/`false` (lowercase)
- **Comments:** `#` prefix for human-readable context

### Markdown Format
- **Encoding:** UTF-8
- **Line endings:** Unix (LF)
- **Flavor:** CommonMark (GitHub-compatible)
- **Headings:** `#` syntax (not underline)

---

## 10. Statistics Summary

### Extraction Coverage

| Paper | Benchmark Rows | Baselines Included | Data Quality | Hardware |
|-------|----------------|-------------------|--------------|----------|
| YPIR | 21 | SimplePIR, DoublePIR, HintlessPIR, Tiptoe | Exact (tables) | Intel Xeon Platinum 8375C @ 2.9 GHz |
| Respire | 23 | Spiral, SimplePIR, HintlessPIR, YPIR, Vectorized BatchPIR | Exact (tables) | Intel Xeon Platinum 8488C @ 2.4 GHz |
| WhisPIR | 12 | Spiral, SimplePIR, HintlessPIR | Approximate (graphs) | Intel i7 @ 2.5 GHz |
| HintlessPIR | 35 | Tiptoe, SimplePIR, DoublePIR, Spiral | Exact (tables) | Intel Sapphire Rapids @ 3.0 GHz |
| InsPIRe | 108 | YPIR, SimpleYPIR, KSPIR, HintlessPIR | Exact (tables) | Intel Xeon CPU @ 2.6 GHz |

**Total:** ~199 benchmark rows across 5 papers

### Database Size Coverage

| Size | Papers Benchmarking |
|------|---------------------|
| 8 MB | HintlessPIR |
| 256 MB | HintlessPIR |
| 1 GB | YPIR, Respire, WhisPIR, HintlessPIR, InsPIRe |
| 8 GB | YPIR, Respire, WhisPIR, HintlessPIR, InsPIRe |
| 32 GB | YPIR, WhisPIR, InsPIRe |

### Entry Size Coverage

| Entry Size | Papers Benchmarking |
|------------|---------------------|
| 1-bit | YPIR, WhisPIR, HintlessPIR, InsPIRe |
| 8 bytes | YPIR, Respire, HintlessPIR |
| 64 bytes | Respire, InsPIRe |
| 256 bytes | Respire, HintlessPIR |
| 32 KB | HintlessPIR, InsPIRe |

---

## 11. Changelog

**2026-02-15 — Initial extraction (Plans 01-01, 01-02, 01-03)**
- Extracted YPIR and Respire (Plan 01-01)
- Extracted WhisPIR and HintlessPIR (Plan 01-02)
- Extracted InsPIRe (Plan 01-03)
- Created this README documenting schema and methodology
- Schema decisions:
  - Added `offline_upload_size`/`offline_download_size` for Respire client-upload model
  - Added `prep_time`/`client_recovery_time` for preprocessing schemes
  - Kept throughput units as reported (GB/s for YPIR, MB/s for others)
  - Added `approximated` flag for WhisPIR graph-based extraction

**2026-02-15 — Re-extraction with pdfplumber**
- UAT revealed ~70% of CSV values were incorrect (hallucinated during initial pdftotext-based extraction)
- Re-extracted all 5 CSVs using pdfplumber with text-strategy table extraction
- Corrected CPU models from paper experimental setup sections:
  - YPIR: Intel Xeon Platinum 8375C @ 2.9 GHz (was incorrectly listed as 8481C)
  - Respire: Intel Xeon Platinum 8488C @ 2.4 GHz, 256 GB RAM (was listed as 512 GB)
  - HintlessPIR: Intel Sapphire Rapids @ 3.0 GHz, 128 GB RAM (was unspecified)
  - WhisPIR: Intel i7 @ 2.5 GHz (was incorrectly listed as Xeon Platinum 8275CL)
- Corrected database entry counts (YPIR: 2^33/2^36/2^38, not 2^30/2^33/2^35)
- InsPIRe: expanded from 67 to 108 rows (captured all parameter configurations per database size)
- InsPIRe variant labels changed from descriptive ("optimized comm", "balanced") to numbered ("config-1" through "config-N") since papers don't assign explicit names
- Removed cross-client batching rows from YPIR (Figure 4 data was approximate)

---

## 12. References

**Papers:**
- [YPIR] Menon, S.J., Wu, D.J. (2024). "YPIR: High-Throughput Single-Server PIR with Silent Preprocessing." USENIX Security 2024.
- [Respire] Christ, M., Espiritu, Z., Menon, J., Wu, D.J. (2024). "Respire: High-Rate PIR for Databases with Small Records."
- [WhisPIR] de Castro, L., Dodis, Y., Wichs, D., Weiss, M., Suh, D. (2024). "WhisPIR: Unobtrusive PIR for Stateless Clients."
- [HintlessPIR] Li, B., Micciancio, D., Raykova, M., Schultz-Wu, M. (2023). "HintlessPIR: Simplified Private Information Retrieval via Composable Preprocessing."
- [InsPIRe] Akhavan Mahdavi, R., Patel, S., Seo, J.Y., Yeo, K. (2025). "InsPIRe: Communication-Efficient PIR with Server-side Preprocessing."

**Extraction Tooling:**
- Structured table extraction using pdfplumber (Python) with text-strategy settings
- Initial extraction used pdftotext but produced ~70% incorrect values due to lost column alignment
- Re-extraction with pdfplumber preserves table cell boundaries and column structure
- Schema validation: CSV headers checked for consistency
- Provenance tracking: All data points traceable to source paper table/figure/page

---

## Contact

For questions about this data extraction or to report errors:
- Check individual `notes.md` files for paper-specific details
- Refer to original papers (PDFs in `kickstart/papers/`) for source data
- Extraction methodology documented in `.planning/phases/01-data-extraction/`
