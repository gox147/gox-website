---
title: Latest Release
description: The current Gox release, v0.34.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.34.0** (2026-12-14). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **Website**: this page + the [changelog](/en/release/changelog) (the full newest-first table)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints the version, commit and build toolchain; attach these four lines when reporting bugs
:::

## The 30-second version

<div class="rel-table-wrap">

| What you care about | This release's answer |
| --- | --- |
| Is the upgrade worth it | `npm i -g @goxjs/goxjs@latest` — four consecutive startup batches (T3-5 batches 28–31): window-creation `InternAtom` pipelining **-40.6%**, lazy keymap another **-9.5%**; the VM integer-boxing cache widening gives hot counting loops **-3.2%**; three GPU fail-open holes plugged; zero changes to interfaces, scripts or GUI code |
| Language compliance | No new batch this release; test262 stays at v0.29.0's built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | T3-5, four batches: `InternAtom` pipelining (first-frame sync round-trips 4→3, that segment **-40.6%**) → lazy keymap (3→2 round-trips, **-9.5%**) → a ruler for the pre-first-frame segment (the 12.9ms was X first-connection jitter); T3-4: integer-boxing cache 256→65535 (hot counting loops **-3.2%**), the per-opcode cost table published for the first time (fib28 12.86M instructions / 7.9ns each) |
| Any traps | No breaking changes; the GPU side plugs "silent error swallowing on degraded paths" (placeholder identity / cross-command swallowing / suffixed CSV — three fail-open spots), i.e. robustness fixes; both bench gates pass on re-verification, and the fib28 regression signal was refuted as layout noise (archived) |

</div>

## Highlights {#rel-highlights}

### Startup performance, T3-5 batches 28–31: pipelining the window-creation path

Four consecutive batches compressing the window-creation path since v0.33.0:

- **Batch 28**: the two window-creation `InternAtom` round-trips are pipelined — first-frame synchronous round-trips 4→3, that segment **-40.6%** (12/15 runs);
- **Batch 29**: the keymap is made lazy — 3→2 round-trips, window-creation segment **-9.5%** (10/15 runs);
- **Batch 30**: a ruler for the pre-first-frame segment — the 12.9ms turned out to be X first-connection jitter; `"total"` is no longer an A/B metric;
- Post-merge cold-start reconciliation: first frame 11ms (n=12), consistent with the historical 8–11ms range — no regression.

### VM performance, T3-4: integer-boxing cache widened + per-opcode cost table

- **Batch 32**: the integer-boxing cache widens 256→65535 — hot counting loops **-3.2%** (10/10 runs);
- **Pre-batch-3**: the per-opcode cost table is published for the first time — fib28 **12.86M instructions / 7.9ns per instruction**;
- **Batch 33**: the superinstruction gate stands up (off by default) — later batches pass the gate before touching the dispatch path;
- Negative results archived: the post-merge fib28 +8.6% regression signal was **refuted** by the 2026-12-13 review batch (+1.23% main vs branch, n=12 alternation, outliers dropped — layout noise; allocs/B identical).

### GPU fixes (G-4 windows 18–21): three fail-open holes plugged

- **Window 18**: the placeholder-identity fail-open is plugged; double-gate regressions add S10 / S11;
- **Window 20**: the hardware-job cross-command code-swallowing fail-open is plugged + an S12 static guard;
- **Window 21**: the suffixed/CSV placeholder-identity fail-open is plugged + S13 regression and mutation self-test.
All three are robustness fixes for "degraded/error paths silently passing"; the audit trail lands in `docs/gpu-track-audit.md`.

### Measurement discipline

`fix(buildinfo)` separates bench artefacts from source changes — running a benchmark no longer dirties the next build; both 2026-12-14 reconciliation batches (0dc24df / daf1949) pass every gate: fib28 gox/goja 1.04x–1.07x (threshold 1.25), first frame 10ms (n=12).

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; the window pipelining / boxing cache / opcode cost table are all internal, with zero behaviour change on the main path |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.34.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
| Scaffolding | The `gox create` templates still declare `@goxjs/goxjs: latest` and follow the newest npm release |

## Upgrade

```bash
npm i -g @goxjs/goxjs@latest
gox version          # confirm version, commit and build toolchain
```

When reporting issues, attach the full four lines of `gox version` plus a minimal reproduction script.

## Where to next

- **Every version, one by one** → [Changelog](/en/release/changelog)
- **How the numbers are measured** → [Performance & compliance data](/guide/performance)
- **What does not work** → [Limits & common misconceptions](/components/limits)
