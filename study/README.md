# DeepSeek Harness 学习笔记

对 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）
的源码解读，写于 my-dev 分支（0.1.0-rc.7）。官方文档在 `docs/`，本目录是个人学习视角的
重组与提炼，含多幅 mermaid 架构图与 UML 类图。

## 篇目

| 篇 | 内容 | 一句话 |
|---|---|---|
| [01-项目概览](01-项目概览.md) | 定位、技术栈、仓库布局、领域术语 | dsh 是什么、有多大规模 |
| [02-架构总览](02-架构总览.md) | **全局架构图**、Cordis 模型、profile/bundle 组装、Host/Client 双面与 RPC、能力缝隙、审批体系、事件全景 | 系统怎么搭起来的 |
| [03-核心UML类图](03-核心UML类图.md) | Cordis 内核、会话、Agent、工具、LLM、提示词、subagent、执行缝隙、客户端 **九组类图** 与事件表 | 关键类型与关系 |
| [04-运行流程详解](04-运行流程详解.md) | **带编号的总架构图**、启动/发话/工具/审批/沙箱升级/子代理/渲染重连/持久化 **九组交互图**、Agent 状态机、**运行时协作总类图**、交互快速参照卡 | 代码怎么跑起来的 |
| [05-目录导读](05-目录导读.md) | vendor → core → 能力域 → client 全部包的表格地图 + 阅读路线 | 想改代码先看哪 |

## 最快的理解路径（四张图）

1. [02 §1 全局架构图](02-架构总览.md#1-全局架构图) —— 双 Cordis 树 + 一条通信边界（组件视图）
2. [04 §0 总架构图](04-运行流程详解.md) —— 编号 ①–㉑ 的端到端数据流（动线视图）
3. [04 §2 端到端主线时序](04-运行流程详解.md) —— 一次用户输入的完整交互（产品心跳）
4. [04 §9 运行时协作总类图](04-运行流程详解.md) —— turn 运行期谁调用谁；分域类图再看 03

## 与官方文档的关系

- 事实性内容以源码与 `docs/` 为准；本笔记的增量是：中文重述、按学习曲线重排、
  九组合并的 UML 类图视图（官方只有单域的生成式目录）。
- 官方对应入口：`docs/architecture.zh.md`（总纲）、`docs/subsystems/*.zh.md`（分域）、
  `docs/cordis-primer.zh.md`（框架）、`docs/tool-catalog.md`（工具全表，生成式）。
- 官方的时序图/管线图（`docs/agent-lifecycle.md`、`docs/tool-execution-pipeline.md`）
  由 `pnpm run gen-doc-graphs` 生成维护，本笔记中的对应图是据此精简重绘的学习版。
