---
title: Latest Release
description: The current Gox release, v0.29.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.29.0** (2026-12-09). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to look up a version
- **This site**: this page + the [changelog](/en/release/changelog) (everything, newest first)
- **GitHub**: [Releases](https://github.com/14752222/Gox/releases) — the original notes, including checksums
- **Command line**: `gox version` — prints the version, commit and toolchain; paste all four lines in a bug report
:::

## In 30 seconds

<div class="rel-table-wrap">

| What you care about | The answer for this release |
| --- | --- |
| Is upgrading worth it | `npm i -g @goxjs/goxjs@latest` — two new modules (`gx/agent` agent side, `gx/sunshine` streaming control plane), another notch off the first frame; your scripts and GUI code stay as they are |
| Language conformance | test262 built-ins **82.2% → 82.4%**, language **87.0%**, overall **84.6% → 84.7%**, with **zero regressions** |
| Startup and present | Window-creation round trips **4 → 3 → 2** (two independent batches), X11 4K full-frame pixel copy **-52.03%**, built-in `length` table **-10.30%** |
| New capability | `gx/agent` agent side (screen capture + input injection + H.264/H.265 hardware encoding), `gx/sunshine` control plane (pairing PIN / game library / competitive profile push / Moonlight launch command) |
| Any pitfalls | No breaking changes; one "closure-level this memo" optimisation was **disproved and archived** after four iterations; the streaming data plane (real-machine 4K60) is **not verified** in this round |

</div>

## Highlights {#rel-highlights}

### Agent side and streaming control plane join mainline

This release moves remote-control capability into the runtime mainline as two built-in modules:

- `gx/agent` — agent side: screen capture, input injection, H.264/H.265 video streaming (NVENC / QSV / VAAPI hardware encoding preferred); Linux via X11/XTEST, Windows via syscalls, other platforms **degrade honestly**;
- `gx/sunshine` — streaming control plane: pairing PIN, client management, game library add/remove, competitive profile push and restart, Moonlight launch-command generation.

Documentation ships with it: `docs/agent-guide.md` (capabilities and permissions), the [4K 60fps competitive streaming route analysis](https://github.com/14752222/Gox/blob/main/docs/4k60-competitive-streaming-roadmap.md), and `docs/sunshine-hybrid-deploy.md` (Gox control plane + Sunshine data plane + Moonlight client).

> **The gap is stated here**: the control plane is verified against a mock TLS server; the real-machine 4K60 data plane
> needs a GPU host, which this sandbox (Xvfb, no GPU) cannot provide — **there is no measured data for that part in this round**.

### Two rounds off the window-creation round trip

<div class="rel-table-wrap">

| Change | Result |
| --- | --- |
| Two `InternAtom` calls during window creation pipelined | First-frame synchronous round trips **4 → 3**, that segment **-40.6%** (12/15 runs) |
| Lazy keyboard-map construction | Round trips **3 → 2**, that segment **-9.5%** (10/15 runs) |

</div>

Both are independent batches, each carrying same-machine paired A/B data; together they halve the synchronous round trips
in the window-creation phase.

### Runtime and present path

- **Built-in `length` table** grouped by root + zero-copy decode: `SetupGlobals` **-10.30%** (9/10 runs), binary size **-4KB**, allocation count unchanged;
- **X11 present pixel copy** re-packed on 32-bit words + buffer reuse: 4K full frame **-52.03%** (8/8 runs), first frame **-2.75%**.

### Correctness work

- `JSON.parse` `reviver` path splits on `IsArray` (`InternalizeJSONProperty`), closing revoked-proxy semantics;
- Revoked proxy residuals: `IsConcatSpreadable` read through the `get` trap (lazy revoke takes effect), same issue on the `JSON.stringify` side;
- Proxy `trap` / revoked validation completed: nested forwarding, invariant checks, `receiver` semantics;
- `Temporal` argument and `options` validation gaps closed.

### Measurement discipline and tooling

- **Per-opcode cost table** reports for the first time: `fib28` 12.86M instructions / 7.9ns per instruction — the denominator for later work;
- `buildinfo` now separates "benchmark run artefacts" from "source changes" — running a benchmark no longer dirties the next build;
- The test262 clustering script gained a `--by-error` signature dimension, grouping gaps by cause instead of by file;
- The built-in `length` table completeness gate is registered as a named CI step.

> One "closure-level this memo" optimisation was **disproved** by A/B after four iterations; it is archived together with
> the "no cache" control group — an unproven gain is not reported as a win.

### GPU present verification

Both the resize-reconfigure path (`acquireSwap` runtime `Unconfigure`/`Configure` branch, `ensureTargets` rebuilding for the
new size) and the dirty-region `ShowRegions` path now have real-window present verification, hardening the A path down to
"pixels actually visible".

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Two new modules (`gx/agent`, `gx/sunshine`), nothing removed; during 0.x a minor release may break things — run your own tests before upgrading |
| Scripts | No breaking changes in this release |
| npm | Main package and the four mobile sub-packages move to `0.29.0` together |
| Scaffolding | The `gox create` template keeps `@goxjs/goxjs: latest`, following npm's latest release |

## Upgrade

```bash
npm i -g @goxjs/goxjs@latest
gox version          # confirm version, commit and toolchain
```

When reporting an issue, include the full four lines from `gox version` plus a minimal repro script.

## Keep reading

- **Version by version** → [Changelog](/en/release/changelog)
- **How the numbers are measured** → [Performance and Compliance Data](/en/guide/performance)
- **Where Gox falls short** → [Limits & Common Pitfalls](/en/components/limits)
