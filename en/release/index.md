---
title: Latest Release
description: The current Gox release, v0.38.0 — what changed, which numbers moved and where the known gaps are; full history lives in the changelog.
---

# Latest Release

Current release: **v0.38.0** (2026-12-18). This page covers the **most recent release only**; every earlier version is in the [changelog](/en/release/changelog).

::: tip Three ways to check the version
- **Website**: this page + the [changelog](/en/release/changelog) (the full newest-first table)
- **GitHub**: [Releases](https://github.com/gox147/Gox/releases) (original release notes, with checksums)
- **Command line**: `gox version` — prints the version, commit and build toolchain; attach these four lines when reporting bugs
:::

## The 30-second version

<div class="rel-table-wrap">

| What you care about | This release's answer |
| --- | --- |
| Is the upgrade worth it | `npm i -g @goxjs/goxjs@latest` — this release carries a single GPU-gate test-infra change (window 33, task S24: the S14 mutation self-verification is decoupled from business text) with **zero engine runtime changes**; nothing changes for interfaces, scripts or GUI code |
| Language compliance | No new batch this release; test262 stays at v0.29.0's built-ins **82.4%** / language **87.0%** / overall **84.7%** |
| Performance | Same conclusions as v0.37.0: reconciliation fib28 gox/goja **1.05x–1.13x** holds within the 1.25 threshold; gox/node **5.0–6.2x** — the red-line conclusion stands; cold-start first frame **0.64ms / 9ms** in-band, no regression |
| Any traps | No breaking changes; this is a pure release-cadence version — the binaries behave exactly like v0.37.0 (only the version number and the test infra differ) |

</div>

## Highlights {#rel-highlights}

### Test infrastructure (G-4 window 33, task S24): the S14 mutation self-verification is decoupled from business text

- The GPU gate's **S14 mutation self-verification** tests no longer bind to specific business copy — the mutation self-verification framework is decoupled from business wording, making the infrastructure more robust;
- A test-side-only change (infra robustness); engine and business behaviour are **unchanged**.

### Wording

- No new test262 batch this release; compliance stays at built-ins **82.4%** / language **87.0%** / overall **84.7%**;
- Performance conclusions are the same as v0.37.0, no regression.

## Compatibility

| Item | Impact |
| --- | --- |
| Public API | Nothing added, nothing removed; this release covers test-infra work and a version-number bump with **zero runtime changes** — main-path behaviour is identical to v0.37.0 |
| Script code | No breaking changes this release |
| npm | Main package and the four mobile sub-packages move to `0.38.0` together; the four mobile sub-packages still return **404** on npm (each needs its own Trusted Publisher configured on npmjs.com — an out-of-repo action, a pre-existing gap that does not affect installing the main package) |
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
