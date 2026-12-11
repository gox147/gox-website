---
title: Latest Release
description: The current Gox release, v0.31.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.31.0** (2026-12-11). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **This site**: this page + the [changelog](/en/release/changelog) (a full table, newest first)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints version, commit and build toolchain; paste those lines when reporting a bug
:::

## 30-second summary

<div class="rel-table-wrap">

| Question | Answer this time |
| --- | --- |
| Worth upgrading? | `npm i -g @goxjs/goxjs@latest` — a batch of runtime performance work: faster global variable access (per-slot read IC, const direct-read cache, function-declaration binding direct read). No API, script or GUI code changes |
| Language compliance | No new batch this release; test262 stays at v0.29.0 levels — built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | The global read path no longer does a 256-slot full reset after every binding write; const reads and fn-name reads in hot loops skip the map hash. Batch-34 review: cold-start first frame **10ms** / fib28 **130ms** / three gates green |
| Anything tricky? | No breaking changes; the function-declaration direct-read cache was once refuted by A/B and reverted, then re-landed in the correct form — the negative result is archived |

</div>

## Highlights {#rel-highlights}

### Faster global variable access (batch 33)

The global read IC becomes **per-slot** — the full 256-slot reset after every binding write is gone — and global
const bindings gain a **direct-read cache** — const reads in hot loops are no longer broken by let writes.
The semantic gate (8 scenarios) landed first, pinning the baseline observable semantics before the production change.

### Function-declaration binding direct-read cache (batch 34)

Global **function-declaration bindings** join the binding-slot epoch direct-read cache — the fn-name read in
`calls_hot` skips the map hash. This batch went through the full **refute → revert → archive → re-do** loop:
the first attempt missed expectations, was refuted by A/B and reverted together with its control group; the
re-work in the correct direct-read form passed the three gates (cold-start first frame 10ms / fib28 130ms).

### GPU numbers never leave their environment (hardware-signal loop)

CI gains a hardware-signal closed loop with automatic hardware identity collection — measurement wording must
**never be quoted out of environment context**; "no-hardware fallback posing as hardware gains" is rejected.
The 4K benchmark wording correction and drift re-runs land in `docs/gpu-track-audit.md`.

### Measurement discipline

A ruler for the pre-first-frame segment: the 12.9ms "pre-segment cost" turned out to be **X first-connection
jitter**, and `"total"` is no longer an A/B metric. intcache 256→65535 is deferred on cold-start grounds, and
the test262 CI built-ins artefact name is fixed (the merge floor could not find the artefact).

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; global-read semantics unchanged (a gate pins the baseline observable semantics) |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.31.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
