# AGENTS.md — Foray Docs 协作入口

> 适用对象：AI Agent 与协作者（下称“协作者”）。本文件只规定**怎么读、怎么改、怎么报状态**，
> 不新增技术规范；技术规则只在各自的唯一权威中定义。基线：Diesel 2027 Phase 1（D01–D22），
> 原始证据、落点与执行状态见 [`diesel_2027_traceability.md`](diesel_2027_traceability.md)。

## 1. 开始工作前

1. 用 [`README.md`](README.md) / [`tree.md`](tree.md) 定位文档。
2. 按下面的「唯一权威分工」找到主题对应的那一份文档；不要从历史迁移记录、旧公告或旧提案里推导现行规则。
3. 先看该文档头部的状态、适用范围与「不表示已完成」的边界；需要判断目标有没有落地时，查追溯矩阵。
4. 修改落点后，同步检查引用、导航与追溯矩阵；跨出本仓写集的事项只记录、不直接实施。

## 2. 唯一权威分工

| 主题 | 唯一权威 | 不要在这里找 |
|---|---|---|
| 目标分层、模块职责、L6 平行、L5 安全、L4/L3/L2/L1、契约候选、安全语义、离线闭环 | [`algorithm_structure.md`](algorithm_structure.md) | 仓拓扑细则、包名规则、契约治理流程 |
| 仓拓扑、切割判据、依赖方向、构建/运行权限、开发基线、分支与旧分支、评审/CI、工作空间、迁移路径、落地状态 | [`repository_structure.md`](repository_structure.md) | 软件包具体命名语法、公共契约字段规则 |
| 软件包命名：四段式 `diesel_<family>_<role>_<domain>`、family/role/domain 词典、包目录、CMake project、namespace、include、ROS 类型路径、存量迁移、未来 CI 检查 | [`package_naming.md`](package_naming.md) | Git 仓名、系统名、ROS 节点名、公共契约治理 |
| 公共契约治理：准入、生产者/消费者/维护者责任、单一权威与同步、字段/时间语义、兼容性与版本、破坏性变更、退役、申请模板与检查清单 | [`interface_contract.md`](interface_contract.md) | 软件包命名语法、仓拓扑与分支规则 |
| 系统名 Diesel、Git 仓名、ROS 节点名、话题/tf、代码风格、P4 旧→新映射与历史 | [`naming.md`](naming.md) | 新软件包命名、公共契约治理、目标仓拓扑 |
| P4 命名迁移的批次、回执与当时状态 | [`diesel_naming_migration.md`](diesel_naming_migration.md)（历史） | 任何现行规则、目标包名或目标仓拓扑 |
| 视觉识别双流专题调研 | [`dual_stream_disentanglement.md`](dual_stream_disentanglement.md)（候选） | 已批准的接口、训练效果保证 |
| D01–D22 原始证据、落点章节、执行状态、旧规冲突、后续、Phase 2 待办 | [`diesel_2027_traceability.md`](diesel_2027_traceability.md)（只追溯） | 新的规范条文 |
| 文档导航 | [`README.md`](README.md) / [`tree.md`](tree.md) | 规范正文 |

- 同一主题只有一个权威；发现两处说法冲突时，先报告，由主题权威修订，其他位置改为链接。**禁止复制整段规则到多处**。
- 追溯矩阵只登记「证据 → 落点 → 状态 → 后续」，本身不制定规则；权威文档也不自证已通过验收。
- 仓名、软件包名、公共契约是三个主题，分别查 `naming.md`、`package_naming.md`、`interface_contract.md`，不要互相套用。

## 3. 状态用语（必须区分）

| 用语 | 含义 | 本仓例子 |
|---|---|---|
| **现行规范** | 已写入唯一权威、作为当前依据的规则；是否已实施看执行状态，不能由规则文本推出 | 四段式新包规则；公共契约七维兼容性评估；同层业务仓禁止直接构建依赖 |
| **现状** | 有日期、可核验的当前事实 | 现状 11 个上位机仓；`diesel_decision` 仍存在；10/11 仓有 `ci.yml` 文件、simulation workflows 404 |
| **历史** | 过去时点的记录，不约束新决策 | P4 仓名迁移批次与回执；`foray_*` 旧仓名在迁移记录中的历史引用 |
| **目标** | 已裁定方向，但尚未落地/未排期 | `diesel_autonomy`、`diesel_teleop`、`diesel_safety` 三仓；L2 暂空；同层禁构建校验进 CI |
| **迁移** | 方向已定，存量尚未迁完 | 历史迁移文档中的旧包名；旧视觉契约退役清理；D04 `diesel_interfaces` 旧分支清点 |
| **候选 / 提案** | 未获裁决，不得当规范，也不得称为已冻结 | 未冻结的接口字段/频率/阈值；RFC 消息候选；专项研究结论 |
| **待定** | 明确尚未裁决，需另行评审 | autonomy/teleop 共享职责的归属；安全运行时实现细节 |

> 不得把「目标」写成「现状」，不得把「迁移中」写成「已完成」，不得把「候选」写成「已冻结」。
> 没有当前证据时，不写「已创建」「已更名」「已部署」「已退役完成」「已通过评审」。
> D21/D22 等目标裁决只确定方向与命名，不表示目标仓已建、已有包或已发版。

## 4. 硬规则

1. **单一权威**：改规则只改上表的主题权威，其他文档、README、注释改为引用；不改其他文档来“保持一致”。
2. **不虚构历史、不改历史**：P4 记录、旧公告、未合并提案保持原貌；旧称按「合法历史 / 当前真实待迁 / 错误现行规则 / 未裁决提案」区分，不做全局替换或删除。
3. **仓与包分离**：Git 仓保留业务语义名；一仓可有多个 ROS 包，仓根不必是 ROS 包。不要把 `diesel_decision` 写成 `diesel_autonomy`，也不要为未建目标仓生成链接。
4. **只写本仓**：不修改其他仓库、`.github`、CI 工作流、业务实现或历史迁移正文；本阶段禁止新建/改名仓库、删除历史分支、实际移除旧视觉契约、部署 CI、冻结候选。需要外仓同步的事项只登记为 Phase 2 待办。
5. **基线随仓不同**：`diesel_interfaces` 以最新 `origin/dev` 为唯一开发基线（D03），不整体继承历史功能分支；`foray_docs` 是文档仓，直接 `main` 提交/PR，不套用三级分支。
6. **不绕过评审与不越权提交**：实现者不得把自己的改动标成“评审通过”；独立评审/验收由非实现者完成。本地暂存与提交由本轮指定的集成者统一执行，其他协作者不自行提交、推送或改写历史；禁止强推与破坏性 Git 操作。
7. **不新增无依据文件**：没有原始证据或明确授权，不新增计划/提案文件；跨范围事项写入追溯矩阵 §5。
8. **旧视觉契约的边界**：本轮只完成方向、通知与文档边界；`Observation`、`ObservationArray`、`TrackedTarget`、视觉侧 `WorldSnapshot`、`GimbalCommand` 的退役清理未完成。L4 世界模型设计基线（设计基线，非已冻结公共契约）与决策内部同名 `WorldSnapshot` 不是旧视觉公共契约，不随其退役（见 [`algorithm_structure.md`](algorithm_structure.md) §1.6、[`interface_contract.md`](interface_contract.md) §14.3）。
9. **候选不冻结**：候选字段、频率、阈值、RFC 公共消息与未关闭提案，未经裁决不得写成规范或冻结；E20 后续模块反馈只作为有范围的自述/实施证据，不改写 E1/E2 裁决。
10. **D11 边界**：机器人之间直接通信（X5、`diesel_comms`、跨机器人同步、`SENTRY_SHARED`、机间态势协议）移出 2027 工程范围，但相关职责不删除、不否定；机内通信、上下位机通信与裁判接入不受影响，也不把它写成赛规或法律结论。

## 5. 修改流程与自检

1. 找到主题权威与章节；如果只是引用错误，改引用，不动权威正文。
2. 若改动影响裁决/状态：在追溯矩阵对应行更新执行状态、旧规冲突、后续与核验点；不得提前填“通过”。
3. 全文搜索旧称、旧章节号、旧承诺（如“三份必须优先冻结的契约”“CI 模板”“包名权威在 naming”）是否残留。
4. 手查相对链接与 §章节号；本仓没有文档构建/自动 CI，**不得声称 CI 通过**。
5. 运行：

```bash
git diff --check
python3 -B -c "from pathlib import Path; s=Path('diesel_2027_traceability.md').read_text(encoding='utf8'); assert all(f'D{i:02}' in s for i in range(1,23)); assert all(x in s for x in ['7804655703','7805074688']); assert Path('AGENTS.md').read_text(encoding='utf8').strip()"
```

6. 报告改动路径、验证命令与观察结果；验收/评审由独立角色记录，不由实现者自评。

## 6. 当前已知边界（2026-12-19 核验；2026-12-24 收尾复核与合并后回读）

> **2026-12-24 收尾复核与合并后回读**：PR #23 已合入 `diesel_interfaces` 的 `dev`（merge `91e061c`，2026-12-20）；收尾 PR #26（`diesel_interfaces`，merge `8f61fae`）、#6（`foray_docs`，merge `4eb3b10`）、#44（`.github`，merge `91af4b3`）与 PR #7（`diesel_interfaces`，merge `fe4a1bb`）均已合入（2026-12-24）；`.github` 的 `CONTRIBUTING.md` 已同步；D06 下游确认/组织记录与 D04 旧分支确认仍未完成，由跟踪 Issue #27/#28 承接；#21 与 PR #24（`feat/vision-target-messages`）为新增目标态势线，远端另有 `feat/autonomy-intent` 新分支，均不在 E1 旧视觉/D04 旧线清单内。§4 硬规则 4 与 8 的规则正文原样保留，继续作为 Phase 1 约束；Phase 2 已发生 `diesel_interfaces` 仓内旧视觉在役移除（见下），规则修订另行立项。

- **仓**：11 个 `diesel_*` 上位机仓存在，`diesel_decision` 仍是实际仓；`diesel_autonomy`、`diesel_teleop`、`diesel_safety` 尚未创建/更名。目标三仓在 README 只以文本标注，不提供链接。
- **旧视觉契约**：退役方向已裁决并发出通知；`diesel_interfaces` 仓内旧视觉在役定义/生成/构建已随 PR #23（`91e061c`，2026-12-20）移除；全范围核查、下游迁移确认与跨仓文档清理**未完成**（D06 未完成）。不得写“已退役完成”或“全下游已迁移”。
- **D03/D04**：`diesel_interfaces` 的 `origin/dev` 已通过 PR #23（`91e061c`，2026-12-20）落三包结构与 `dev` 基线；其他仓按 D03 的迁移未完成。**D04 仅针对 `diesel_interfaces` 旧工作分支**：旧线清单公告已发（7 条旧线，2026-12-19）；其中 PR #7（head `docs/robolink-status-accuracy`）已于 2026-12-24 合入 `dev`（merge `fe4a1bb`），其余旧线截至 2026-12-24 无负责人/备份确认回复，备份/停用未执行（E1 所列线索：`feat/vision-msgs`、`feat/robolink-rebase`；远端另有 `feat/autonomy-intent`、`feat/vision-target-messages` 新线，不在 D04 旧线清单）。
- **其他仓旧分支待核（不属于 D04）**：`diesel_navigation` 的 `dev-rz` 等线索独立记录、须另行核验，不据此停用（见 `repository_structure.md` §6.1、§10；追溯矩阵 §5 第 9 项）。
- **D13–D20**：新包强制四段式，存量包仍按旧式登记、下一次破坏性版本迁移；没有全组织一次性重命名；未来 CI 检查未部署。
- **D21**：`diesel_decision` → `diesel_autonomy` 的更名、`diesel_teleop` 与 `diesel_safety` 的创建/安全门迁移均未执行。
- **组织工程**：`.github` 的 `ci-template.yml` 已删除，当前无 `namespace-guard`/`style-config` 作业；`CONTRIBUTING.md` 已按 Phase 2 同步（[PR #44](https://github.com/ZQU-Foray/.github/pull/44) 合入 `main`，merge `91af4b3`，2026-12-24；追溯矩阵 §5 第 1 项完成）。不得把旧包名/CI 模板叙述当现行规则。
- **候选**：E20 后续讨论中的字段/频率/阈值、未关闭的接口提案与 RFC 候选均未冻结；以 `interface_contract.md` §6.3 与追溯矩阵为准。

## 7. 发现跨范围问题

不要直接修改其他仓库、`.github`、CI 或业务实现。把证据、影响与建议写入
[`diesel_2027_traceability.md`](diesel_2027_traceability.md) §5 Phase 2 待办，并在本轮报告中说明；
若涉及规范冲突，报告主题权威的裁决者，不自行新增第二套规则。
