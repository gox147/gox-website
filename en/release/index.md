---
title: Latest Release
description: The current Gox release, v0.37.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.37.0** (2026-12-17). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **Website**: this page + the [changelog](/en/release/changelog) (the full newest-first table)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints the version, commit and build toolchain; attach these four lines when reporting bugs
:::

## The 30-second version

<div class="rel-table-wrap">

| What you care about | This release's answer |
| --- | --- |
| Is the upgrade worth it | `npm i -g @goxjs/goxjs@latest` — GPU G-4 windows 28–30 plug three more mid-stream fail-open holes (no-device/unassigned, not-present/unsupported, nil/uninitialized); three reconciliation batches are archived (§12.49–§12.51) with **zero engine runtime changes**; nothing changes for interfaces, scripts or GUI code |
| Language compliance | No new batch this release; test262 stays at v0.29.0's built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | Reconciliation fib28 gox/goja **1.05x–1.13x** holds within the 1.25 threshold; gox/node **5.0–6.2x** — the red-line conclusion stands; cold-start first frame **0.64ms / 9ms** in-band; the fib28 CPU/alloc profile probe concludes the nightly-batch dispatch-ring micro-candidates are **exhausted**; no regression |
| Any traps | No breaking changes; this is a pure gate-hardening + measurement-discipline release — the binaries behave exactly like v0.36.0 (only the version number and audit evidence differ) |

</div>

## Highlights {#rel-highlights}

### GPU fixes (G-4 windows 28–30): three more mid-stream fail-open holes plugged

- **Window 28**: the mid-stream "no device / unassigned" signal fail-open is plugged + S19 regression **66/66**;
- **Window 29**: the mid-stream "not present / unsupported" signal fail-open is plugged + S20 regression **72/72**;
- **Window 30**: the nil / uninitialized sentinel-identity fail-open is plugged + S21 regression **78/78**.

All three land with regression cases; the GPU degraded path no longer fail-opens placeholder identity when anomalous signals appear mid-stream.

### Measurement discipline (reconciliation batches §12.49–§12.51 archived, no runtime changes)

- Three independent review batches across 2026-12-16 evening → 12-17 early morning: fib28 gox/goja **1.05x–1.13x** holds within target, check-bench passes all 8 criteria, 5 gate tests detect cleanly with all PASS;
- The fib28 CPU / alloc profile probe concludes: `NewNumber` accounts for **56.4%** of allocations (the `[-1, 256]` boxing cache already covers it — not extensible) and `Stack.Pop` for **11%**, an inherent cost of a stack machine — the nightly-batch dispatch-ring **micro-candidates are exhausted**, trail archived;
- Cold-start first frame **0.64ms / 9ms**, in-band, no regression.

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; this release covers GPU degraded-path gate hardening and measurement-discipline archiving with **zero runtime changes** — main-path behaviour is identical to v0.36.0 |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.37.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
