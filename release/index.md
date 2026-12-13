---
title: 最新发版
description: Gox 当前发布版本 v0.33.0 —— 这一次改了什么、哪些数字动了、已知缺口在哪；全部历史版本见更新日志。
---

# 最新发版

当前发布版本 **v0.33.0**（2026-12-13）。这一页只讲**最近这一次发版**；全部历史版本在[更新日志](/release/changelog)。

::: tip 三种查版本的方式
- **官网**：这页 + [更新日志](/release/changelog)（按版本倒序的全量表）
- **GitHub**：[Releases](https://github.com/gox147/Gox/releases)（原始发布正文，含校验值）
- **命令行**：`gox version` —— 打印版本号、commit 与构建工具链，报 bug 时请贴这四行
:::

## 30 秒看完

<div class="rel-table-wrap">

| 你在关心什么 | 这一次的答案 |
| --- | --- |
| 升级值不值 | `npm i -g @goxjs/goxjs@latest` —— 一批 Worker/Realm 运行时性能改动：16-Worker 并发建域 **-41.6%（6.60→3.85ms）**，第二轮再 **-35%（5.2→3.1ms）**；接口、脚本、GUI 代码零改动；另附 GPU 硬件可信双闸门的自动化回归入库 |
| 语言合规 | 本版**未跑新批次**，test262 维持 v0.29.0 的 built-ins **82.4%** / language **87.0%** / 全量 **84.7%** |
| 性能 | T2-0a 第二批两段：realm 注册表 + 解析器桥把 16-Worker 并发建域从 6.60ms 压到 **3.85ms（-41.6%）**；SetupGlobalsRealm 写通路 + TypedArray/DataView 入 realm 再压到 **3.1ms（-35%）**；主路径零行为变化 |
| 有没有坑 | 无破坏性变更；realm 桥为**内部基础设施**（22 原型槽位注册表 + 解析器回落桥），主路径零行为变化；Worker 并发正式实现仍待拍板，不构成公开 API |

</div>

## 本版要点 {#rel-highlights}

### Worker 并发第二批：realm 注册表 + 解析器桥（T2-0a 第二批）

在 v0.32.0 的口径设计与原型之上，本批把「16 个 Worker 并发建域」的真实开销砍掉四成：
**22 个原型槽位注册表 + 解析器回落桥** —— 每个 realm 不再各自重建内置对象，共享同一份原型槽位表，
回落桥兜住个别需要独立解析器的边界，主路径**零行为变化**。bench A/B：16-Worker 并发建域
**6.60ms → 3.85ms（-41.6%）**。

### 第二段：SetupGlobalsRealm 写通路 + TypedArray/DataView 入 realm

同一批的第二段：`SetupGlobalsRealm` 走写通路、TypedArray/DataView 纳入 realm 共享，
16-Worker 并发建域再从 3.85ms 压到 **3.1ms（-35%）**；两段改动均有独立 bench 产物落库
（`bench-results/t2-0a-*`），数字可复算。Worker 并发的**正式实现仍待拍板**，本批全部为内部基础设施。

### GPU 硬件可信口径：双闸门自动化回归入库（G-4）

v0.32.0 的「身份 + wgpu 实际后端」双闸门从脚本升级为**自动化回归入库**：`scripts/test-gpu-hardware-gate.sh`
钉住正向放行与双失败全因收集（S8 / S9），CI PR 触发路径对齐；第十四 ~ 十七窗口漂移复跑核销
—— GPU 面**零漂移**，闸门 **16/16**、视觉 **26/26 差异 0**，记录落 `docs/gpu-track-audit.md`。

### 测量纪律与文档

漂移复跑全部核销，`docs/performance.md` 补齐性能工作完整口径（254 行）；主仓官网域名归位
（14752222.github.io → gox147.github.io）。

## 兼容性

| 项 | 影响 |
| --- | --- |
| 公共 API | 无新增、无删除；realm 注册表 / 解析器回落桥均为内部基础设施，主路径零行为变化 |
| 脚本代码 | 本版无破坏性变更 |
| npm | 主包与四个移动端子包同号推进到 `0.33.0`；四个移动端子包在 npm 上仍 **404**（需在 npmjs.com 为每个子包单独配 Trusted Publishing，仓库外动作，历史缺口，不影响主包安装） |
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
