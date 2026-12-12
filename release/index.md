---
title: 最新发版
description: Gox 当前发布版本 v0.32.0 —— 这一次改了什么、哪些数字动了、已知缺口在哪；全部历史版本见更新日志。
---

# 最新发版

当前发布版本 **v0.32.0**（2026-12-12）。这一页只讲**最近这一次发版**；全部历史版本在[更新日志](/release/changelog)。

::: tip 三种查版本的方式
- **官网**：这页 + [更新日志](/release/changelog)（按版本倒序的全量表）
- **GitHub**：[Releases](https://github.com/gox147/Gox/releases)（原始发布正文，含校验值）
- **命令行**：`gox version` —— 打印版本号、commit 与构建工具链，报 bug 时请贴这四行
:::

## 30 秒看完

<div class="rel-table-wrap">

| 你在关心什么 | 这一次的答案 |
| --- | --- |
| 升级值不值 | `npm i -g @goxjs/goxjs@latest` —— 一批运行时性能改动：语句级赋值死值对消除（每条赋值语句省 2 条指令），接口、脚本、GUI 代码零改动；另附 Worker 并发原型与 GPU 硬件可信双闸门 |
| 语言合规 | 本版**未跑新批次**，test262 维持 v0.29.0 的 built-ins **82.4%** / language **87.0%** / 全量 **84.7%** |
| 性能 | 语句级赋值不再发射 DUP 与语句级 POP，<code>props_hot</code> 指令总数 **-10.5%**；A/B 绑核口径 props_hot **-6.27% / -7.95%**（20/20 · 0/20，幅度为噪声底 5 倍以上达标）；fib28 回退 ~1.4% 如实入账，node 红线口径 5.27x → ~5.35x，红线结论不变 |
| 有没有坑 | 无破坏性变更；GET_PROP 单态直读 IC（第三十五批）被 A/B **证否回撤**，负结果留痕；Worker 并发为**原型**，正式实现待拍板，不构成公开 API |

</div>

## 本版要点 {#rel-highlights}

### 语句级赋值死值对消除（第三十六批）

赋值表达式的值本来只为语句级 POP 保留 —— 于是「表达式语句顶层且左目标是标识符」的赋值**直接不 DUP、
语句级 POP 不发射**，每条赋值语句省 2 条指令；with 路径 / 成员赋值 / 逻辑赋值 / 解构赋值一律照常发射，
栈平衡由返回值约定保证。生产改动落地前，语义闸门先行落库（7 场景钉住消除与保留边界）。

一个值得记的负结果：discard 最初做成**编译器级标志**，实测会泄漏进嵌套表达式（函数实参里的赋值、
逻辑或右侧、嵌套函数体），IIFE / 直接 eval 双双栈失衡（VM panic）—— 改为**显式参数**后收口，
教训落 `docs/performance.md` §12.41。

### Worker 并发：口径设计与原型（T2-0a 第一批）

按「先定形态再开工，未拍板不进正式实现」的纪律，本批交付**口径设计 + 可跑原型**：
goroutine + 每 Worker 独立 VM 实例 + channel 消息泵；不做 SharedArrayBuffer / Atomics；值域 v0
走深克隆（函数 / Error / Map / Set / Symbol / Promise → TypeError）；错误传播走 `onerror`。
bench A/B：fib28 消息驱动 Worker 内 **100.48ms** vs 主线程裸跑 98.60ms（+1.9%，噪声内），
-race 口径 **-1.9%** → 并发路径无负优化；消息往返 **103.5µs**/op。已知边界（真并行需桥实例化）
记录在 `docs/worker-design.md` §4 —— **正式实现待拍板**。

### GPU 硬件可信口径：身份 + 后端双闸门（G-3）

此前硬件可信口径只验证「机器有无显卡」（身份），却不验证**这次数字是否真的跑在显卡上** ——
hardware runner 上 wgpu 落到 software 适配器时，软件兜底数字披完整显卡身份被当成可信硬件结论。
本版把硬闸门升级为**身份 + wgpu 实际后端双闸门**：身份 UNKNOWN 或后端 kind ≠ hardware 任一命中
即拦截，产出数字前 exit 1；环境头口径诚实性同步订正（逃生阀命中时明写「已豁免身份硬闸门，
数字不得对外引用」），硬件 artifact 与身份声明**同包归档**。第十三窗口核销落 `docs/gpu-track-audit.md`。

### 测量纪律

第三十五批 GET_PROP 单态直读 IC 被 A/B **证否回撤**，连同对照组一起记档，负结果留痕；
2026-12-12 复核批归档 —— 三十六批后 goja 判据 **1.05x** 维持达标、node 红线 **4.89x**
（wall 口径，宿主漂移内），结论不变。

## 兼容性

| 项 | 影响 |
| --- | --- |
| 公共 API | 无新增、无删除；`vm/workerapi.go` 的 `VM.Invoke` 属 Go 侧**加法式**内部入口，不触碰分派热路径；Worker 并发原型未进公开 JS API |
| 脚本代码 | 本版无破坏性变更；赋值语义逐字节等价（死值对消除只删指令不换语义，闸门钉死） |
| npm | 主包与四个移动端子包同号推进到 `0.32.0`；四个移动端子包在 npm 上仍 **404**（需在 npmjs.com 为每个子包单独配 Trusted Publishing，仓库外动作，历史缺口，不影响主包安装） |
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
