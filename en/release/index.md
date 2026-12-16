---
title: Latest Release
description: The current Gox release, v0.36.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.36.0** (2026-12-16). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **Website**: this page + the [changelog](/en/release/changelog) (the full newest-first table)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints the version, commit and build toolchain; attach these four lines when reporting bugs
:::

## The 30-second version

<div class="rel-table-wrap">

| What you care about | This release's answer |
| --- | --- |
| Is the upgrade worth it | `npm i -g @goxjs/goxjs@latest` — integer local variables now use INC_LOCAL by default (props_hot / calls_hot measured **−9.1%**), and a real `DeclareGlobal` missing-version-bump bug is fixed; GPU G-4 windows 26–27 plug two more mid-stream fail-open holes; zero changes to interfaces, scripts or GUI code |
| Language compliance | No new batch this release; test262 stays at v0.29.0's built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | T3-4 batch 37 turns INC_LOCAL on by default — props_hot **−9.1% / −11.1%**, calls_hot **−9.1% / −8.6%**; batch 38's PUSH_SCOPE/POP_SCOPE NOP elimination is **falsified** and reverted (wall gain below the noise floor); reconciliation gates pass — fib28 gox/goja **1.07x–1.12x** (threshold 1.25), first frame **11–12ms**, no regression |
| Any traps | No breaking changes; the fib28 bytecode shape-gate's wrong constant is fixed and wired into CI (it had been registered against the wrong tree for nearly a month) |

</div>

## Highlights {#rel-highlights}

### Performance (T3-4 batch 37): INC_LOCAL on by default + a real DeclareGlobal bug fixed

- **INC_LOCAL on by default**: props_hot **−9.1% / −11.1%**, calls_hot **−9.1% / −8.6%** (archived in §12.46); two enabling changes — fast rejection in the INC_LOCAL shape check + per-frame caching, removing a per-LOAD function call and a per-iteration O(function-body) scan;
- **Real bug fix**: `DeclareGlobal` missing its version bump — the gate went red first, then green, with the trail archived;
- **New tool**: `tools(bytecode)` pairprobe, a paired-shape census probe — compute the synthetic-gain ceiling before touching anything.

### Measurement discipline

- A reconciliation batch fixes the **wrong constant** in the fib28 bytecode shape gate and wires it into CI — the previous value had been registered against the wrong tree since `80b4ab4` and stayed red for nearly a month unnoticed;
- Batch 38 (emitter skipping PUSH_SCOPE/POP_SCOPE runtime NOPs) counts −6.9% / −4.8% instructions, but the wall-clock gain is below the noise floor — **falsified and reverted** (archived in §12.47);
- The 2026-12-15 reconciliation batches pass every gate: fib28 gox/goja 1.07x–1.08x (threshold 1.25).

### GPU fixes (G-4 windows 26–27)

- **Window 26**: the mid-stream `error:` placeholder-identity fail-open is plugged + S17 red/green mutation self-test;
- **Window 27 (follow-up)**: the mid-stream negative-meaning placeholder-word fail-open is plugged + S18 regression **58/58**;
- §12.48.4 independent re-test: the shape gate is green, gox/goja **1.12x / 1.07x** within the target band, gox/node **5.5–5.7x** — the red-line conclusion stands.

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; this release covers VM local-variable performance work, gate fixes and GPU degraded-path robustness, with zero behaviour change on the main path |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.36.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
