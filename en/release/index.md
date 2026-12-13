---
title: Latest Release
description: The current Gox release, v0.33.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.33.0** (2026-12-13). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **This site**: this page + the [changelog](/en/release/changelog) (a full table, newest first)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints version, commit and build toolchain; paste those lines when reporting a bug
:::

## 30-second summary

<div class="rel-table-wrap">

| Question | Answer this time |
| --- | --- | 
| Worth upgrading? | `npm i -g @goxjs/goxjs@latest` — a batch of Worker/Realm runtime performance work: 16-Worker concurrent realm creation cut by **-41.6% (6.60→3.85ms)**, then another **-35% (5.2→3.1ms)**; no API, script or GUI code changes. Plus the GPU hardware-trust double gate landing as automated regression |
| Language compliance | No new batch this release; test262 stays at v0.29.0 levels — built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | T2-0a batch 2, two steps: a realm registry + parser fallback bridge cuts 16-Worker concurrent realm creation from 6.60ms to **3.85ms (-41.6%)**; the SetupGlobalsRealm write path plus TypedArray/DataView joining the realm cuts it again to **3.1ms (-35%)**. Main path behaviour unchanged |
| Anything tricky? | No breaking changes; the realm bridge is **internal infrastructure** (a 22-slot prototype registry + parser fallback bridge) with zero behaviour change on the main path; formal Worker concurrency still awaits sign-off and is not a public API |

</div>

## Highlights {#rel-highlights}

### Worker concurrency, batch 2: realm registry + parser bridge (T2-0a)

Building on v0.32.0's wording design and prototype, this batch cuts the real cost of "16 Workers creating
realms concurrently" by over 40%: a **22-slot prototype registry + parser fallback bridge** — realms no longer
rebuild built-in objects on their own, sharing one prototype slot table, with the fallback bridge covering the
few boundaries that need an independent parser. The main path is **behaviour-unchanged**. Bench A/B: 16-Worker
concurrent realm creation **6.60ms → 3.85ms (-41.6%)**.

### Second step: SetupGlobalsRealm write path + TypedArray/DataView into the realm

The second step of the same batch: `SetupGlobalsRealm` takes the write path and TypedArray/DataView join the
realm's shared state, cutting 16-Worker concurrent realm creation again from 3.85ms to **3.1ms (-35%)**. Both
steps have independent bench artifacts archived (`bench-results/t2-0a-*`) so the numbers can be re-derived.
Formal Worker concurrency **still awaits sign-off**; everything in this batch is internal infrastructure.

### GPU hardware trust: the double gate lands as automated regression (G-4)

v0.32.0's "identity + actual wgpu backend" double gate is upgraded from a script to **automated regression in
the repo**: `scripts/test-gpu-hardware-gate.sh` pins the positive pass (S8) and the both-fail full-cause
collection (S9), and the CI PR-trigger path is aligned; drift re-runs for windows 14–17 are reconciled — the
GPU surface shows **zero drift**, gates **16/16**, visual **26/26 with 0 differing pixels**, recorded in
`docs/gpu-track-audit.md`.

### Measurement discipline & docs

All drift re-runs reconciled; `docs/performance.md` gains the full performance-work wording (254 lines); the
repo's website domain is re-pointed (14752222.github.io → gox147.github.io).

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; the realm registry / parser fallback bridge are internal infrastructure with zero behaviour change on the main path |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.33.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
