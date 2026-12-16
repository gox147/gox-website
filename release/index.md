---
title: 最新发版
description: Gox 当前发布版本 v0.36.0 —— 这一次改了什么、哪些数字动了、已知缺口在哪；全部历史版本见更新日志。
---

# 最新发版

当前发布版本 **v0.36.0**（2026-12-16）。这一页只讲**最近这一次发版**；全部历史版本在[更新日志](/release/changelog)。

::: tip 三种查版本的方式
- **官网**：这页 + [更新日志](/release/changelog)（按版本倒序的全量表）
- **GitHub**：[Releases](https://github.com/gox147/Gox/releases)（原始发布正文，含校验值）
- **命令行**：`gox version` —— 打印版本号、commit 与构建工具链，报 bug 时请贴这四行
:::

## 30 秒看完

<div class="rel-table-wrap">

| 你在关心什么 | 这一次的答案 |
| --- | --- |
| 升级值不值 | `npm i -g @goxjs/goxjs@latest` —— VM 整数局部变量 INC_LOCAL 默认开启（props_hot / calls_hot 实测 **−9.1%**），顺手修掉 `DeclareGlobal` 漏 bump version 真 bug；GPU G-4 第二十六 ~ 二十七窗口再堵两处句中 fail-open；接口、脚本、GUI 代码零改动 |
| 语言合规 | 本版**未跑新批次**，test262 维持 v0.29.0 的 built-ins **82.4%** / language **87.0%** / 全量 **84.7%** |
| 性能 | T3-4 第三十七批 INC_LOCAL 默认开启 —— props_hot **−9.1% / −11.1%**、calls_hot **−9.1% / −8.6%** 达标；第三十八批 PUSH_SCOPE/POP_SCOPE NOP 消除被证伪（wall 收益低于噪声底，revert 留痕）；核销批 fib28 gox/goja **1.07x ~ 1.12x**（阈值 1.25 内）、首帧 **11~12ms**，无回归 |
| 有没有坑 | 无破坏性变更；修复 fib28 字节码形态闸门的错误常量并纳入 CI（前值登记错树红了近一个月） |

</div>

## 本版要点 {#rel-highlights}

### 性能（T3-4 第三十七批）：INC_LOCAL 默认开启 + DeclareGlobal 真 bug 修复

- **INC_LOCAL 旋钮默认开启**：props_hot **−9.1% / −11.1%**、calls_hot **−9.1% / −8.6%** 达标（§12.46 落库）；配套两条合成 —— INC_LOCAL 形态判定快速拒绝 + 逐帧缓存，消掉每 LOAD 的函数调用与每迭代 O(函数体) 扫描；
- **真 bug 修复**：`DeclareGlobal` 漏 bump version —— 闸门先红后绿，落库留痕；
- **新工具**：`tools(bytecode)` pairprobe 配对形态普查探针 —— 动手前先算合成收益上限。

### 测量纪律

- 核销批修复 fib28 字节码形态闸门的**错误常量**并纳入 CI —— 前值自 `80b4ab4` 起登记错树，红了近一个月无人发现（T3-4 / T3-5 核销批）；
- 第三十八批「发射器跳过 PUSH_SCOPE/POP_SCOPE 运行期 NOP」指令数 −6.9% / −4.8%，但 wall 收益低于噪声底，**证伪 revert**（§12.47 落库）；
- 2026-12-15 核销批闸门全绿：fib28 gox/goja 1.07x ~ 1.08x（阈值 1.25 内）。

### GPU 修复（G-4 第二十六 ~ 二十七窗口）

- **第二十六窗口**：堵句中 `error:` 占位身份 fail-open + S17 红绿变异自证；
- **第二十七窗口补推**：堵句中负义占位词 fail-open + S18 回归 **58/58**；
- §12.48.4 独立复测：形态闸门绿，gox/goja **1.12x / 1.07x** 达标带内，gox/node **5.5 ~ 5.7x** 红线结论不变。

## 兼容性

| 项 | 影响 |
| --- | --- |
| 公共 API | 无新增、无删除；本版改动为 VM 局部变量性能优化、闸门修复与 GPU 降级路径健壮性修复，主路径零行为变化 |
| 脚本代码 | 本版无破坏性变更 |
| npm | 主包与四个移动端子包同号推进到 `0.36.0`；四个移动端子包在 npm 上仍 **404**（需在 npmjs.com 为每个子包单独配 Trusted Publishing，仓库外动作，历史缺口，不影响主包安装） |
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
