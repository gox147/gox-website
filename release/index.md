---
title: 最新发版
description: Gox 当前发布版本 v0.30.0 —— 这一次改了什么、哪些数字动了、已知缺口在哪；全部历史版本见更新日志。
---

# 最新发版

当前发布版本 **v0.30.0**（2026-12-10）。这一页只讲**最近这一次发版**；全部历史版本在[更新日志](/release/changelog)。

::: tip 三种查版本的方式
- **官网**：这页 + [更新日志](/release/changelog)（按版本倒序的全量表）
- **GitHub**：[Releases](https://github.com/gox147/Gox/releases)（原始发布正文，含校验值）
- **命令行**：`gox version` —— 打印版本号、commit 与构建工具链，报 bug 时请贴这四行
:::

## 30 秒看完

<div class="rel-table-wrap">

| 你在关心什么 | 这一次的答案 |
| --- | --- |
| 升级值不值 | `npm i -g @goxjs/goxjs@latest` —— 一笔运行时修复：GPU 交换链**运行期永久降级后，真窗口不再冻在陈旧帧上**，之后每帧继续走 CPU blit 出图；接口、脚本、GUI 代码零改动 |
| 语言合规 | 本版**未跑新批次**，test262 维持 v0.29.0 的 built-ins **82.4%** / language **87.0%** / 全量 **84.7%** |
| 性能 | 本版**没有性能改动，不产出新数字**；新增测试只钉接线正确性，按纪律不生成性能口径 |
| 有没有坑 | 无破坏性变更；降级路径的验证仍是 **Xvfb + 软件适配器兜底口径**，真机 GPU 剩余项与上一版一致 |

</div>

## 本版要点 {#rel-highlights}

### 降级之后不再冻帧

Gox 的 wgpu 后端在运行期 `acquireSwap` 失败时会**永久降级**（置 `swapBroken`），语义承诺是「降级而非失败 ——
窗口不许因为 GPU 疯掉而停更」：从那一刻起，每一帧都整帧委托给 `inner`（CPU blit）。

上一版只兑现了**失效当帧**的那一次委托 —— 委托写在 `acquireSwap` 的失败分支里。降级之后控制流继续走到
`ensureTargets`，于是在没有 swapchain 的情况下照旧离屏渲染、再做一个空的 present：**真窗口读到的是降级前那一帧，
画面就此冻结**。程序不崩、不报错，只是不再更新 —— 这类"活着但停更"的故障比崩溃更难被发现。

本版把早退分支前移到 `ensureTargets` 之前（`gfx/gpu/backend_wgpu.go`，**9 行生产代码**）：

```go
// 运行期永久降级 (swapBroken): 之后每一帧都整帧委托 inner (CPU blit),
// 不许走离屏渲染 + 空 present 把真窗口冻在陈旧帧上。放在
// ensureTargets 之前: 降级帧不再需要任何 GPU 目标纹理。
if s.swapBroken && s.inner != nil {
	s.inner.ShowRegions(img, rects)
	return
}
```

### 两道验证：先钉语义，再钉像素

| 验证 | 钉住的东西 | 结果 |
| --- | --- | --- |
| `TestSwapchainBrokenFallback`（伪 `inner`） | 委托**语义**：连续 3 帧逐帧委托、帧缓冲同一、脏区无损 | 通过 |
| `TestSwapchainX11WindowE2E` 阶段 4（真窗口） | 委托**结果**：置位降级后连推两帧**内容互换**的图，`XGetImage` 逐像素必须读到后一帧 | 独立进程 **5/5 全绿** |

阶段 4 的两个刻意设计值得说明：

- **两帧内容互换**（左橙右黑 → 左黑右橙）是为了排除"读回的恰好是降级前残留"的蒙混 —— 只有降级后 CPU blit 真的持续出图，
  读回才等于第二帧；
- **注入方式是等价注入**：测试与 backend 同包，直接置 `s.swapBroken = true` 并调 `degradeSwapchain()`，与 `acquireSwap`
  失败分支的状态变更完全一致，不额外改任何生产路径。

> **口径写在这里**：以上全部是 Xvfb + 软件适配器的**兜底口径**，钉的是接线正确性，不产生性能数字；A 路径的真机剩余项没有变化。

### 漂移核销

发版前按惯例复跑三轨（`nogpu=none` / `wgpu=software` / `cgo=none`）：`main` 自 `60895e6` 漂移 2 笔（其中 `4b80e27`
动了 `ShowRegions` 生产代码），三轨回归、26 组件 A/B（阈值 0）、x11 e2e 5/5、交叉编译 6 目标全绿，
`TestGPUPresentPixelExact` 差异像素 **0/120000** —— 无漂移，纯核销窗口。记录落在 `docs/gpu-track-audit.md`。

## 兼容性

| 项 | 影响 |
| --- | --- |
| 公共 API | 无新增、无删除；`ShowRegions` 的行为变化只发生在 GPU 已降级的极少数情况下（由"冻帧"变为"继续出图"） |
| 脚本代码 | 本版无破坏性变更 |
| npm | 主包与四个移动端子包同号推进到 `0.30.0`；四个移动端子包在 npm 上仍 **404**（需在 npmjs.com 为每个子包单独配 Trusted Publishing，仓库外动作，历史缺口，不影响主包安装） |
| 脚手架 | `gox create` 模板的 `@goxjs/goxjs` 依赖仍为 `latest`，跟随 npm 最新发布 |

## 升级

```bash
npm i -g @goxjs/goxjs@latest
gox version          # 确认版本、commit 与构建工具链
```

报问题时请附上 `gox version` 的完整四行输出，以及最小复现脚本。

## 继续往下看

- 想看**逐个版本**改了什么 → [更新日志](/release/changelog)
- 想看**实测数字**的口径与阈值 → [性能与合规数据](/guide/performance)
- 想看**哪里做不到** → [限制与常见误区](/components/limits)
