# 仓库结构

> 上位机软件的仓库划分、依赖方向、版本锁定与协作规范。
> 配套：[`algorithm_structure.md`](algorithm_structure.md)（算法结构）。
> **状态说明**：本文目标态、新建/更名仓、分支处置与 CI 检查均为治理目标或迁移计划，不等于已执行；现状核验与证据见 §10。仓库与软件包不是一一对应：仓名规则见 [`naming.md`](naming.md)，包名见 [`package_naming.md`](package_naming.md)。

> **专题权威入口（本文只引用，不复制规则）**：
> - 代码风格与标识符/namespace/include 根：[`naming.md`](naming.md)
> - 软件包命名与迁移（新包强制、存量渐进）：[`package_naming.md`](package_naming.md)
> - 公共接口契约准入、版本兼容与退役：[`interface_contract.md`](interface_contract.md)
> - 系统名与 Git 仓名：[`naming.md`](naming.md)；命名迁移历史回执：[`diesel_naming_migration.md`](diesel_naming_migration.md)（仅历史，不作现行规则）
> - 旧分支处置：本文 §6.1（D04 仅针对 `diesel_interfaces`）
> - 视觉旧契约退役与公共契约治理：[`interface_contract.md`](interface_contract.md) §14；候选研究参考：[`dual_stream_disentanglement.md`](dual_stream_disentanglement.md)（视觉识别双流专题调研，非退役或契约规则依据）

---

## 0. 仓拓扑（现状 / 目标 / 迁移 / 待定）

### 0.1 图例

| 符号 | 关系 | 含义与边界 |
|---|---|---|
| `──▶` | **构建依赖** | package/仓之间的编译、链接或构建声明；跨层只许向下，**同层业务实现仓之间禁止直接构建依赖（D10）** |
| `──X2──▶` | **公共类型依赖** | 依赖 `diesel_interfaces` 的公共契约类型；不算依赖某个业务实现仓，任何层可用；接口仓零自研实现依赖 |
| `┄┄▶` | **运行时数据** | topic/service/action 等运行期通信，不产生编译/链接关系；必须经标准接口或公共契约，不得用业务仓私有头文件/内部实现类型替代 |
| `┄pin┄▶` / 装配 | **发布与装配** | 元仓 pin commit 或 `diesel_robots` 装配根启动/配置引用；不是构建依赖 |
| `━━▶` | **运行时安全权限** | L5 `diesel_safety` 的安全许可/仲裁、开火授权语义；独立仓/独立进程、不可绕过，不由层级或构建依赖推导（D08） |
| — | **仓库权限** | CODEOWNERS、team 写权限、分支保护与评审权限，属于仓库治理，不是运行时安全权限（见 §6.3/§7.3） |

### 0.2 【现状】（2026-12 核验）

```
diesel_ws（元仓；.repos pin commit；集成 CI 未部署；整机 tag 未产生（M6，目标））
  ┆pin/装配引用（各仓 pin commit；不是构建依赖）
  ├─┆→ diesel_robots          R 装配根 + 地图资产
  ├─┆→ diesel_decision        现状 L5（含安全门/横向协同/临时对局仿真）【目标拆分见 §2.3】
  ├─┆→ diesel_vision_backend  L4
  ├─┆→ diesel_navigation      L4
  ├─┆→ diesel_vision_frontend L3
  ├─┆→ diesel_localization    L3
  ├─┆→ diesel_platform        L1 + 现状“L2-HAL”叙述（目标：L2 暂空、I/O 抽象留平台内）
  ├─┆→ diesel_interfaces      X2
  ├─┆→ diesel_ml              T（离线工具）
  ├─┆→ diesel_simulation      META（仿真验收环境）
  └─┆→ 第三方 fork（pin）

构建方向（现状文档口径；实际以各仓 .diesel-layer 与 CI 为准，本轮未逐仓审计）：
  各业务实现仓 ──▶ diesel_platform ──X2──▶ diesel_interfaces
  各业务实现仓 ──X2──▶ diesel_interfaces
运行时数据（现状；旧视觉契约按 D02 退役中）：
  diesel_vision_frontend ┄┄▶ diesel_vision_backend ┄┄▶ diesel_decision
```

**现状边界**：现有仓中尚无 `diesel_autonomy`、`diesel_teleop`、`diesel_safety`；`diesel_decision` 仍存在且文档仍将其描述为 L5 决策层，不能当作已拆分完成。旧视觉契约的退役尚未完成，退役规则与当前状态见 [`interface_contract.md`](interface_contract.md) §14。

### 0.3 【目标】2027 Phase 1 仓拓扑（规范目标；未落地）

```
diesel_ws（元仓；pin 全部仓与第三方；整机 tag；无业务代码）
  ┆pin/装配引用（发布/部署关系，非构建依赖）
  ├─┆→ diesel_robots（R 装配根 + 地图资产；现状保留）
  │     ├─装配/启动→ diesel_autonomy      L6 自主控制【更名/拆分目标，未执行】
  │     ├─装配/启动→ diesel_teleop        L6 手动控制【新建，未建】
  │     ├─装配/启动→ diesel_safety        L5 安全许可与仲裁【新建独立仓/进程，未建】
  │     ├─装配/启动→ diesel_vision_backend L4（保留）
  │     ├─装配/启动→ diesel_navigation     L4（保留）
  │     ├─装配/启动→ diesel_vision_frontend L3（保留）
  │     ├─装配/启动→ diesel_localization   L3（保留）
  │     ├─装配/启动→ diesel_platform       L1（保留；含平台内 I/O 抽象）
  │     ├─装配/启动→ diesel_ml             T（保留；离线）
  │     └─装配/启动→ diesel_simulation     META（保留；验收环境）
  └─┆→ diesel_interfaces（X2；保留；混合多包；包名按 package_naming.md）

目标构建依赖（规范；CI 校验待落地）：
  各业务实现仓（L3/L4/L5/L6）──▶ diesel_platform ──X2──▶ diesel_interfaces
  各业务实现仓 ──X2──▶ diesel_interfaces
  同层业务实现仓之间：无 ──▶ 构建依赖（D10）
  diesel_autonomy ∥ diesel_teleop：无相互构建、启动、必经处理依赖（见 §6.5）；共享职责另审

目标运行时数据（示意；具体接口按 interface_contract.md 准入）：
  diesel_platform 传感器 ┄┄▶ 前端检测/定位 ┄┄▶ 视觉后端/导航 ┄┄▶ 自主/手动控制 ┄┄▶ 平台执行
  diesel_safety ━━ 安全许可/仲裁（不可绕过，运行时权限）━━▶ 控制/执行链的安全约束点

L2：暂空，不建正式层；diesel_platform 内的 I/O 抽象保留，不再作为第二套正式层级（§0.4；D09）。
```

**保留不删改的 X、装配、ML、仿真与工作空间**：`diesel_ws`（工作空间/元仓）、`diesel_robots`（R 装配）、`diesel_ml`（T 离线工具）、`diesel_simulation`（META 验收）、`diesel_interfaces`（X2）均保留；其他横切面处置见 §0.5。

### 0.4 【迁移】与【待定】

| 事项 | 状态 | 边界/证据 |
|---|---|---|
| `diesel_autonomy` / `diesel_teleop` / `diesel_safety` 建仓、更名或拆分 | **未执行**（迁移目标） | 2026-12 核验无这三仓；`diesel_decision` 仍存在；不得写成已落地 |
| L2 空、平台内 I/O 抽象保留 | **规则已定（§8 M4；D09）** | 不建正式 L2 层/仓；`diesel_platform` 保留平台内抽象；旧文“L1 + L2-HAL”为历史叙述 |
| 视觉旧契约退役（`Observation`、`ObservationArray`、`TrackedTarget`、视觉侧 `WorldSnapshot`、`GimbalCommand`） | **方向已裁决（D02），迁移未完成** | 只退役旧契约，不退役视觉业务；顺序与迁移按 [`interface_contract.md`](interface_contract.md) §14，迁移状态见 §8 M2；不得声称已清干净 |
| `diesel_interfaces` 混合多包 | **现状：已随 PR #23（`91e061c`，2026-12-20）落三包；其他仓多包/迁移未完成** | 一仓可含多个 package（D01）；`diesel_interfaces` 已落 `diesel_ros_interfaces_onboard`、`diesel_ros_interfaces_robolink`、`diesel_proto_codec_robolink` 三包；包名按 `package_naming.md`；仓名与包名分离（D15）；渐进迁移（D20）；不得自称全组织已重构 |
| 仓/包命名渐进迁移、旧分支 D04（仅 `diesel_interfaces`） | **待执行；本阶段只做文档记录** | 仓名见 `naming.md`；包名见 `package_naming.md`；`diesel_interfaces` 旧工作分支清点、备份、保留、标记停用，不删除、不改写历史；其他仓旧分支独立记录，不据此停用；旧分支处理不在本阶段执行 |
| `diesel_interfaces` 以最新 `origin/dev` 为唯一开发基线 | **规则已定（D03）** | 代码仓专属 `dev` 基线，不整体继承历史功能分支架构；不适用文档仓走 `main` 的例外 |
| 直接机间通信：X5、`diesel_comms`、跨机器人同步、`SENTRY_SHARED` 等 | **移出 2027 赛季范围（D11）；未来保留** | 不删除、不作为 2027 优先冻结/交付/建仓/拆分前提；非直接机间通信的裁判接入、机内通信、上下位机通信不受影响 |
| 自主控制与手动控制的共享职责 | **待定/另行评审** | 二者只保证平行边界；共享职责清单不在本文预设归属 |
| X1/X4 的落仓与归属 | **待定（保留职责）** | 保留语义；安全许可/仲裁已裁决归 L5 `diesel_safety`，其余归属另审 |
| CI 层/同层依赖校验、`.diesel-naming` 守卫 | **未部署** | 见 §6.4、§6.5、§6.6；不得声称已部署或“等 #8” |

### 0.5 横切面（保留）与范围

| 横切面 | 2027 目标处置 | 状态/落点 |
|---|---|---|
| X1 健康与降级监管 | 保留健康、心跳、诊断、急停硬路径与降级触发上报；不判定权限；安全许可/仲裁、开火授权、失效安全/降级仲裁归 L5 `diesel_safety` | 安全仓未建；其余落仓待定 |
| X2 接口契约 | 保留；公共契约准入/退役按 `interface_contract.md`；仓为 `diesel_interfaces`，混合多包；候选不自动冻结（见 `interface_contract.md` §6.3） | `diesel_interfaces` 已含三包（PR #23，`91e061c`，2026-12-20）；其他仓与旧文档迁移待完成 |
| X3 时间与同步 | 保留机内同步/新鲜度/TTL；跨机器人同步/时钟对齐移出 2027 范围（D11） | 机内能力保留；跨机器人未来 |
| X4 可观测与调参 | 保留；不因本次治理删除 | 落仓待定 |
| X5 分布式协同 | 直接机间通信全部为未来设计、2027 赛季范围外（D11）；非优先冻结 | 不建 2027 仓；保留设计 |
| R 装配 | `diesel_robots` 保留；新增/更名目标仓的装配由 R 承担（目标） | 现状保留；新仓未建 |
| T 离线工具 | `diesel_ml` 保留 | 现状保留 |
| META 仿真 | `diesel_simulation` 保留 | 现状保留 |
| 元仓/工作空间 | `diesel_ws` 保留 | 现状保留 |

---

## 1. 切割判据

多仓还是单仓、切多细，由可复述的判据决定。

| # | 判据 | 含义 | 违反的后果 |
|---|---|---|---|
| **C1** | 接口 vs 实现 | 接口必须独立成仓，实现不得把接口私有化 | 跨队/跨兵种无法复用；接口变更引发全仓重编译 |
| **C2** | 变更率 | 变更率差异大的模块不共仓 | 高频仓的提交历史淹没稳定仓；review 负担错配 |
| **C3** | 团队边界（Conway） | 一个仓 = 一个 owner 小组 | 两人同改一个仓 → 频繁冲突、互相阻塞 |
| **C4** | 依赖重量 | 依赖重的（TensorRT/OpenCV vs PCL/Ceres）分开 | 所有人被迫装全套依赖；CI 时间爆炸 |
| **C5** | 复用范围 | 被多兵种复用的下沉；只服务单兵种的上浮 | 复用单元被兵种细节污染 |
| **C6** | 跨队共享需求 | 需共享给步兵/其他队的必须独立且稳定 | 权限无法细分；外部依赖你的私有结构 |

> **粒度结论：一个仓 = 一个团队角色 + 一个变更率档位。** 仓库是所有权/评审/发布边界，软件包是构建/安装边界；一仓可含多个 ROS 2 package（**混合多包**），二者不强制一一对应。包名与仓名分别以 [`package_naming.md`](package_naming.md) 与 [`naming.md`](naming.md) 为准（D01/D15/D20）。

**反模式**
- ❌ 每个 ROS 2 package 建一个仓 → 版本矩阵地狱
- ❌ 把测试、launch、config 拆出独立仓 → 它们属于装配根
- ❌ 为了「看起来整齐」按分层机械切仓 → 会切断团队边界

---

## 2. 起步期：11 仓（现状，2026-12）

一次切 14 个仓会杀死推进力。先立骨架，成熟后再拆。下表是**现状仓库与职责**；2027 目标新增/更名见 §2.3，**不代表已执行**。

> **命名**：上位机软件系统代号为 Diesel；仓名前缀、组织名 `ZQU-Foray`、fork 后缀、文档仓与下位机/门户仓的命名规则见 [`naming.md`](naming.md)；仓名迁移历史与回执见 [`diesel_naming_migration.md`](diesel_naming_migration.md)（历史）。本文目标仓名按 `diesel_*` 书写，历史名与远端改名状态见该历史回执。

| # | 仓库 | 层/面（现状） | 内容（现状；目标差异见 §2.3） | Owner | 变更率 |
|---|---|---|---|---|---|
| 1 | `diesel_interfaces` | **X2 契约** | 现状：三包骨架（`diesel_ros_interfaces_onboard`、`diesel_ros_interfaces_robolink`、`diesel_proto_codec_robolink`，各含 `package.xml`、`CMakeLists.txt`、`README.md`；PR #23，2026-12-20，尚未发布）及仓级 `scripts/gen_lower_link.py`、`tests/`（含三包布局测试）；`generated/` 仅有 lower_link 生成物（`lower_link.hpp`、`message_table.md`），`protocol/` 为 `lower_link.yaml`、`lower_link.md` 与候选稿 `robolink.md`；旧视觉 5 个 msg 与 `protocol/vision.yaml` 已删除；无归档副本；尚无 msg/srv/action 定义；裁判系统消息待迁入（M1，见 §10）。目标：混合多包承载机内公共契约与裁判系统消息，包名见 `package_naming.md`；机间态势协议属未来设计、2027 赛季范围外（D11） | 架构 | 极低 |
| 2 | `diesel_platform` | **L1**（平台内 I/O 抽象；L2 暂空） | 时间时钟 · 数学/滤波 · 参数系统 · 日志录制 · 错误码 + 平台内 I/O/HAL 抽象（底盘/云台/发射/串口/CAN/传感器封装） | 平台 | 低 |
| 3 | `diesel_localization` | **L3** | 定位服务（内置地图 + 激光配准）· 地图管理 · 配准残差动态物体检测 | 导航 | 高 |
| 4 | `diesel_vision_frontend` | **L3** | 目标检测前端：相机取流 · 多任务检测器（装甲板/后续目标）· PnP 几何 | 视觉 | 高 |
| 5 | `diesel_vision_backend` | **L4** | 视觉后端：多源融合 · 友军过滤 · 关联/EKF 跟踪 · 瞄准解算（旧视觉侧公共契约按 D02 退役中） | 视觉 | 高 |
| 6 | `diesel_navigation` | **L4** | 静态地图规划 · 动态障碍规避 · 全向控制器 | 导航 | 高 |
| 7 | `diesel_decision` | **现状 L5**（含安全门/横向协同/临时对局仿真） | 战术层(规则/RL) · 技能层 · 安全门 · 横向协同（直接机间通信为未来/2027 范围外）· 对局仿真（临时）；目标拆分见 §2.3 | 决策 | 高 |
| 8 | `diesel_robots` | **R + 地图资产** | 兵种装配根（`sentry_bringup` / `infantry_bringup`）· 参数 · 场地资产（LFS） | 集成 | 中 |
| 9 | `diesel_ws` | **元仓/工作空间** | `.repos` · 顶层文档 · 集成 CI（目标，未部署，见 §6.4） · 一键脚本。零业务代码 | 架构 | 极低 |
| 10 | `diesel_ml` | **T（离线工具层）** | 训练/数据/导出产线：抽帧 · 标注管理 · 小模型预标注 · 训练 · ONNX 导出 · 模型契约（原个人仓 `ctts` 迁入） | 视觉 | 中 |
| 11 | `diesel_simulation` | **META（仿真支撑）** | 交付可直接跑的世界：场地几何与在环世界（Fortress）· 机器人模型与 gz 桥 · 定位/寻址装配（point_lio + 定位服务）· 先验点云与清单契约 · 一键起整链 | 集成 | 中 |

> 2026-10-23 新增 `diesel_ml`：由个人仓 `ctts`（CNN Train Tools Set）迁入，保留原提交历史；
> 职责是模型产线（数据 → 标注 → 预标注 → 训练 → 导出 → 契约），实时推理仍在 `diesel_vision_frontend`。
> 因离线工具不属于 X2/L1–L6，其 `.diesel-layer` 声明为 `T`；成熟期各仓编号相应顺延。
>
> 2026-11-14 视觉前后端分家（**历史记录**）：原 `diesel_vision`（检测 + 融合）与原 `diesel_auto_aim`（自瞄）按「前端 = 检测、后端 = 融合 + 跟踪」
> 重划为 `diesel_vision_frontend`（L3，检测器住这里，持有 OpenCV / ONNXRuntime 重依赖）与
> `diesel_vision_backend`（L4，融合 + 跟踪 + 瞄准，只链 Eigen）。该段中旧视觉侧 `WorldSnapshot` 等公共契约已被 D02 裁决退役，退役规则与迁移状态见 [`interface_contract.md`](interface_contract.md) §14；不得把历史分家说明当作现行公共契约。
>
> 2026-10-30 新增 `diesel_simulation`（原 `foray_simulation`）：仿真器不是算法分层的一环，而是**算法链的验收环境**，
> 故层级声明为 `META`（与元仓同类、不参与层级序，依赖列表为空）。
> 它不实现定位/导航算法，只装配上游节点并给出可复现的场地与判据。

### 2.1 取舍清单

| 取舍 | 理由 |
|---|---|
| **平台内 I/O 抽象留在 `diesel_platform`；L2 暂空** | 2027 目标不设独立 L2 正式层/仓；平台仍保留平台内 I/O/HAL 抽象，不再称为“L2-HAL”作为第二套层级（§8 M4；D09）；视觉前端保持 L3，不为填补 L2 调整职责。避免把 I/O 抽象拆成额外仓与层级 |
| **`diesel_safety` 独立成仓（目标，未建）** | 安全许可/仲裁、开火授权语义、失效安全/降级仲裁必须在独立仓、独立进程且不可绕过；现状安全门仍在 `diesel_decision`，不得写成已独立（D08） |
| **`diesel_autonomy` 与 `diesel_teleop` 平行（目标）** | 自主与手动控制互不构成构建、启动或必经处理依赖；共享职责另行评审，不在仓结构中预设归属（见 §6.5）。当前仍只有 `diesel_decision` |
| **接口仓混合多包，不按 package 切仓** | 仓库是 owner/评审/版本边界，package 是构建/安装边界；一仓可含多个 package（D01），避免“每包一仓”的版本矩阵；包名按 `package_naming.md`，仓名与包名分离（D15），存量渐进迁移（D20） |
| **地图资产先放 `diesel_robots`（Git LFS）** | 地图随赛季变且是大文件（PCD 可达数十 MB）。起步期放装配根 + LFS 足够 |
| **`diesel_decision` 当前临时容纳对局仿真** | 对局仿真是离线工具、变更率高，长期应独立为 `diesel_battle_sim`（成熟期）；当前仍在 `diesel_decision`，`diesel_autonomy` 为更名/拆分目标；不把临时归属当目标形态 |
| **仿真世界与场地几何放 `diesel_simulation`，真机地图资产仍放 `diesel_robots`（LFS）** | 仿真器要交付「一条命令就能跑起来的世界」，世界与网格必须与代码同版本、可直接 diff 与复现；而真机用的是随赛季变的定位先验（PCD）与场地打包资产，体积大、频率高，仍归装配根 + LFS。两者不冲突：官方栅格同源，`diesel_simulation` 的 A5 断言（点云投影 vs 官方 PGM 的 IoU ≥ 0.90，实测 0.9331）保证仿真世界与真机地图是同一块场地 |

### 2.2 命名修正（已执行）

原仓名 `diesel_sentry_nav` 的语义是「**兵种_功能**」，隐含「哨兵专用」——而**导航恰恰要复用给步兵**，与复用目标直接冲突。

> **按领域命名为 `diesel_navigation`**（已改名），兵种差异移到 `diesel_robots/sentry_bringup`。
> 判据 C5：复用单元不得被兵种细节污染。

### 2.3 2027 目标新增/更名仓（未执行；截至 2026-12 均不存在）

| 目标仓 | 目标层 | 来源/动作 | 现状与约束 |
|---|---|---|---|
| `diesel_autonomy` | **L6 自主控制** | 由 `diesel_decision` 更名/拆分出自主控制 | **未更名、未拆分**；与 `diesel_teleop` 平行，无相互构建/启动/必经处理依赖；共享职责另审（见 §6.5） |
| `diesel_teleop` | **L6 手动控制** | 新建 | **未建**；与 `diesel_autonomy` 保持平行边界（见 §6.5） |
| `diesel_safety` | **L5 安全许可与仲裁** | 新建独立仓、独立进程 | **未建**；安全许可/仲裁、开火授权语义、失效安全/降级仲裁；不可绕过（D08） |
| — | **L2（暂空）** | 不建正式仓/层 | 平台内 I/O 抽象保留在 `diesel_platform`，不构成第二套正式层级（§0.4；D09） |

> `diesel_autonomy` 与 `diesel_teleop` 的**共享职责**清单另行评审，本文不预设其归属或接口；安全许可/仲裁归 `diesel_safety` 是已裁决边界，不是共享职责。
>
> 现有 `diesel_decision` 仍存在；不得将 §2 或旧文中的 `diesel_decision` 直接改称已建成的 `diesel_autonomy`。新增/更名仓的 scope、owner 与 package 命名在落地时按 `package_naming.md` 与评审确定。

---

## 3. 成熟期：+5 仓（编号接起步期 #11，故从 #12 起）

| # | 新增仓 | 从哪拆出 | 触发条件 |
|---|---|---|---|
| 12 | `diesel_field` | `diesel_robots` 的场地资产 | 地图资产体积/版本频率成为负担 |
| 13 | `diesel_comms` | `diesel_decision` 的机间协同 | **2027 赛季范围外（D11）**：直接机间通信（含 `diesel_comms`、跨机器人同步、`SENTRY_SHARED`）移出 2027 开发范围，保留未来设计，不作为本阶段拆分触发或交付；非优先冻结 |
| 14 | `diesel_battle_sim` | `diesel_decision` / 未来的 `diesel_autonomy` 的对局仿真 | 红队 RL 正式立项（成熟期；当前对局仿真仍在 `diesel_decision`） |
| 15 | `diesel_calibration` | `diesel_platform` / 各仓零散标定脚本 | 标定需要现场独立运行 |
| 16 | `diesel_debug` | 各仓的调试装配根 | 调试根数量膨胀 |

> **拆仓是「因为痛了才拆」，不是「因为整齐才拆」。** 每个新仓必须能回答「不拆会怎样」。
>
> 本表是成熟期候选，不表示 2027 交付承诺；`diesel_comms` 及直接机间通信已按 D11 移出 2027 赛季范围；`diesel_safety` 是 2027 目标仓（§2.3），不属于本表“成熟后拆分”。

---

## 4. 第三方依赖：fork 与 pin

### 4.1 命名规范

组织既有约定：**`<upstream>-foray-fork`**

| 组织现有 | 本项目需要 |
|---|---|
| `open_vins-foray-fork` | `point_lio-foray-fork` |
| `VINS-Fusion-foray-fork` | `livox_ros_driver2-foray-fork` |
| `ORB_SLAM3-foray-fork` | `small_gicp-foray-fork` |
| `RoboRTS-foray-fork` | `pb_omni_pid_pursuit_controller-foray-fork` |
| | `pb_nav2_plugins-foray-fork` |

### 4.2 处置表

| 类别 | 例子 | 处置 |
|---|---|---|
| 传感器驱动 | `livox_ros_driver2`、`hik_camera_ros2_driver` | fork 到组织下，pin commit |
| 状态估计 | `point_lio`、`small_gicp` | fork，pin 到**指定分支的 commit**（pb2025 用特制分支） |
| 规划控制插件 | `pb_omni_pid_pursuit_controller`、`pb_nav2_plugins` | fork，pin commit |
| ROS 官方 | `nav2_*`、`slam_toolbox`（仅离线建图） | apt 或源码 pin 版本 |

**硬规则**
- 仓库名必须是 `<upstream>-foray-fork`
- **不得依赖分支**（`main`/`dev` 会漂移）——必须 pin commit 或 tag
- **不修改上游代码**；必须改则 fork + 在 `decision.md` 记录 patch 内容与原因，并尽量上游化
- 任何 fork 都要在元仓 `.repos` 里可见，不允许「某台电脑上手动 clone 的版本」

---

## 5. 版本锁定

### 5.1 三层机制

| 层 | 机制 | 说明 |
|---|---|---|
| **仓级** | 语义化版本 + tag | 接口仓尤其严格：`v1.3.0` |
| **引用级** | 元仓 `.repos` **pin commit** | 不用分支，不用「大概最新」 |
| **整机级** | **元仓 meta tag** | 如 `sentry-2026-regional-v1.0.0`，内容 = `.repos` 快照 + 版本清单 |

**规则**
- 实现仓依赖接口仓时，**依赖 tag 而非分支**
- 每次比赛/里程碑打一个整机 tag
- 排障第一步：**确认场上跑的是哪个整机 tag**
- 公共接口准入至少需要一对真实跨仓生产者与消费者（D05）；版本兼容、废弃与退役规则见 [`interface_contract.md`](interface_contract.md)；候选消息不自动冻结（见 [`interface_contract.md`](interface_contract.md) §6.3）。

### 5.2 用 vcstool 而非 git submodule

| 方案 | 评价 |
|---|---|
| `git submodule` | 原生，但操作繁琐易错（子模块未初始化是新人第一大坑） |
| **`vcstool` + `.repos`** ✅ | SMBU 与 RMOSS 生态均采用（`dependencies.repos`）；对新手友好；一文件描述全部依赖 |

---

## 6. 分支、提交与协作

以组织 [`ZQU-Foray/.github`](https://github.com/ZQU-Foray/.github) 规范为准，本节只做必要追加。

### 6.1 分支

```
main          ← 稳定版本，经过测试与 Review
  └─ dev      ← 开发分支，所有更改在此分支调试
       └─ feat/xxx · fix/xxx · docs/xxx
```

- **代码仓**：所有 PR 的目标分支是 `dev`，不是 `main`。`main` 只承载里程碑级稳定快照
- 功能分支从 `dev` 切出，用 `git rebase dev` 同步上游
- **`diesel_interfaces` 的开发基线（D03）**：后续以最新 `origin/dev` 为唯一开发基线，不整体继承历史功能分支的架构；作为代码仓仍走 `dev`，不适用下述文档仓例外
- **文档类仓库例外**：以 Markdown / 配置为主、**不含构建产物**的仓（`.github`、`foray_docs`）**不需要三级分支模型**，直接在 `main` 上提交并 PR 到 `main`
- **旧分支处置（D04，仅适用于 `diesel_interfaces`）**：该仓旧工作分支先清点、备份（保留可恢复引用）、保留并标记停用，**不删除、不改写历史**；本阶段只做文档记录，不执行旧分支处理。其他仓的旧分支独立记录（如 `diesel_navigation` 的 `dev-rz`，状态见 §10），不据此停用，须另行核验

> 三级分支的价值在于隔离「可能构建失败的开发中代码」；文档没有构建产物，多一层 `dev` 只是多一次合并。

### 6.2 提交

- **Conventional Commits**：`feat` / `fix` / `docs` / `style` / `refactor` / `perf` / `test` / `chore`
- **scope 按仓库模块划分** → 每个仓定义自己的 scope 词表（见 §6.6）
- 按逻辑单元**小步提交**，不得一次性提交全部代码
- **禁止破坏性操作**：`reset --hard` / `push --force` / 非必要 `rebase`

### 6.3 评审分级

| 仓类型 | 基线 | 追加 |
|---|---|---|
| 所有仓 | ≥1 人 Review | — |
| 视觉 / 电控方向 | 建议**组长** Review | — |
| `diesel_interfaces` | ≥1 人 | **≥2 人 + 兼容性影响评估** |
| `diesel_ws` 的 `.repos` 变更 | ≥1 人 | **必须说明换版本理由** |

> 追加理由：接口仓与元仓的改动**影响面跨仓**，通用规范的「≥1 人」是为单仓开发设计的。接口版本兼容、废弃与影响评估的规则见 [`interface_contract.md`](interface_contract.md)（D12）；候选消息不自动冻结（见 [`interface_contract.md`](interface_contract.md) §6.3）。
>
> 本表是仓库评审权限（CODEOWNERS/分支保护），与运行时安全许可/仲裁权限分开：后者归 L5 `diesel_safety`，不由构建依赖或评审权限推导（见 §0.1/§6.5）。

### 6.4 CI（现状核验 + 目标；不冒称已部署）

**现状（2026-12 核验；Phase 1 不修改 CI）**

- 组织 `.github` 的 `#8` 曾合入，但后续 `#26` 删除了 14 个单仓工作流、`#27` 删除了 `ci-template.yml`。**当前没有 `ci-template.yml`，也没有 `namespace-guard` / `style-config` 作业**；不得再写“复用/等待 `ci-template.yml`”或“等 #8 落地”。
- 当前组织工作流目录中的可复用工作流为 `ci-ros2.yml`（ROS 2）、`ci-cxx.yml`（C/C++ lint）、`ci-lint-python.yml`（Python lint）、`ci-test-python.yml`（Python test），均为 `workflow_call`；另有 selftest。是否被各仓调用、调用后是否通过，本轮未逐仓验证。
- 逐仓核验（2026-12-19）：`diesel_interfaces`、`diesel_platform`、`diesel_localization`、`diesel_vision_frontend`、`diesel_vision_backend`、`diesel_navigation`、`diesel_decision`、`diesel_robots`、`diesel_ws`、`diesel_ml` 存在 `.github/workflows/ci.yml`；`diesel_simulation` 的 `.github/workflows` 返回 404。文件存在不代表 CI 有效、被触发或检查通过；不得写成每个仓都已部署 CI。

**目标（待落地；不在本阶段执行）**

| 仓/范围 | 目标 CI 内容 |
|---|---|
| 适用的代码仓 | 调用组织可复用工作流：C/C++ lint、Python lint/test、ROS 2 build/test（不再复制旧 `ci-template.yml`） |
| `diesel_interfaces` | 增加变更影响面检查（哪些仓依赖被改动的接口）+ 兼容性评审；接口版本/退役规则见 `interface_contract.md` |
| `diesel_ws` | **集成 CI**：按 `.repos` 拉全量 → 全量 build → 集成测试 |
| 依赖方向 | 层级/同层构建依赖校验（见 §6.5） |

> 以上均为目标，**尚未部署**；Phase 1 不改 `.github`、不改各仓 CI。

### 6.5 依赖方向、构建与运行权限分离

现状机制是仓根 `.diesel-layer` 声明层级（实际声明以各仓为准）；旧文所述 CI 校验**未全面部署**。目标规则如下（待 CI/评审落地）：

```
# .diesel-layer（示例；目标态另加同层构建依赖禁止）
layer: L3
depends_on_layers: [L1]
```

- `L(n)` **不得**构建依赖 `L(>n)`；跨层只许向下
- **同层业务实现仓之间禁止直接构建依赖（D10）**；例如 `diesel_autonomy` 与 `diesel_teleop` 互不构建依赖，且无相互启动、必经处理依赖（见 §6.5）
- 不得依赖装配根仓 `diesel_robots`
- `diesel_interfaces`（X2）不得依赖任何自研实现仓
- **公共类型**经 X2 依赖 `diesel_interfaces`，不算依赖某业务实现仓；**运行时数据**经标准接口/公共契约（topic/service/action 等），不产生构建依赖，也不得用业务私有头文件/内部类型替代（D10）
- **运行时安全权限**（许可/仲裁、开火授权等）由 L5 `diesel_safety` 独立仓、独立进程负责，不可绕过，不由层级、构建依赖或评审权限推导（D08）；它不同于仓库访问权限（CODEOWNERS/分支保护，见 §6.3/§7.3）
- 共享职责（`diesel_autonomy`/`diesel_teleop` 之间）另行评审，不由上述规则预设

> 现状同层业务直接构建依赖的检查尚未部署；本阶段以文档规则与评审为准，不得声称已自动校验。

### 6.6 代码风格与命名（只引用专题）

> 代码风格、标识符、namespace/include 根与节点名：唯一权威是 [`naming.md`](naming.md)。
> 软件包命名与迁移（新包强制、存量包渐进）：唯一权威是 [`package_naming.md`](package_naming.md)。
> 系统名、Git 仓名与代码风格：[`naming.md`](naming.md)；仓名迁移历史回执：[`diesel_naming_migration.md`](diesel_naming_migration.md)（仅历史）。旧分支处置见 §6.1（D04 仅针对 `diesel_interfaces`）。本节不复制规则。

| 项 | 要求 | 落地 |
|---|---|---|
| 缩进 / 换行 / 编码 | **4 空格** · **LF** · UTF-8 · 文件末尾一个空行 | [`config/.editorconfig`](https://github.com/ZQU-Foray/.github/blob/main/config/.editorconfig)（组织配置仍存在；是否被各仓采用以实际为准） |
| C/C++ | `clang-format` | [`config/.clang-format`](https://github.com/ZQU-Foray/.github/blob/main/config/.clang-format) |
| Python | `ruff` + `black` | [`config/pyproject.toml`](https://github.com/ZQU-Foray/.github/blob/main/config/pyproject.toml) |
| YAML/JSON | `prettier`（默认配置） | 无需仓内文件 |
| 标识符/namespace | 按 `naming.md` | [`naming.md`](naming.md) |

**仓库名、软件包名与 namespace 分离**

- 仓库名是所有权/评审/发布边界；软件包名是构建/安装边界，**一仓可含多个 package（混合多包）**，不得按“一包一仓”反推；仓名规则见 `naming.md`，包名规则见 `package_naming.md`（D01/D15/D20）
- C++ namespace、include 根、ROS 节点名与代码风格以 `naming.md` 为准；本文不重复给旧映射公式
- `foray` 作为组织/战队品牌及非上位机软件栈仓、上游 fork 的保留规则见 `naming.md`

**`#8` / `.diesel-naming` 事实（2026-12 核验）**

- `.github#8` 已合入，但后续变更已删除 `ci-template.yml` 与旧单仓工作流，当前无 `namespace-guard` / `style-config` 作业；组织 `config/` 配置文件仍存在，不再提供旧模板/代查服务（属 `.github`，Phase 2 才可修改）
- 6 个代码仓的 `.diesel-naming` 为 404，仓根 `mode: enforced | migrating | na` 的声明/CI 严格执行**尚未落地**；不得再写“等 `.github#8` 合入”
- 包命名规则（`package_naming.md`）与系统名/仓名规则（`naming.md`）是独立专题；仓名迁移历史与回执见 `diesel_naming_migration.md`（仅历史）。不因 `.diesel-naming` 未落地而宣称全组织包名已改

**本项目尤其要执行的两条**
- **公共 API 必须有 Docstring / Doxygen**——ROS 2 话题/服务/参数都算公共 API
- **魔法数字必须注释来源**（规则手册页码、标定值）。区域划分表、各类阈值、地图原点全部属于此类
  （例：`# 2026 规则手册 P.12 补给区判定；2026-03 标定`）

**scope 词表**

| 仓 | scope |
|---|---|
| `diesel_interfaces` | `msg` `srv` `action` `referee` `map`；`comms` 仅作历史/未来范围（直接机间通信 2027 范围外，D11） |
| `diesel_platform` | `time` `math` `param` `log` `hal` `chassis` `gimbal` `shooter` `serial` `can` |
| `diesel_localization` | `map` `relocalize` `icp` `residual` `tf` |
| `diesel_vision_frontend` | `detector` `classifier` `preprocess` `geometry` `pnp` `camera` |
| `diesel_vision_backend` | `fusion` `tracker` `solver` `aimer` `shooter` `snapshot` |
| `diesel_navigation` | `planner` `controller` `costmap` `recovery` |
| `diesel_decision` | `tactic` `skill` `safety` `gate` `comms` `rl` `sim`（现状；`safety`/`comms`/拆出部分以 §2.3 与 D11 为准） |
| `diesel_robots` | `sentry` `infantry` `params` `launch` `field` |
| `diesel_ws` | `deps` `ci` `docs` `scripts` |
| `diesel_ml` | `data` `label` `prelabel` `train` `export` `eval` `model` |
| `diesel_simulation` | `world` `robot` `bridge` `bringup` `map` `tools` `ci` `docker` |
| `<upstream>-foray-fork` | 不提交（只 pin） |

> `diesel_autonomy`、`diesel_teleop`、`diesel_safety` 尚未建立（§2.3）；其 scope 词表在落地时另行确定，不在本文伪造。`diesel_decision` 的现行词表不代表拆分后的归属。

---

## 7. 仓库文件规范

### 7.1 `README.md`（强制）

**每个仓库必须包含 `README.md`**，无例外。最低内容：

| 内容 | 说明 |
|---|---|
| 一句话定位 + **所属层**（L1–L6 / X2 / R / T / META / 元仓，按实际） | 让新人知道它在架构里的位置 |
| 快速开始 | 拉取 → 依赖安装 → 构建 → 运行 |
| 依赖说明 | 依赖哪些自研仓（含版本）与哪些第三方 |
| 接口说明 | 本仓对外暴露的话题 / 服务 / 参数 |
| 上下游关系 | 上游是谁、下游是谁 |

> 接口仓 `diesel_interfaces` 的 `README.md` 尤其关键——**必须写清字段语义 / 单位 / 坐标系 / 版本兼容规则**。

### 7.2 五件套

| 文件 | 组织规范 | 本项目 | 用法 |
|---|---|---|---|
| `README.md` | **强制** | 强制 | 见 §7.1 |
| `docs/` | 必要时 | 架构文档放这里 | 设计文档 |
| `AGENTS.md` | 未要求 | 用 AI Agent 协作的仓必备 | 统一 AI 协作方式 |
| `plan.md` | 未要求 | 建议 | 计划、进度、Before Snapshot |
| `tree.md` | 未要求 | 建议 | 目录结构说明 |
| `decision.md` | 未要求 | **必备** | fork patch、换版本、**破坏性接口变更**必须留痕 |

### 7.3 `CODEOWNERS`（建仓时一并提交）

**必须放在每个仓库自己**的 `.github/`、根目录或 `docs/` 下。

> ⚠️ 组织 `.github` 仓库里的 `CODEOWNERS` **不生效**——GitHub 默认社区健康文件的支持列表（CODE_OF_CONDUCT / CONTRIBUTING / FUNDING / Issue 与 PR 模板 / SECURITY / SUPPORT）**不含 `CODEOWNERS`**。

> ⚠️ 被引用的 team **必须先有该仓的 Write 权限**，否则静默失效。官方明确：即使 team 成员个人已通过组织成员身份或其他 team 获得写权限，**team 本身仍须有该仓的 Write**。
>
> 这里的 Write/CODEOWNERS 是**仓库访问与评审权限**；L5 `diesel_safety` 的运行时安全许可/仲裁权限是另一套，必须独立仓、独立进程、不可绕过，不能由代码所有权或 CI 状态替代（见 §0.1、§6.5）。

### 7.4 元仓 `diesel_ws` 额外需要

- `.repos`（依赖清单，pin commit）
- 顶层 `README.md`：一站式上手指南（拉取 → 构建 → 启动）
- 版本清单：当前整机 tag 包含的各仓 commit

---

## 8. 迁移路径（Phase 1 目标与步骤，未实施）

**不推倒重来，也不把目标当现状。** 当前 11 个现行仓与既有基线保留，按“契约与边界 → 组织迁移 → 命名/旧分支治理 → 校验”渐进推进。**本阶段只记录路径，不新建仓、不更名、不执行旧分支处理、不改 CI。**

| 步 | 动作 | 边界/产出 |
|---|---|---|
| **M1** | 在现有 `diesel_interfaces` 内落契约候选与影响面评审（D01/D03/D05/D12） | `diesel_interfaces` 已随 PR #23（`91e061c`，2026-12-20）落三包（混合多包结构）；以最新 `origin/dev` 为唯一开发基线；候选不自动冻结（见 [`interface_contract.md`](interface_contract.md) §6.3）；直接机间协议不属本步（D11） |
| **M2** | 旧视觉契约有序退役（D02/D06） | 先通知、核查依赖、确认迁移安排再移除；规则见 [`interface_contract.md`](interface_contract.md) §14；保留视觉业务与 L3 前端；清理未完成前不得声称已落地 |
| **M3** | L6/L5 组织迁移：`diesel_decision` → `diesel_autonomy`（更名/拆分）+ `diesel_teleop`（新建）+ `diesel_safety`（独立仓、独立进程）（D07/D08/D21/D22） | 自主/手动平行，无相互构建/启动/必经依赖；共享职责另审；安全许可/仲裁不可绕过 |
| **M4** | L2 收口与平台内 I/O 抽象保留（D09） | 不建正式 L2 层/仓；视觉前端保持 L3；不把旧“L2-HAL”当作第二套层级 |
| **M5** | 包/仓命名渐进迁移与旧分支处置（D04/D13–D20） | 新包强制、存量随下一次破坏性版本迁移；仓名与包名分离；D04 仅针对 `diesel_interfaces` 旧工作分支清点、备份、保留、标记停用，不删不改历史；其他仓旧分支（如 `diesel_navigation` 的 `dev-rz`）独立记录、不据此停用；本阶段不操作 |
| **M6** | 装配与 CI/校验（目标，未部署） | R 承担新仓装配；层级/同层构建依赖与接口影响面校验待 CI 与评审落地；不冒称已部署 |

**每一步的产出边界可独立评审与验证**，不把未完成步骤写成已落地；相邻步骤可并行准备，但不得因此将目标仓、目标分支或目标 CI 写成现状。

**顺序理由**：先立契约与退役边界，避免把旧接口带入新仓；再迁移 L6/L5 组织职责并收口 L2；包名/旧分支与校验作为渐进治理，不阻塞现有基线。直接机间通信不属于本迁移路径。

**迁移边界与专题**

- **接口仓开发基线（D03）**：`diesel_interfaces` 后续以最新 `origin/dev` 为唯一开发基线，不整体继承历史 `dev-rz` 等分支上的架构；保留的旧分支只作参考/备份，不作为合并来源。当前分支状态以实际清点为准，不据此自动删除或改写。
- **旧分支处置（D04，仅针对 `diesel_interfaces`）**：该仓旧工作分支先清点、备份（保留可恢复引用）、保留并标记停用，不删除、不重写历史；操作不属于本 Phase。其他仓的旧分支独立记录（如 `diesel_navigation` 的 `dev-rz`，状态见 §10），不据此停用，须另行核验。
- **旧视觉契约退役（D02/D06）**：按 [`interface_contract.md`](interface_contract.md) §14 有序退役（先通知、核查依赖、确认迁移安排再移除）；本阶段只记录方向与迁移安排，不冒称已落地。自主/手动平行见 [`algorithm_structure.md`](algorithm_structure.md) §1.3 与本文 §6.5，与视觉双流研究无关；后者仅作为候选研究参考（[`dual_stream_disentanglement.md`](dual_stream_disentanglement.md)）。
- **仓/包/接口命名迁移**：系统名与仓名规则见 [`naming.md`](naming.md)；仓名迁移历史回执见 [`diesel_naming_migration.md`](diesel_naming_migration.md)（仅历史）；旧分支处置见 §6.1（D04 仅针对 `diesel_interfaces`）；包名渐进迁移见 [`package_naming.md`](package_naming.md)；接口兼容与退役见 [`interface_contract.md`](interface_contract.md)。三者与混合多包（§1）一致，不要求一次全改。
- **直接机间通信（D11）**：`diesel_comms`、跨机器人同步、`SENTRY_SHARED` 等移出 2027 赛季范围，保留未来设计（见 §2.3、§3）；不属于本迁移路径的交付。
- **目标仓**：`diesel_autonomy`、`diesel_teleop`、`diesel_safety` 尚未建立；L2 目标为空（平台内 I/O 抽象保留在 L1，不另立层级）。

---

## 9. 验收标准

| # | 标准 | 检验方式 |
|---|---|---|
| 1 | 每个仓能独立 build + 独立 test | 不依赖其他自研仓的**未发布改动** |
| 2 | 两个组可在同一天各自 merge 而互不阻塞 | 观察一周的 PR 冲突率 |
| 3 | 接口仓变更频率 ≪ 实现仓 | 统计季度提交数比值 |
| 4 | 新兵种接入只需新增装配根 + 参数 | 触碰 L1–L6 的行数应接近 0 |
| 5 | 任一整机 tag 可完整复现一台能跑的车 | 在一台干净机器上按 tag 复现 |
| 6 | 零反向依赖、同层业务无构建依赖 | 层级/同层校验通过（**目标校验，尚未部署**；当前以评审为准） |
| 7 | 安全权限独立不可绕过 | L5 `diesel_safety` 独立仓、独立进程；许可/仲裁不被上层或通信/构建路径绕过（目标，见 §0.3） |
| 8 | 迁移不破坏可复现基线 | 旧分支清点/备份/保留；混合多包与渐进迁移不要求全量重命名 |

> 标准 4 是**复用程度的量化指标**：记录「新增兵种改动行数 / 总行数」。

---

## 10. 落地状态（现状核验；目标未落地）

### 仓库

**§2 的 11 个现行仓已建立。** 但不得由“建仓完成”推断工程规范已全部落地：

- 五件套（`README.md` / `AGENTS.md` / `plan.md` / `tree.md` / `decision.md`）、`CODEOWNERS`、`.diesel-layer`、`.gitignore` 的实际内容本轮未逐仓核验。
- `.github/workflows/ci.yml`：2026-12-19 逐仓核验 10/11 存在；`diesel_simulation` 的 `.github/workflows` 返回 404。文件存在不等于 CI 被触发或通过；**统一 CI 未部署**。
- 6 个代码仓的 `.diesel-naming` 为 404；`mode: enforced | migrating | na` 的严格校验尚未落地。

| 仓 | 附加（按既有文档；本轮未逐项核验） |
|---|---|
| `diesel_robots` | `.gitattributes`（Git LFS，场地资产） |
| `diesel_ws` | `.repos` · `VERSIONS.md` |
| `diesel_simulation` | 整链镜像 `docker/Dockerfile`（humble + Fortress + 上游 pin）· 地图与先验点云在包内（不走 LFS） |

### 组织工程（既有记录；除注明“核验”外本轮未复核）

| 项 | 状态 |
|---|---|
| 组织默认文件（`.github`） | CONTRIBUTING 多仓协作存在。**旧 `ci-template.yml` 已删除（#27），14 个旧单仓工作流已删除（#26）**；当前可复用工作流为 `ci-cxx.yml` / `ci-lint-python.yml` / `ci-ros2.yml` / `ci-test-python.yml`（`workflow_call`）+ selftest。**无 `namespace-guard` / `style-config` 作业**；不再提供旧模板/代查。Phase 1 不改 `.github` |
| team 授权 | 算法组 → 11 个自研仓 + `.github`/`foray_docs`；电控组 → `ControllerCode` + `.github`/`foray_docs`（既有记录） |
| 分支保护 | 11 个自研仓的 `main` + `dev`：PR + 1 approve · 禁强推 · 禁删除（既有记录）。⚠️ `diesel_simulation` 的 `main` 曾实测未受保护（`gh api .../branches/main/protection` → 404，2026-11-16 复查），待补/待复核 |
| 命名与风格 | 上位机系统定名 **Diesel**（Discussion #6）；仓名规则见 `naming.md`，包名与迁移见 `package_naming.md`（混合多包按 §1），namespace/include 根/节点名/代码风格见 `naming.md`，接口兼容见 `interface_contract.md`；仓名迁移历史回执见 `diesel_naming_migration.md`（仅历史）。**未全量完成**：包名/namespace 迁移仍在渐进；`diesel_localization` 与 `diesel_vision_*` 的 namespace 仍需按 `naming.md` §6.1 收敛（既有记录）；`.diesel-naming` 未落地；`#8` 已合入但其后续已删 `ci-template.yml`，不得再写“等 #8 落地” |
| 上游 fork 仓 | 轻量保护（仅禁强推/删除，**不要求 PR**——避免干扰 Sync fork；既有记录） |
| **规则真空** | `WebServer`——私有仓 + GitHub Free 不支持分支保护（既有记录） |

> ⚠️ 既有记录显示 `enforce_admins = false`，owner 可绕过保护规则；后续应改为 `true`（本轮未复核）。

### 尚未开始（目标/候选，不冒称已落地）

- **目标仓与拆分**：`diesel_autonomy`、`diesel_teleop`、`diesel_safety` 尚未建立；L2 目标为空；旧视觉契约退役方向已裁决但迁移未完成（D02，见 [`interface_contract.md`](interface_contract.md) §14）；自主/手动拆分与共享职责方案待确认与评审。
- **M1**：`diesel_interfaces` 最小契约候选（裁判系统消息 + 经评审的公共接口；直接机间态势协议不在 2027 范围，D11）。
- **候选契约评审**：世界模型接口 · 决策产物接口；是否冻结及版本策略见 [`interface_contract.md`](interface_contract.md) §2/§6.3，**不自动冻结**。
- **区域划分设计准则**：粒度档数 · 边界 · 与导航 2D 栅格的对应。
- **旧分支处置**：D04 仅针对 `diesel_interfaces` 旧工作分支清点、备份、保留并标记停用；不删除、不重写历史，本 Phase 不操作。`diesel_navigation` 的 `dev-rz` 等其他仓旧分支独立记录，不据此停用，须另行核验。
- **CI/校验**：统一可复用工作流接入、层级与同层构建依赖校验、接口影响面检查均未部署（见 §6.4/§6.5）。
