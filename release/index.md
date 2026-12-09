---
title: 最新发版
description: Gox 当前发布版本 v0.29.0 —— 这一次改了什么、哪些数字动了、已知缺口在哪；全部历史版本见更新日志。
---

# 最新发版

当前发布版本 **v0.29.0**（2026-12-09）。这一页只讲**最近这一次发版**；全部历史版本在[更新日志](/release/changelog)。

::: tip 三种查版本的方式
- **官网**：这页 + [更新日志](/release/changelog)（按版本倒序的全量表）
- **GitHub**：[Releases](https://github.com/14752222/Gox/releases)（原始发布正文，含校验值）
- **命令行**：`gox version` —— 打印版本号、commit 与构建工具链，报 bug 时请贴这四行
:::

## 30 秒看完

<div class="rel-table-wrap">

| 你在关心什么 | 这一次的答案 |
| --- | --- |
| 升级值不值 | `npm i -g @goxjs/goxjs@latest` —— 新增被控端 `gx/agent` 与串流控制面 `gx/sunshine` 两个模块、首帧再降一档，既有脚本与 GUI 代码不用改 |
| 语言合规 | test262 built-ins **82.2% → 82.4%**、language **87.0%**、全量 **84.6% → 84.7%**，**零退潮** |
| 启动与上屏 | 建窗往返 **4 → 3 → 2**（两批独立优化）、x11 4K 全帧像素搬运 **−52.03%**、内建 `length` 表 **−10.30%** |
| 新能力 | `gx/agent` 被控端（截屏 + 键鼠注入 + H.264/H.265 硬编）、`gx/sunshine` 控制面（配对 PIN / 游戏库 / 竞技配置下发 / Moonlight 启动命令） |
| 有没有坑 | 无破坏性变更；一笔「闭包级 this memo」优化经四轮迭代**否掉并留档**；串流数据面（真机 4K60）本轮**未验证** |

</div>

## 本版要点 {#rel-highlights}

### 被控端与串流控制面并入主线

本版把远程控制能力正式并入运行时主线，新增两个内置模块：

- `gx/agent` —— 被控端能力：截屏、键鼠注入、H.264/H.265 视频流（NVENC / QSV / VAAPI 硬编优先），Linux 走 X11/XTEST、Windows 走 syscall，其余平台**诚实降级**；
- `gx/sunshine` —— 串流控制面：配对 PIN、客户端管理、游戏库增删、竞技配置下发与重启、生成 Moonlight 启动命令。

配套文档同步落地：`docs/agent-guide.md`（能力与权限）、[4K 60fps 竞技串流三路线取舍](https://github.com/14752222/Gox/blob/main/docs/4k60-competitive-streaming-roadmap.md)、`docs/sunshine-hybrid-deploy.md`（Gox 控制面 + Sunshine 数据面 + Moonlight 客户端的混合架构部署）。

> **缺口写在这里**：控制面逻辑用 mock TLS 服务验证过；真机 4K60 数据面需要带 GPU 的主机，当前沙箱（Xvfb、无 GPU）跑不了，**这一块本轮没有实测数据**。

### 建窗往返两连降

<div class="rel-table-wrap">

| 改动 | 结果 |
| --- | --- |
| 建窗两次 `InternAtom` 流水化 | 首帧同步往返 **4 → 3**，建窗段 **−40.6%**（12/15 轮） |
| 键盘映射惰性化 | 建窗往返 **3 → 2**，建窗段 **−9.5%**（10/15 轮） |

</div>

两笔是独立批次、各自带同机配对 A/B 数据，累计把建窗阶段的同步往返砍掉一半。

### 运转期与上屏

- **内建 `length` 表**按根分组 + 零拷贝解码：`SetupGlobals` **−10.30%**（9/10 轮），二进制体积 **−4KB**，分配次数零变化；
- **x11 上屏像素搬运**按 32 位字重排 + 复用缓冲：4K 全帧 **−52.03%**（8/8 轮），首帧 **−2.75%**。

### 正确性收口

- `JSON.parse` 的 `reviver` 路径按 `IsArray` 分流（`InternalizeJSONProperty`），补齐 revoked proxy 语义；
- revoked proxy 残差收口：`IsConcatSpreadable` 经 `get` trap 读取（惰性 revoke 生效）、`JSON.stringify` 侧同源问题；
- Proxy `trap` / revoked 校验补全：嵌套转发、不变量校验、`receiver` 语义；
- `Temporal` 参数与 `options` 校验缺口收口。

### 测量纪律与工程化

- **逐 opcode 成本表**首次出数：`fib28` 12.86M 指令 / 7.9ns 每指令，份额表成为后续优化的分母；
- `buildinfo` 把「跑批产物」与「源码改动」分开 —— 跑一次基准不再让下一次构建变脏；
- test262 聚类脚本加 `--by-error` 错误签名维度，缺口按成因聚而不是按文件聚；
- 内建 `length` 表完整性闸门登记为 CI 命名步骤。

> 一笔「闭包级 this memo」的优化经四轮迭代后被 A/B **否掉**，连同"不做缓存"的对照组一起留痕 —— 没收益就不算优化。

### GPU 上屏验证补钉

resize 重配（`acquireSwap` 运行期 `Unconfigure`/`Configure` 分支、`ensureTargets` 按新尺寸重建）与脏区 `ShowRegions` 两条路径都补上了真窗口上屏验证，把 A 路径接线硬化到"能看见像素"这一层。

## 兼容性

| 项 | 影响 |
| --- | --- |
| 公共 API | 新增 `gx/agent`、`gx/sunshine` 两个模块，无删除；0.x 期 minor 版本即破坏位，升级前建议先跑一遍自己的测试 |
| 脚本代码 | 本版无破坏性变更 |
| npm | 主包与四个移动端子包同号推进到 `0.29.0` |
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
