---
title: Latest Release
description: The current Gox release, v0.35.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.35.0** (2026-12-15). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **Website**: this page + the [changelog](/en/release/changelog) (the full newest-first table)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints the version, commit and build toolchain; attach these four lines when reporting bugs
:::

## The 30-second version

<div class="rel-table-wrap">

| What you care about | This release's answer |
| --- | --- |
| Is the upgrade worth it | `npm i -g @goxjs/goxjs@latest` — GPU G-4 windows 22–25 plug four more fail-open holes (plus S14–S16 static guards and mutation self-tests); a helper workflow now back-fills macOS Release Assets for tag-triggered releases; zero changes to interfaces, scripts or GUI code |
| Language compliance | No new batch this release; test262 stays at v0.29.0's built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | No new optimization batches; three reconciliation batches (2026-12-14 → 12-15) pass every gate — fib28 gox/goja **1.03x–1.08x** (threshold 1.25), first frame **11–12ms** (n=7), consistent with the historical 8–12ms range, no regression |
| Any traps | No breaking changes; the GPU side plugs "silent error swallowing on degraded paths", i.e. robustness fixes rather than new features |

</div>

## Highlights {#rel-highlights}

### GPU fixes (G-4 windows 22–25): four more fail-open holes plugged

- **Window 22**: the cross-script placeholder-identity fail-open is plugged + an S14 static guard against drift in the cross-script gate code;
- **Window 23**: the real-exception placeholder-identity fail-open is plugged + S15 red/green mutation self-test;
- **Window 25**: the driver-error-handle placeholder-identity fail-open is plugged + S16 red/green mutation self-test;
- **Window 24**: the window-22 independent audit entry's evidence chain is closed out + a full reconciliation re-run is archived (gates 38-0, six-target builds 6-0, 26 components 0 pixel diffs).
The audit trail lands in `docs/gpu-track-audit.md`; all of these converge on "degraded paths silently swallowing errors" without changing normal-path behaviour.

### Release infrastructure

`ci(release)`: a one-off helper workflow back-fills the macOS darwin Release Assets for tag-triggered releases.

### Reconciliation batches (measurement discipline)

Three batches on 2026-12-14 20:00 / 2026-12-15 00:00 / 08:00 pass every gate: fib28 gox/goja 1.08x / 1.03x / 1.08x (threshold 1.25); first frame 11–12ms (n=7), consistent with the historical range.

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; this release touches only GPU degraded-path robustness and CI helpers, with zero behaviour change on the main path |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.35.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
