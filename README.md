# Foray 技术文档

> 肇庆学院 Foray 战队 · RoboMaster
> 远端仓库：[`ZQU-Foray/foray_docs`](https://github.com/ZQU-Foray/foray_docs)
>
> Diesel 2027 Phase 1 文档基线（D01–D22）。文中「目标」「迁移」「候选」不等于已经落地；
> 逐项证据、落点与执行状态见 [`diesel_2027_traceability.md`](diesel_2027_traceability.md)。

---

## 文档

| 文档 | 状态 | 内容 |
|---|---|---|
| [AGENTS.md](AGENTS.md) | 协作入口 | AI Agent 与协作者的阅读顺序、唯一权威分工、状态用语、硬规则与修改检查 |
| [diesel_2027_traceability.md](diesel_2027_traceability.md) | 追溯（只索引，不制规范） | D01–D22 的原始证据、落点章节、执行状态、旧规冲突、后续与验收核验点 |
| [algorithm_structure.md](algorithm_structure.md) | 规范（目标架构；迁移未完成） | 分层骨架、L6 平行与 L5 安全、世界模型、契约候选、离线开发闭环 |
| [repository_structure.md](repository_structure.md) | 规范（目标拓扑；迁移未完成） | 仓拓扑、切割判据、依赖与安全权限、协作、迁移路径、落地状态 |
| [package_naming.md](package_naming.md) | **软件包命名唯一权威**（新包强制，存量渐进） | 四段式 `diesel_<family>_<role>_<domain>`、ROS/纯协议词典、CMake/namespace/include/类型路径、迁移与未来 CI 检查 |
| [interface_contract.md](interface_contract.md) | **公共契约治理唯一权威**（退役未完成） | 契约准入、单一权威与同步、兼容性/版本/破坏性变更、退役流程、申请模板与检查清单 |
| [naming.md](naming.md) | **仓名/节点/风格唯一权威**（含 P4 历史） | 系统名 Diesel、Git 仓名、ROS 节点名、话题/tf、代码风格、P4 旧→新映射与历史 |
| [diesel_naming_migration.md](diesel_naming_migration.md) | 历史（P4 迁移记录与回执） | 战队名 `Foray` 与系统名 `Diesel` 的边界、仓名/存量包名/C++ namespace 改名批次与验收 |
| [dual_stream_disentanglement.md](dual_stream_disentanglement.md) | 调研专题（候选，不构成接口冻结） | 灯条颜色 × 图案的任务解耦、非对称双流、训练路径与消融方案 |

**阅读顺序**：先读 [`AGENTS.md`](AGENTS.md) 了解权威与状态用语，再用 [`algorithm_structure.md`](algorithm_structure.md) 建立目标结构、[`repository_structure.md`](repository_structure.md) 了解仓如何分工落地；视觉识别方向直接看 [`dual_stream_disentanglement.md`](dual_stream_disentanglement.md)。

**动手前查权威**：软件包命名看 [`package_naming.md`](package_naming.md)，公共契约与旧视觉退役看 [`interface_contract.md`](interface_contract.md)，仓名/节点名/代码风格看 [`naming.md`](naming.md)。各主题只有一个权威，不要从历史迁移文档或其他旧叙述推导现行规则。

---

## 相关仓库

| 仓库 | 说明 |
|---|---|
| [`ZQU-Foray/.github`](https://github.com/ZQU-Foray/.github) | 组织默认文件：贡献指南、Issue / PR 模板；CI 模板已删除。CONTRIBUTING 中的旧仓名/旧包名与旧 CI 叙述已按 Phase 2 同步（[PR #44](https://github.com/ZQU-Foray/.github/pull/44)，2026-12-24；见追溯矩阵 §5） |
| [`ControllerCode`](https://github.com/ZQU-Foray/ControllerCode) | 电控代码：MC02 (H723) 与官方 C 板 (F407) |

**上位机自研仓（现状 11 仓）**（结构见 [`repository_structure.md`](repository_structure.md) §2）：

[`diesel_interfaces`](https://github.com/ZQU-Foray/diesel_interfaces) ·
[`diesel_platform`](https://github.com/ZQU-Foray/diesel_platform) ·
[`diesel_localization`](https://github.com/ZQU-Foray/diesel_localization) ·
[`diesel_vision_frontend`](https://github.com/ZQU-Foray/diesel_vision_frontend) ·
[`diesel_vision_backend`](https://github.com/ZQU-Foray/diesel_vision_backend) ·
[`diesel_navigation`](https://github.com/ZQU-Foray/diesel_navigation) ·
[`diesel_decision`](https://github.com/ZQU-Foray/diesel_decision) ·
[`diesel_robots`](https://github.com/ZQU-Foray/diesel_robots) ·
[`diesel_ws`](https://github.com/ZQU-Foray/diesel_ws) ·
[`diesel_ml`](https://github.com/ZQU-Foray/diesel_ml) ·
[`diesel_simulation`](https://github.com/ZQU-Foray/diesel_simulation)

> 2027 目标三仓 `diesel_autonomy`（由 `diesel_decision` 更名迁入）、`diesel_teleop`（取代拟议名 `diesel_control`）、`diesel_safety` 是**规划中的新建/更名，尚未创建或更名**，因此不提供链接。当前实际存在的是 `diesel_decision`；目标关系见 [`repository_structure.md`](repository_structure.md) §0.3、§2.3 与 [`algorithm_structure.md`](algorithm_structure.md) §0.3。

> 上位机各仓已于 **2026-11-12** 完成仓名统一为 `diesel_*` 的 P4 迁移，旧 `foray_*` URL 由 GitHub 重定向；迁移批次与回执见 [`diesel_naming_migration.md`](diesel_naming_migration.md)，仓名与职责见 [`repository_structure.md`](repository_structure.md) §2。P4 的仓名与当时包名记录不表示 D13–D20 四段式包名已实施——存量包按 [`package_naming.md`](package_naming.md) §10 在下一次破坏性版本迁移。

---

## 贡献

遵循组织[贡献指南](https://github.com/ZQU-Foray/.github/blob/main/CONTRIBUTING.md)。

> 本仓属于**文档类仓库**（以 Markdown / 配置为主、不含构建产物），
> 按组织规范**不需要三级分支模型**——直接在 `main` 上提交、直接 PR 到 `main`。
> 贡献指南中仍有旧的 `foray_*` 仓名、旧包名与已删除 CI 模板的叙述；它们属 Phase 2 同步项，
> 不作为本仓现行规则。Phase 1 的包名、公共契约与追溯分别以
> [`package_naming.md`](package_naming.md)、[`interface_contract.md`](interface_contract.md)、
> [`diesel_2027_traceability.md`](diesel_2027_traceability.md) 为准。
