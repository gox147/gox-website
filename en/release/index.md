---
title: Latest Release
description: The current Gox release, v0.30.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.30.0** (2026-12-10). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to look up a version
- **This site**: this page + the [changelog](/en/release/changelog) (everything, newest first)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) — the original notes, including checksums
- **Command line**: `gox version` — prints the version, commit and toolchain; paste all four lines in a bug report
:::

## In 30 seconds

<div class="rel-table-wrap">

| What you care about | The answer for this release |
| --- | --- |
| Is upgrading worth it | `npm i -g @goxjs/goxjs@latest` — one runtime fix: after the GPU swapchain **degrades permanently at runtime, the real window no longer freezes on a stale frame**; every later frame keeps going out through CPU blit. No API, script or GUI code changes |
| Language conformance | **No new batch this release**; test262 stays at v0.29.0's built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | **No performance work, so no new numbers**; the added tests pin wiring correctness only and deliberately produce no perf figures |
| Any pitfalls | No breaking changes; the degraded path is still verified under **Xvfb + software-adapter fallback conditions**, and the remaining real-GPU items are unchanged from the previous release |

</div>

## Highlights {#rel-highlights}

### Degrading no longer freezes the window

When `acquireSwap` fails at runtime, the wgpu backend **degrades permanently** (sets `swapBroken`). The promise is
"degrade, not fail — the window must not stop updating because the GPU went sideways": from that moment on, every frame
is delegated whole to `inner` (CPU blit).

The previous release only honoured that promise for **the failing frame** — the delegation lives in `acquireSwap`'s
failure branch. After that, control still reached `ensureTargets`, so Gox kept rendering offscreen with no swapchain and
then did an empty present: **the real window kept showing the last pre-degradation frame and the picture froze**. No
crash, no error — a "alive but stale" failure, which is harder to notice than a crash.

This release moves the early return ahead of `ensureTargets` (`gfx/gpu/backend_wgpu.go`, **9 lines of production code**):

```go
// Runtime permanent degradation (swapBroken): every later frame is delegated
// whole to inner (CPU blit) — never offscreen render + empty present, which
// would freeze the real window on a stale frame. Placed before
// ensureTargets: degraded frames need no GPU target textures at all.
if s.swapBroken && s.inner != nil {
	s.inner.ShowRegions(img, rects)
	return
}
```

### Two verification layers: semantics first, then pixels

| Verification | What it pins | Result |
| --- | --- | --- |
| `TestSwapchainBrokenFallback` (fake `inner`) | Delegation **semantics**: 3 consecutive frames delegated one by one, same frame buffer, dirty regions intact | Pass |
| `TestSwapchainX11WindowE2E` stage 4 (real window) | Delegation **result**: after degradation, push two frames with **swapped content**; `XGetImage` must read back the second one, pixel by pixel | **5/5** green in isolated processes |

Two deliberate choices in stage 4:

- **Swapped frame content** (orange/black, then black/orange) rules out "we happened to read a pre-degradation leftover" —
  the read-back equals frame two only if CPU blit really keeps presenting after degradation;
- **Equivalent injection**: the test lives in the same package as the backend and sets `s.swapBroken = true` plus calls
  `degradeSwapchain()`, exactly the state change of `acquireSwap`'s failure branch, touching no production path.

> **The caveat, stated plainly**: all of the above is the **Xvfb + software-adapter fallback configuration**; it pins wiring
> correctness and produces no performance numbers. The remaining real-GPU items on the A path are unchanged.

### Drift audit

Before release the three tracks (`nogpu=none` / `wgpu=software` / `cgo=none`) were re-run as usual: `main` had drifted
2 commits since `60895e6` (one of them, `4b80e27`, touched `ShowRegions` production code). Three-track regression, the
26-component A/B (threshold 0), x11 e2e 5/5 and cross-compilation of 6 targets are all green, with
`TestGPUPresentPixelExact` showing **0/120000** differing pixels — no drift, a pure audit window. The record lives in
`docs/gpu-track-audit.md`.

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added or removed; `ShowRegions` only behaves differently in the rare case where the GPU is already degraded (frozen frame → keeps presenting) |
| Scripts | No breaking changes in this release |
| npm | Main package and the four mobile sub-packages move to `0.30.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
