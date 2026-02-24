# VIA Extraction Notes

**Paper:** VIA (2025-2074.pdf)
**Authors:** Chenyang Liu, Xukun Wang, Zhifang Zhang (AMSS, Chinese Academy of Sciences)
**Key table:** Table 1 (page 18) — verified via pdfplumber extract_text()

## Two-Variant Architecture (Critical)

VIA has two distinct variants with fundamentally different communication profiles:

| Metric | VIA (no-offline) | VIA-C (with-offline) |
|--------|------------------|----------------------|
| Offline Comm | 0 MB | 14.8 MB (fixed) |
| Query Size (1 GB) | 473.1 KB | 0.568 KB |
| Response Size | 15.5 KB | 1.439 KB |
| Online Comp (1 GB) | 0.442 s | 0.83 s |
| Offline Comp (1 GB) | 1.06 s | 2.09 s |

**VIA (no-offline)** achieves O(log N) online communication complexity at the cost of larger queries (473 KB). **VIA-C** trades a one-time 14.8 MB offline download for dramatically smaller queries (0.568 KB). Do NOT conflate these variants — they have completely different communication profiles.

In benchmarks.csv, `variant="no-offline"` and `variant="with-offline"` are used to separate them.

## Offline Computation as Preprocessing/Rebuild Cost

VIA's "Offline Comp." in Table 1 represents the **server-side preprocessing time** (analogous to Respire's rebuild time of 16.8 s for 256 MB). This is the cost of preparing the database for queries.

Key finding: **VIA at 1 GB has offline computation of only 1.06 seconds** — this is below the Ethereum 12-second block time threshold. If VIA's preprocessing time is treated as its update/rebuild cost, then VIA is the only scheme in this analysis that falls into the LOW update-cost tier at 1 GB.

**Classification note:** The VIA paper does not explicitly discuss database updates. We classify VIA as "full-rebuild" based on the standard assumption that preprocessing is database-content-dependent. If VIA's offline computation is query-parameter-dependent (not database-content-dependent), then VIA would be "DB-independent preprocessing" like OnionPIRv2. This requires reading VIA Section 3 construction details (pages 8-11) to determine definitively.

## VIA-C Offline Hint: Fixed Size Regardless of DB Size

VIA-C's offline hint is fixed at 14.8 MB regardless of database size (1 GB, 4 GB, and 32 GB all show 14.8 MB). This is in contrast to SimplePIR's hint which scales linearly with database size (121 MB at 1 GB, 362 MB at 8 GB, 724 MB at 32 GB). The fixed size suggests VIA-C's hint encodes query-parameter information rather than database content.

## Entry Size Limitation

Like YPIR, VIA's primary benchmarks (Table 1) are for **single-bit record retrieval**. The `db_entry_size` column is marked "1 bit" for all rows. All normalized comparison rows targeting 256-byte entries will have `size_mismatch=True`.

## VIA's Hot-State Relevance

1. **Update cost tier:** VIA at 1 GB offline computation = 1.06 s → **LOW tier** (below 12 s Ethereum block time). This is the most competitive update cost in the entire analysis.
2. **No offline hint (VIA variant):** No client hint re-download needed after database updates.
3. **Entry size mismatch:** Primary benchmarks are single-bit; hot-state targets 32–256 byte entries. Actual performance at hot-state entry sizes unknown.

## Comparison with YPIR (VIA's Own Table)

The VIA paper includes YPIR in its Table 1, benchmarked on VIA's hardware (AMD Ryzen 9 9950X). The YPIR numbers in VIA Table 1 differ from YPIR's own paper (Amazon EC2 r6i.16xlarge) because they use different hardware. For YPIR's authoritative numbers, use the YPIR paper's Table 2. The VIA paper's YPIR numbers are useful only for direct hardware-controlled comparison with VIA.

## Hardware

AMD Ryzen 9 9950X, 128 GB RAM, Ubuntu 22.04, clang 19.1.7, single-threaded execution. Note: different CPU architecture from most schemes (AMD vs Intel), which affects throughput comparisons.

## Provenance

All benchmark data extracted from Table 1, page 18 of 2025-2074.pdf using pdfplumber extract_text(). All rows marked `approximated=False` (direct table extraction, no derivation required).
