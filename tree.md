# 目录结构说明

> 本文件只做导航，不复述规则；状态口径与权威分工见 [`AGENTS.md`](AGENTS.md)。

```
foray_docs/
├── README.md                        总索引与相关仓库
├── AGENTS.md                        AI Agent / 协作者入口（权威、状态用语、硬规则）
├── tree.md                          本文件：目录结构与按问题找文档
├── algorithm_structure.md           目标架构：分层、L6 平行、世界模型、契约候选、离线闭环
├── repository_structure.md          目标仓拓扑：切割、依赖、协作、迁移路径、落地状态
├── package_naming.md                软件包命名唯一权威（四段式、词典、namespace/include、迁移）
├── interface_contract.md            公共契约治理唯一权威（准入、兼容、版本、退役、模板）
├── naming.md                        仓名/节点/风格唯一权威（含 P4 历史）
├── diesel_naming_migration.md       P4 命名迁移历史记录与回执
├── diesel_2027_traceability.md      D01–D22 追溯矩阵（证据、落点、状态、后续）
└── dual_stream_disentanglement.md   视觉识别专题调研（候选，不构成接口冻结）
```

---

## 按问题找文档

| 你想知道 | 看哪份 | 章节 |
|---|---|---|
| AI/协作者怎么读、改文档前查哪个权威、哪些状态词不能混用 | [`AGENTS.md`](AGENTS.md) | 全文 |
| D01–D22 的原始证据、落点、执行状态与后续 | [`diesel_2027_traceability.md`](diesel_2027_traceability.md) | §2 矩阵 |
| 整体分几层、各层职责 | [`algorithm_structure.md`](algorithm_structure.md) | §1 目标分层骨架 |
| L6 为什么平行、L5 安全为什么独立 | [`algorithm_structure.md`](algorithm_structure.md) | §1.3、§1.4 |
| 世界模型怎么形成 | [`algorithm_structure.md`](algorithm_structure.md) | §3 世界模型与态势闭环 |
| 自主控制接口与 RL 输出放在哪 | [`algorithm_structure.md`](algorithm_structure.md) | §4 自主控制接口（未冻结） |
| 开火授权、IFF、延迟预算 | [`algorithm_structure.md`](algorithm_structure.md) | §5 安全语义 |
| 接口契约有哪些候选、哪些被移出 2027 | [`algorithm_structure.md`](algorithm_structure.md) | §6.1、§6.3 候选；§6.2 机间（范围外） |
| RL / 对局仿真 / 离线开发闭环 | [`algorithm_structure.md`](algorithm_structure.md) | §8 离线开发闭环 |
| 仓库怎么切、依赖与安全权限怎么分 | [`repository_structure.md`](repository_structure.md) | §0–§3、§6.5 |
| 版本怎么锁 | [`repository_structure.md`](repository_structure.md) | §5 版本锁定 |
| 分支 / 提交 / 评审 / CI 规范 | [`repository_structure.md`](repository_structure.md) | §6.1–§6.4 |
| 从现状怎么过渡、目标三仓建了吗 | [`repository_structure.md`](repository_structure.md) | §8 迁移路径、§10 落地状态 |
| 系统为什么叫 Diesel、哪些仓改过名、批次与回执 | [`diesel_naming_migration.md`](diesel_naming_migration.md) | §0–§4、§7（P4 历史记录） |
| 仓名、节点名、话题 / tf、代码风格怎么定 | [`naming.md`](naming.md) | §2、§3、§5 |
| 新软件包怎么命名、四段式与词典、CMake/namespace/include | [`package_naming.md`](package_naming.md) | §2–§8、§9、§10 |
| 公共契约怎么申请、兼容性/版本/破坏性变更、如何退役 | [`interface_contract.md`](interface_contract.md) | §2–§13、§14、§15–§16 |
| 旧视觉契约退役到哪一步、哪些不能声称已完成 | [`interface_contract.md`](interface_contract.md) | §14.3–§14.4；矩阵 D02/D06 |
| Phase 2 要同步哪些外仓与组织工程 | [`diesel_2027_traceability.md`](diesel_2027_traceability.md) | §5 Phase 2 待办 |
| 灯条颜色与图案为什么不能同时学到 | [`dual_stream_disentanglement.md`](dual_stream_disentanglement.md) | §1 问题拆解 |
| 双流 / 多输入网络怎么搭、怎么融合 | [`dual_stream_disentanglement.md`](dual_stream_disentanglement.md) | §3 方案设计 |
| 4:2:0 一致性、颜色交换、属性头怎么训 | [`dual_stream_disentanglement.md`](dual_stream_disentanglement.md) | §4 训练与数据 |
| 怎么用消融证明改动有效 | [`dual_stream_disentanglement.md`](dual_stream_disentanglement.md) | §5 实验计划 |

---

## 文档关系

```
AGENTS.md                          协作入口（权威分工、状态用语、硬规则；不另立技术规范）
        │
README.md / tree.md                导航（本文件只索引，不复述规则）
        │
        ├── algorithm_structure.md      目标架构（规范；未落地）
        ├── repository_structure.md     目标仓拓扑（规范；未落地）
        ├── package_naming.md           软件包命名唯一权威
        ├── interface_contract.md       公共契约治理唯一权威
        ├── naming.md                   仓名/节点/风格唯一权威（含 P4 历史）
        ├── diesel_2027_traceability.md  证据 → 落点 → 状态 → 后续（只追溯，不制规范）
        ├── diesel_naming_migration.md   P4 历史记录与回执（不是现行包名/仓拓扑规则）
        └── dual_stream_disentanglement.md  视觉识别专题调研（候选）
```

> 目标三仓 `diesel_autonomy`、`diesel_teleop`、`diesel_safety` 尚未创建或更名；
> 当前实际存在的是 `diesel_decision`。详见 [`diesel_2027_traceability.md`](diesel_2027_traceability.md) D21。
