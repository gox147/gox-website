---
title: Latest Release
description: The current Gox release, v0.32.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.32.0** (2026-12-12). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **This site**: this page + the [changelog](/en/release/changelog) (a full table, newest first)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints version, commit and build toolchain; paste those lines when reporting a bug
:::

## 30-second summary

<div class="rel-table-wrap">

| Question | Answer this time |
| --- | --- |
| Worth upgrading? | `npm i -g @goxjs/goxjs@latest` — a batch of runtime performance work: dead-value pair elimination for statement-level assignments (2 fewer instructions per assignment statement), no API, script or GUI code changes. Plus a Worker concurrency prototype and the GPU hardware-trust double gate |
| Language compliance | No new batch this release; test262 stays at v0.29.0 levels — built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | Statement-level assignments no longer emit DUP and the statement-level POP — `props_hot` instruction count down **-10.5%**; pinned-core A/B: props_hot **-6.27% / -7.95%** (20/20 · 0/20, well past the noise floor). fib28 regressed ~1.4% and is recorded as such; the node red-line ratio moves 5.27x → ~5.35x, conclusion unchanged |
| Anything tricky? | No breaking changes; the GET_PROP mono read IC (batch 35) was refuted by A/B and reverted, negative result archived; Worker concurrency is a **prototype** pending sign-off and is not a public API |

</div>

## Highlights {#rel-highlights}

### Dead-value pair elimination for statement-level assignments (batch 36)

An assignment's value is only kept for the statement-level POP — so assignments that sit at the top level of an
expression statement with an identifier target now **skip the DUP and the statement-level POP entirely**, saving
2 instructions per assignment. `with`, member, logical and destructuring assignments still emit both; stack
balance is guaranteed by the return-value convention. The semantic gate landed first (7 scenarios pinning the
eliminate-vs-keep boundary).

One negative result worth recording: `discard` was first implemented as a **compiler-level flag**, which leaked
into nested expressions (assignments inside call arguments, logical-or right sides, nested function bodies) and
broke the stack in IIFE and direct `eval` (VM panic) — it became an **explicit parameter**, and the lesson is
archived in `docs/performance.md` §12.41.

### Worker concurrency: design and prototype (T2-0a, batch 1)

Per the "design first, no formal implementation without sign-off" discipline, this batch delivers a **wording
design plus a runnable prototype**: goroutine + one independent VM instance per Worker + a channel message pump;
no SharedArrayBuffer / Atomics; value domain v0 uses deep cloning (functions / Error / Map / Set / Symbol /
Promise → TypeError); errors propagate to `onerror`. Bench A/B: message-driven fib28 inside a Worker **100.48ms**
vs 98.60ms on the main thread (+1.9%, within noise); with `-race` it is **-1.9%** — no negative optimisation on
the concurrent path; message round-trip **103.5µs**/op. Known boundaries (true parallelism needs bridge
instantiation) live in `docs/worker-design.md` §4 — **formal implementation awaits sign-off**.

### GPU hardware trust: identity + backend double gate (G-3)

The previous hardware-trust wording only verified that the machine *has* a GPU (identity), not that *these
numbers actually ran on the GPU* — on a hardware runner where wgpu falls back to the software adapter, fallback
numbers wearing a full GPU identity get quoted as trusted hardware conclusions. This release upgrades the hard
gate to **identity + actual wgpu backend**: unknown identity or backend kind ≠ hardware fails the run before any
number is produced; the environment-header wording is corrected for honesty (when the escape valve fires it now
says so explicitly, and the numbers must not be quoted externally), and hardware artifacts ship **in the same
package** as the identity declaration. Window 13 reconciliation lands in `docs/gpu-track-audit.md`.

### Measurement discipline

The batch-35 GET_PROP mono read IC was **refuted by A/B and reverted**, archived together with its control
group; the 2026-12-12 review batch is archived — after 36 batches the goja criterion holds at **1.05x** and the
node red line at **4.89x** (wall-clock basis, within host drift), conclusion unchanged.

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; `VM.Invoke` in `vm/workerapi.go` is an additive Go-side internal entry that does not touch the dispatch hot path; the Worker prototype is not a public JS API |
| Script code | No breaking changes this release; assignment semantics are byte-for-byte equivalent (the dead-value pair elimination only removes instructions, a gate pins this) |
| npm | Main package and the four mobile sub-packages move to `0.32.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
