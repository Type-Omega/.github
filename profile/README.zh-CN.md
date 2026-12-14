<div align="center">

<img src="logo.png" alt="Type Omega logo" width="400">

# Type Omega

[English](README.md) · [Português](README.pt-BR.md) · **中文**

**面向 Minecraft 1.20.1（Forge）的卡尔达肖夫尺度格雷科技整合包：**<br>
巨型工厂、真实工业化学、太空探索与超越 MAX 的时代。

[下载](https://github.com/Type-Omega/TypeOmega/releases) · [Discord](https://discord.gg/TW5vugknk5) · [反馈 Bug](https://github.com/Type-Omega/TypeOmega/issues/new/choose) · [开发者文档](https://type-omega.github.io/TypeOmega-Dev-Doc/)

</div>

> **积极开发中。** **Type 0**（`0.0 First Fire` → `0.9 Fusion`）现已开放测试，采用单一统一模式。下一个里程碑是完整的生存流程测试。

## 特色之处

- **扩展卡尔达肖夫进度：** 从 **Type 0**（行星级：Primitive → Steam → HV）一路攀升至 **Type I–IV** 乃至 **Type Ω**（后 MAX 时代）。**卡尔达肖夫指数仪（`K`）** 实时追踪团队的持续发电量，上限由里程碑巨型结构（Type 0 中的 National Dispatch Center、Cosmodrome、HV Tokamak）与太空探索（Type 0 前往月球；火星开启 Type I）解锁。
- **中等节奏，硬核化学：** Monifactory 式的推进节奏，搭配完整的工业化学产线（木材干馏、石灰窑、氯碱、拜耳法 + 霍尔-埃鲁法、接触法、哈伯法、索尔维法等），移除了单步捷径。
- **工厂优先，零生存/魔法门禁：** 没有饥饿、刷怪、地牢或魔法进度限制——只有巨型工厂、AE2、Nexus 无线能源与太空探索。
- **三语配方校验任务：** FTB Quests 同时生成英文、葡萄牙语（`pt_br`）和简体中文（`zh_cn`），并与导出的真实配方校验。校验器会为标记为 beta 的章节报告可达性说明。

## 链接

| 游玩 | 贡献 |
| --- | --- |
| 📦 [Releases（客户端与服务端）](https://github.com/Type-Omega/TypeOmega/releases) | 🐞 [提交新 Issue](https://github.com/Type-Omega/TypeOmega/issues/new/choose) |
| ☀️ [Nightly 构建](https://github.com/Type-Omega/TypeOmega/releases/tag/nightly) | 📱 [提交新 Issue（移动版）](https://github.com/Type-Omega/TypeOmega/issues/new?template=mobile_bug.yml) |
| 📱 [在 Android 上游玩](https://github.com/Type-Omega/TypeOmega/blob/main/docs/MOBILE.md) | 🧹 [所有未关闭的 Issue](https://github.com/issues?q=is%3Aopen+is%3Aissue+org%3AType-Omega) |
| 🗺️ [路线图](https://github.com/Type-Omega/TypeOmega/blob/main/ROADMAP.md) | 🛠️ [所有未关闭的 Pull Request](https://github.com/pulls?q=is%3Aopen+is%3Apr+org%3AType-Omega) |
| 📖 [GTNA Wiki](https://type-omega.github.io/GregTech-Nexus-Addon/) | 📘 [贡献指南](https://github.com/Type-Omega/.github/blob/main/CONTRIBUTING.md) |
| 💬 [Discord](https://discord.gg/TW5vugknk5) | 📗 [开发者文档](https://type-omega.github.io/TypeOmega-Dev-Doc/) |
| 🖥️ [服务端下载](https://github.com/Type-Omega/TypeOmega/releases/latest) | 🪶 [Maven](https://github.com/Type-Omega/maven) |
| | 📜 [行为准则](https://github.com/Type-Omega/.github/blob/main/CODE_OF_CONDUCT.md) · 🤖 [AI 政策](https://github.com/Type-Omega/.github/blob/main/AI_POLICY.md) |

## 项目列表

**整合包**

| 仓库 | 说明 |
| --- | --- |
| [TypeOmega](https://github.com/Type-Omega/TypeOmega) | 整合包本体：配置、KubeJS、任务、清单与发布构建 |

**模组**（Forge 1.20.1）

| 仓库 | 说明 |
| --- | --- |
| [TypeOmegaCore](https://github.com/Type-Omega/TypeOmegaCore) | 核心模组：Type Omega 进度、卡尔达肖夫指数仪、化学产线、Steam/HV 机器与里程碑巨型结构 |
| [GregTech-Nexus-Addon](https://github.com/Type-Omega/GregTech-Nexus-Addon) | GTNA：大型多方块结构、按团队共享的 Nexus 无线能源/蒸汽网络、Nexus 终端与终局结构 |
| [TypeOmega-Lib](https://github.com/Type-Omega/TypeOmega-Lib) | 共享库：三语文本（`Tr`）、GTNH 风格多方块结构 tooltip 与插画配方界面、多方块模块以及 GameTest 扫描 |
| [PlanOmega](https://github.com/Type-Omega/PlanOmega) | 客户端可视化产线规划器、ojAlgo LP 求解器、线圈/并行材料清单及 GTCEu、GTNA、AE2、JEI、EMI 产线审计工具 |
| [AscensionOptimizer](https://github.com/Type-Omega/AscensionOptimizer) | 面向 Forge 1.20.1 整合包的实测性能优化（GTCEu 覆盖板、EMI 延迟多方块预览、可配置出生点区块）；可独立用于任何整合包 |

**基础设施与文档**

| 仓库 | 说明 |
| --- | --- |
| [TypeOmega-Dev-Doc](https://github.com/Type-Omega/TypeOmega-Dev-Doc) | 开发者文档：愿景、电压等级、系统、已批准决定与环境搭建 |
| [maven](https://github.com/Type-Omega/maven) | 组织模组的 Maven 仓库，从 Releases 自动同步 |
| [.github](https://github.com/Type-Omega/.github) | 本组织主页、组织政策及 Issue/PR 模板 |

*已归档：* [Agronomica](https://github.com/Type-Omega/Agronomica)。
