# Section 3 implementation checklist

**Revision:** November 26, 2026

## Implemented

- [x] Six-cell FIFO/Priority/TAS × CSMA/Scheduled topology.
- [x] Four traffic classes with locked payloads, rates, PCP mapping, and
  Definition-A/Definition-B deadline spectrum.
- [x] Exact raw-time tick and ScheduledDcf arithmetic.
- [x] One replication-global phase per tick period.
- [x] Persistent packet identity, source accounting, and explicit AP/switch
  domain boundaries.
- [x] Exhaustive generated-to-terminal ledger, including late termination.
- [x] Direction-specific 12 Mbps scheduled slots serviceable through N=80.
- [x] 25-level conditional-delay quantile contract in C++ and Python.
- [x] Strict Stage-2 exporter with Wilson upper bounds, separate tail flags,
  repetition/full-grid gates, and nonzero physical-drop ingestion.
- [x] Paired-seed bottleneck migration analysis.
- [x] Pinned Python dependency manifest.
- [x] Bit-identical Tier A (`[General]` 7-key `@statistic` whitelist, `packetNameFormat = "pkt"`, `interFrameGapInserter.duration = 0.96us`, guarded by `check_no_production_recording_overrides()`) + Tier B (`jemalloc 5.3.0-1` enforced via `--expected-jemalloc-sha256` and `validate_manifest_consistency()`) speedup (`2.257×` total / `2.372×` mean paired across 192 dry-run runs), `verify_equivalence.py` (with bidirectional `--allow-subset` & `--allow-intersection`), standalone `audit_campaign.py` (Phase 6a/6c + stage snapshots), unapplied Tier C archive (`docs/patches/speedup_bit_identical.patch`), split `DIGESTS.sha256` / `HOST_ARTIFACTS.sha256`, and pre-registered campaign plan (`docs/preregistration-campaign-v1.md`).

## Must pass before P3

- [x] Clean build and link under the pinned GCC 12.2 toolchain.
- [x] Full Python test suite.
- [x] C8 generation-timestamp, placement, runtime-GCL, domain, and conservation
  verification.
- [x] ScheduledDcf acceptance at 54/12 Mbps, especially N=80 at 12 Mbps.
- [x] Primary Definition-B miss-rate pilot; confirm or raise R=22 (confirmed R=22 at 6.25% relative error).
- [x] Complete 80-point full-factorial validation campaign (`10,560` strictly six-cell paired runs at uniform confirmatory $R=22$ across all `80/80` points, plus `23` post-hoc Cell 1 collapse seeds = `10,583` main-campaign runs across `42,332` series and `4,655,738,972` valid packets with zero missing/duplicate keys and zero conservation discrepancies, plus 3 isolated mechanism pilots; independent audit passed on `2,007/2,007` sampled `supp_maxr` runs).
- [x] Lookup export (`lookup_{summary,ecdf}.{csv,json}`, `lookup_replications.csv`) and paired bottleneck-migration audit (`bottleneck_migration.csv`, archived in `report/Project Validation/`).
- [ ] Digital-twin ingestion/replay test.

## Invariants checked by automation

- RNG 0 MAC, RNG 1 traffic/global phases, RNG 2 placement.
- Common 5 s warm-up and 100 ms horizon population.
- `generated_valid = delivered + queue + retry + other + late_termination`.
- `p_loss` excludes delivered lateness and late termination.
- TTL comparison is direct (`a > g + TTL`).
- Domain components are explicit, complete, nonnegative, and additive.
- Missing metrics are fatal; count metrics never include byte-sum siblings.
- p99 requires delivered pooled n≥10,000; p99.9 requires n≥100,000.
