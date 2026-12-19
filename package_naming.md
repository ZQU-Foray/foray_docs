# 软件包命名规范

> 本文是 Diesel 组织内**软件包命名**的唯一权威，适用于组织内全部 ROS 2 软件包与独立协议库。
> **Git 业务仓库名**、系统名、ROS 节点名、ROS 话题与 tf frame、代码风格由 [`naming.md`](naming.md) 负责；**公共契约治理**（准入、权威来源、兼容与退役）由 [`interface_contract.md`](interface_contract.md) 负责；仓库层级与职责由 [`repository_structure.md`](repository_structure.md) 负责。其他文档只引用本文，不另立第二套包命名规则。
>
> 裁决来源：[ZQU-Foray/diesel_interfaces#20](https://github.com/ZQU-Foray/diesel_interfaces/issues/20) 中关于组织级语义化命名的 D01、D13–D20（含后续修订 [comment 7805074688](https://github.com/ZQU-Foray/diesel_interfaces/issues/20#issuecomment-7805074688)）。本文是目标规范与存量迁移规则，**不表示任何目标包已经创建、更名或发布**。

---

## 0. 状态与用语

本文用以下用语区分事实与目标：

| 用语 | 含义 |
|---|---|
| **现状** | 本规范落地时点可核验的仓库、包或发布状态；未经核验不得写成现状 |
| **目标 / 规划** | 已裁决、尚未落地或尚未发表的名称与职责；不得写成现行发布产物 |
| **存量包** | 按旧包名规则命名、尚未在下一次破坏性版本中迁移的既有包 |
| **新包** | 本规范落地后新增的软件包；必须直接遵守四段式规则 |
| **外形合法** | 通过 §2 的词法与 §2.3 的解析；**不等于** §9.3 的职能语义合法 |

`diesel_ros_interfaces_onboard`、`diesel_ros_interfaces_robolink`、`diesel_proto_codec_robolink` 是 D17 登记的**初始规划包名**，不是"已发布包"的同义词。

---

## 1. 适用范围与权威边界

### 1.1 适用对象

本文适用于：

- 组织内全部 **ROS 2 软件包**，无论其位于专用仓库还是多包仓库（例如 `diesel_interfaces`）；
- 全部**独立协议库**（`diesel_proto_*`）；
- 上述包的包目录、`package.xml` 名称、CMake Project 与目标、公开 C++ 命名空间、头文件路径和 ROS 2 类型路径。

本文不规定：

- Git 业务仓库名称（见 [`naming.md`](naming.md)）；
- 系统名、ROS 节点名、ROS 话题与 tf frame（见 [`naming.md`](naming.md)）；
- 公共接口的准入、字段、版本兼容与退役（见 [`interface_contract.md`](interface_contract.md)）；
- 仓库分层、业务职责和依赖方向（见 [`repository_structure.md`](repository_structure.md)）。

包名不决定包的层级，也不因某个仓位于某一层就自动获得某种包名。层级与职责的权威在 `repository_structure.md`。

### 1.2 仓包分离

- Git 仓库是容器，**业务语义名称**保留在仓库名上（如 `diesel_navigation`、`diesel_vision_backend`、`diesel_decision`）；不得把四段式模板套到 Git 仓库名上。
- 一个仓库可以承载一个或多个软件包；**不按每个业务仓预建一个独立消息包**（D01），也不强迫仓库根目录同时成为 ROS 2 包。
- 软件包名与仓库名**各自独立**：包不继承仓库名，仓库也不改名为包名。包目录的基名与包名一致，包在仓库内的具体位置（例如 `src/<package_name>/`）由仓库结构决定。
- 包名中的 `family` 表示技术体系，`role` 表示代码职能，`domain` 表示职责范围；都不表示仓库名称。

### 1.3 新包、存量包与 `algo` 预留

- **新包强制**：新增软件包直接使用四段式模板，不得再以 `diesel_<domain>_<module>` 旧形式建新包。
- **存量包渐进迁移**：存量包在下一次破坏性版本更新时迁移，不执行全组织一次性强制重命名（详见 §10）。
- **`diesel_algo_` 仅预留**（D18）：本轮不强制算法库迁移，不扩充算法 Role 词典，也不扩大强制适用范围；`algo` 不属于本期启用的 family 词典，不参与四段式解析与 CI 强制检查（详见 §3、§12）。

---

## 2. 四段式命名语法

### 2.1 模板与固定顺序

```text
diesel_<family>_<role>_<domain>
```

固定顺序（不得交换、不得省略字段）：

```text
项目标识 diesel  →  技术体系 family  →  代码职能 role  →  作用域 domain
```

- 前两段 `diesel_<family>` 固定来自项目标识与技术体系词典；
- 第三段 `role` 固定来自受控 Role 词典；
- 第四段 `domain` 可含下划线复合词，下划线属于 domain 内部，不构成第五个字段。

**按代码职责命名，不按 MCU、PC 等消费平台命名**（D13）。包名描述"这段代码是什么、承担什么职责"，不描述"它跑在哪种机器上"。

### 2.2 词法

```text
package-name := "diesel_" family "_" role "_" domain
family       := "ros" | "proto"                 ; 本期启用的 family
role         := 对应 family 受控词典中的单个词元（§4）
domain       := [a-z] [a-z0-9]* ( "_" [a-z0-9]+ )*
```

字符与结构规则：

- 只允许 ASCII 小写字母 `a-z`、数字 `0-9` 和下划线 `_`；**禁止大写字母**、连字符 `-`、点 `.`、空格及非 ASCII 字符。
- 全名以 `diesel_` 开头；`family`、`role` 各为一个**不含下划线**的词元。
- `domain` 至少一个字符，首字符为小写字母，可由单下划线连接的多个词元组成（复合 domain）；不得以 `_` 开头或结尾，不得出现连续 `__`（连续下划线会切开空词元）。
- 对本期启用的 family，整体外形可用以下形式表达；`ROLE` 必须替换为该 family 词典内的词元，且须通过 §2.3 的配对检查：

```text
^diesel_(ros|proto)_(<该 family 的 role 词元>)_[a-z][a-z0-9]*(_[a-z0-9]+)*$
```

### 2.3 解析方式（确定性）

对候选包名按以下顺序解析，**从位置而不是从词典贪心匹配**：

1. 先检查 §2.2 的字符、起止与连续下划线规则；
2. 以单下划线 `_` 切分，得到词元序列；任何空词元立即判非法；
3. `token[0]` 必须是 `diesel`；
4. `token[1]` 必须是本期启用的 `family`；
5. `token[2]` 必须属于该 `family` 的 Role 词典；
6. `token[3..]` 以 `_` 连接后整体是 `domain`，必须非空并符合 §2.2 的 domain 词法。

避免歧义的约束：

- `family` 与 `role` 各占一个固定位置，且**都只能是单个词元**；因此词典里出现与 `domain` 某段相同的词不会改变解析结果。
- 例：`diesel_ros_interfaces_sensor_fusion` 只能解析为 `family=ros`、`role=interfaces`、`domain=sensor_fusion`，不会把 `sensor` 当作 Role。
- 若将来提议含下划线的 family/role 词条，必须先修订词法与解析规则并走 §11 评审，不得在既有词法中静默加入。

解析通过只证明**外形合法**；`role`、`domain` 的语义与职能匹配仍须按 §9.3 人工评审。

### 2.4 命名依据

- `role` 取包的**主要职能**（D16）；一个包可以同时含多项功能，但名称只能反映最主要的那一项，不要求每种 Role 必须单独建包。
- `domain` 取包的职责范围、被操作对象或业务域（如 `onboard`、`robolink`、`autonomy`、`teleop`、`safety`、`sensor_fusion`）。
- 不得以"仓库名"、"消费平台（MCU/PC 等）"、"作者"或"临时用途"命名；也不得为了凑四段式而添加无意义的 `common`、`misc`、`core` 之类词元。

---

## 3. Family 词典与依赖边界

### 3.1 本期启用的 family

| family | 前缀 | 定义 | 依赖边界 |
|---|---|---|---|
| `ros` | `diesel_ros_` | ROS 2 相关包：ROS 2 接口定义、节点、组件、适配/桥接、驱动、启动装配、描述模型等 | 可使用 ROS 2 运行时、ROS 2 消息/服务/Action 类型与 ROS 2 工具链；可依赖 `diesel_proto_*` 协议库 |
| `proto` | `diesel_proto_` | 独立协议库：协议编解码、类型、模式、生成器、校验器 | 纯协议实现**不得依赖 ROS 2 运行时与 ROS 消息类型**（D14）；不得依赖 `diesel_ros_*`；可被 ROS 包依赖 |

`family` 只表示技术体系，不表示消费平台。`diesel_algo_` 是预留前缀（D18），不是本期启用的 family：本轮不为其定义四段式解析、Role 词典或强制迁移要求。

### 3.2 纯协议的依赖边界（D14）

- **禁止**：`diesel_proto_*` 的实现、公共头文件/API、链接库或运行时依赖 ROS 2 运行时（如 `rclcpp`、`rcl`、`rclpy`）或 ROS 消息类型（如 `std_msgs`、任何 `rosidl` 生成消息、任何 `diesel_ros_*` 接口包）。
- **允许**：`diesel_proto_*` 被 `diesel_ros_*` 依赖；依赖方向只能是 `ros → proto`，不得反过来形成循环。
- **构建 ≠ 运行依赖**：纯协议库可以在 ROS 工作空间中通过 `colcon` 构建、安装，也可以使用工作空间提供的构建/安装工具；这本身不构成"依赖 ROS 2 运行时"或"依赖 ROS 消息类型"（D14 明确要求区分两者）。判断依赖应看 `package.xml`、CMake/构建声明、链接依赖和源码 include/import，而不是看它是否位于 ROS 工作空间。
- 协议本身作为公共契约时的字段、线格式、兼容与退役规则属于 [`interface_contract.md`](interface_contract.md)；本文只规定 family 前缀与依赖边界。

---

## 4. Role 受控词典

### 4.1 ROS 首版词典

| role | 主职能（用于评审与命名） |
|---|---|
| `interfaces` | 公共 ROS 2 `msg`/`srv`/`action` 定义及其生成类型 |
| `node` | 以独立 ROS 2 节点进程运行的代码 |
| `component` | 以可组合组件形式封装、可被加载组合的功能单元 |
| `adapter` | 在接口、协议或内部模型之间做局部适配与转换 |
| `bridge` | 在系统、传输或命名空间之间做连接/桥接 |
| `driver` | 硬件设备驱动与硬件接口接入 |
| `bringup` | launch、参数、配置与启动编排 |
| `description` | 机器人/传感器的描述模型（如 URDF、xacro、网格等） |

### 4.2 纯协议首版词典

| role | 主职能（用于评审与命名） |
|---|---|
| `codec` | 协议编解码（序列化与反序列化） |
| `types` | 协议数据类型定义 |
| `schema` | 协议模式/IDL/schema 定义 |
| `generator` | 由 schema/模式生成代码或产物 |
| `validator` | 校验协议数据、模式或合规性 |

### 4.3 使用规则

- **family 与 role 必须配对**：ROS 词典只用于 `diesel_ros_*`，纯协议词典只用于 `diesel_proto_*`。`diesel_ros_codec_*`、`diesel_proto_node_*` 均为非法。
- **按主要职能命名**：一个包同时承担两三种职责时，选最主要的一项作 role；不要求每种 role 各建一个包，也不得因"以后可能拆分"就预建空包。
- 词典之外的词（如 `wrapper`、`util`、`lib`、`common`、`core`、`misc`、`plugin`、`pkg`）不得作为 role；需要新 role 时按 §11 申请，未获批准前不得使用。
- `interfaces` 仅表示公共接口定义包；业务仓内部模型不得仅因有消息结构就使用 `interfaces` 角色（公共接口准入见 `interface_contract.md`）。

---

## 5. Domain 解析规则

### 5.1 词法与复合词

- `domain` 位于 `diesel_<family>_<role>_` 之后，整体必须以一个小写字母开头，由小写字母/数字片段组成，可用单下划线连接多个片段（复合 domain）。
- 合法复合：`sensor_fusion`、`sensor_fusion_v2`；不合法：`_fusion`、`sensor__fusion`、`SensorFusion`、`sensor-fusion`、`sensor.fusion`。
- `domain` 不是封闭词典；新增业务域不要求逐词登记，但必须满足本节的词法与语义边界，并在新包评审时说明。

### 5.2 解析边界

- 解析只按 §2.3 的位置进行：`domain` 是前三个字段之后的**全部**词元，即使其中出现 `node`、`ros`、`interfaces` 等词也不改变 family/role。
- 例：`diesel_ros_bridge_node_autonomy` 解析为 `family=ros`、`role=bridge`、`domain=node_autonomy`；外形合法不代表语义自然，评审可因命名含混拒绝。
- `domain` 中的下划线保持在 domain 内部：在 C++ 命名空间与头文件路径中，整个 domain 作为一个标识符/目录名使用（见 §8），不再把复合 domain 的下划线拆成新的字段。

### 5.3 语义边界

- `domain` 表达**职责范围或作用域**，不表达消费平台（MCU、PC、x86、ARM、host 等）；不得用平台名替代职责描述（D13）。
- 机内公共接口的统一作用域为 `onboard`（D17）；RoboLink 相关接口与协议编解码使用 `robolink` 作为域。初始规划包名见 §6.2。
- 不得用 `domain` 塞入仓库名、版本号或临时状态来规避 role 词典；也不得用模糊缩写替代可读的职责描述。
- 外形合法后仍须人工判断 `domain` 是否确实描述该包职责；`mcu`、`pc` 等平台词做 domain 的包应在评审阶段拒绝或改名。

---

## 6. ROS 2 包名与仓—包映射

### 6.1 包身份与目录

对 `family=ros` 的新包：

| 对象 | 规则 | 示例 |
|---|---|---|
| ROS 2 包名 | 完整四段式包名；满足 ROS 2 包名只含小写字母/数字/下划线且以字母开头的要求 | `diesel_ros_node_autonomy` |
| `package.xml` `<name>` | 等于包名 | `diesel_ros_node_autonomy` |
| CMake `project()` | 等于包名（见 §7） | `diesel_ros_node_autonomy` |
| 包目录 | 目录基名等于包名（可位于仓库内 `src/<package_name>/` 或仓内同名目录；包的具体位置由仓库结构决定） | `.../diesel_ros_node_autonomy/` |
| launch / 参数 / `.repos` / 依赖声明 | 引用包时使用完整包名，不使用仓库名或旧包名 | `package="diesel_ros_node_autonomy"` |
| ROS 2 类型路径 | 由包名自动决定，见 §8.2 | `<package_name>::msg::<Type>` |

- 仓库根目录**不要求**同时是 ROS 2 包；多包仓中每个包使用自己的四段式包目录。Git 仓库名不在本表内，不因包改名而改名（D15）。
- 不按业务仓预建独立的"每仓一个消息包"（D01）；接口包按代码职能（如 `interfaces`）和作用域（`onboard`、`robolink`）划分。

### 6.2 初始规划包名（D17）

| 目标包名 | family | role | domain | 状态 |
|---|---|---|---|---|
| `diesel_ros_interfaces_onboard` | `ros` | `interfaces` | `onboard` | **规划 / 目标**；非现行发布产物 |
| `diesel_ros_interfaces_robolink` | `ros` | `interfaces` | `robolink` | **规划 / 目标**；非现行发布产物 |
| `diesel_proto_codec_robolink` | `proto` | `codec` | `robolink` | **规划 / 目标**；非现行发布产物 |

本表只登记目标命名与规划状态：Phase 1 不创建、不更名、不发布任何包，也不得据此声称组织已经存在这些包或已有对应发布物。`onboard` 是机内公共接口的统一作用域；`robolink` 是 RoboLink 相关的接口/编解码域。

---

## 7. CMake Project 与目标命名

- CMake 的 `project()` 名称**等于软件包名**：`project(<package_name>)`。示例：`project(diesel_ros_node_autonomy)`。
- 包内**显式声明**的库、可执行文件、组件等目标名，必须等于 `<package_name>`，或以 `<package_name>_` 为前缀并接小写下划线后缀：

```text
<package_name>
<package_name>_<suffix>        ; suffix 只含小写字母、数字、下划线
```

例如 `diesel_ros_node_autonomy` 包的主可执行目标为 `diesel_ros_node_autonomy`，额外库目标可为 `diesel_ros_node_autonomy_core`。禁止声明 `core`、`node`、`utils` 等不带包名前缀的全局目标，以免多包同工作空间冲突。工具链自动生成的内部目标不在此条约束内。

- 依赖声明（`find_package()`、`ament_target_dependencies()`、`package.xml` 的 `<depend>` 等）使用被依赖方的**软件包名**，不得使用其所在 Git 仓库名或旧包名。
- 目标的其他构建与依赖方向规则（例如同层业务仓不得直接构建依赖）由 [`repository_structure.md`](repository_structure.md) 管理；本文只规定包名与目标名的映射。包名本身不派生构建依赖关系。

---

## 8. C++ 命名空间、头文件与 ROS 2 类型路径

### 8.1 手写 C++ 的公开命名空间与头文件

本节规则（公开命名空间与公开头文件根映射）仅适用于**实际提供手写 C++ 公开命名空间或生成 C++ 命名空间/头文件的包**。非 C++ 语言包不适用；ROS 2/rosidl 自动生成类型与头文件不适用本节映射，按 §8.2 例外处理。本节不因 C++ 工具链边界对包名本身增加全局词法禁令。

对新包中的手写 C++ 代码，公开标识按以下规则与包名一一对应：

```text
包名      diesel_<family>_<role>_<domain>
命名空间  diesel::<family>::<role>::<domain>
头文件根  include/diesel/<family>/<role>/<domain>/
```

- `domain` 在上述命名空间与目录中**作为一个整体标识符/目录名**保留其下划线（例如 `sensor_fusion` 不拆成 `sensor::fusion`）。这样复合 domain 的每个词元不必单独成为 C++ 标识符，避免数字开头等工具链限制，并保持与包名逐字对应。
- `domain` 作为上述 C++ 命名空间的**整段标识符**时，按项目实际使用的 C++ 标准，不得是该标准的关键字、替代记号或保留标识符（例如 `class`、`operator`，以及 C++20 的 `concept`、`requires`、`co_await`；清单随目标标准维护）。判定只针对实际映射后的整个命名空间段：复合 domain 仍作为一个整体标识符、不按词元拆分，`class_name` → `diesel::ros::node::class_name` 合法；头文件路径是目录名，本身不是 C++ 命名空间，不单独作关键字判定。
- 命中上述关键字/替代记号/保留标识符时，**不得静默映射**（不得改写、绕过或拆词）；须更换 domain 或包名，并按 §9.3 人工评审，或由架构评审给出显式方案。
- 边界示例：`diesel_ros_node_class` 是**外形通过但不能建立 C++ 映射**的示例：它通过 §2 的解析，但建立手写 C++ 公开命名空间会得到 `diesel::ros::node::class`，末段 `class` 是 C++ 关键字，因而不能建立 C++ 映射。这不等于包名本身词法非法；该包若实际提供手写 C++ 公开命名空间，须更换名称并评审或由架构评审给出显式方案，ROS 2/rosidl 自动生成类型仍按 §8.2 处理。
- 示例：`diesel_ros_node_autonomy` 的公开头文件根为 `include/diesel/ros/node/autonomy/`，公开命名空间为 `diesel::ros::node::autonomy`，源码中：

```cpp
#include "diesel/ros/node/autonomy/foo.hpp"
```

- 实现细节可置于 `diesel::<family>::<role>::<domain>::detail`，测试辅助可置于 `::test_support`；它们不改变包的公开命名空间前缀。
- 不得把完整包名原样用作手写 C++ 命名空间（如 `diesel_ros_node_autonomy::...` 仅用于生成物），也不得额外套 `diesel::diesel_...`。

### 8.2 ROS 2 自动生成类型与工具链例外

- **适用范围**：§8.1 的命名空间/头文件映射与关键字、替代记号、保留标识符边界不适用于 ROS 2/rosidl 自动生成类型及其头文件。自动生成类型以**完整包名**作为单个 C++ 标识符：即使包名的 domain 段是 `class`，`diesel_ros_node_class::msg::<Type>` 仍合法；生成头文件路径中的 `class` 只是目录名，不是命名空间。不得为套用 §8.1 而拆词、改写生成类型或判其不匹配；非 C++ 语言包同样不适用 §8.1。
- ROS 2 的消息/服务/Action 生成类型由**包名**自动决定：`<package_name>::msg::<Type>`、`<package_name>::srv::<Type>`、`<package_name>::action::<Type>`。例如目标规划包 `diesel_ros_interfaces_onboard` 若定义消息，生成类型形如 `diesel_ros_interfaces_onboard::msg::<Type>`。这是 ROS 2 工具链规则，**不能**改写为 `diesel::...`；不要为生成类型再套额外命名空间或自建同名别名。
- 生成头文件的位置由 ROS 2/rosidl 安装树决定，不受 §8.1 的 `include/diesel/...` 目录规则约束；包内手写代码仍按 §8.1 组织。
- 接口包若同时含手写辅助代码，手写部分使用 §8.1 的 `diesel::<family>::<role>::<domain>` 命名空间；生成类型保持包名命名空间，两者不得互相假扮或手写复制。
- 独立协议包的生成代码（包括生成器模板产物）同样使用 `diesel::proto::<role>::<domain>` 命名空间与 `include/diesel/proto/<role>/<domain>/` 头文件根；这是新包规则，既有生成器/存量产物在下一次破坏性版本迁移时对齐，不在本文中宣称当前所有生成器已经如此。

### 8.3 存量包例外

- 既有包在迁移前仍可使用 `naming.md` §2.2、§4.1–§4.2 记录的 P4 旧格式（例如 `diesel::<domain>::<module>`、`include/diesel/<domain>/`）；这些是**存量现状与历史迁移记录**，不是新包范例。
- 新包不得沿用旧格式。存量包在下一次破坏性版本按 §10 迁移时，同时切换目录、CMake、命名空间、头文件路径与 ROS 类型路径，并参考 `interface_contract.md` 处理公共接口的类型名变化。

---

## 9. 正确与错误示例

### 9.1 合法示例（V03 七项）

| 包名 | family | role | domain | 说明 / 状态 |
|---|---|---|---|---|
| `diesel_ros_interfaces_onboard` | `ros` | `interfaces` | `onboard` | D17 初始规划 / 目标包名；非现行发布产物 |
| `diesel_ros_interfaces_robolink` | `ros` | `interfaces` | `robolink` | D17 初始规划 / 目标包名；非现行发布产物 |
| `diesel_proto_codec_robolink` | `proto` | `codec` | `robolink` | D17 初始规划 / 目标包名；非现行发布产物 |
| `diesel_ros_node_autonomy` | `ros` | `node` | `autonomy` | 目标架构下 L6 自主控制方向的命名示例；不表示包已创建或仓库已更名 |
| `diesel_ros_node_teleop` | `ros` | `node` | `teleop` | 目标架构下 L6 手动控制方向的命名示例；不表示包已创建或仓库已更名 |
| `diesel_ros_node_safety` | `ros` | `node` | `safety` | 目标架构下 L5 安全方向的命名示例；不表示包已创建或仓库已更名 |
| `diesel_ros_interfaces_sensor_fusion` | `ros` | `interfaces` | `sensor_fusion` | 验证复合 domain 的合法外形示例；不代表已批准该包或该公共契约 |

### 9.2 反例（六类必测与其他）

> 下表覆盖 V03 要求的六类反例：**缺段、错 family、错 role、错顺序、连续下划线、大小写**；另补充非法分隔符、尾随下划线与错误项目标识等边界。

| 反例 | 类别 | 判定 | 原因 |
|---|---|---|---|
| `diesel_ros_node` | 缺失字段 | 非法 | 缺 domain，只有三个字段 |
| `diesel_interfaces_onboard` | 缺失字段 | 非法 | 缺 family；第二段不能直接是 role |
| `diesel_foo_node_autonomy` | 非法 family | 非法 | `foo` 不在启用 family `{ros, proto}` 中；`algo` 仅预留，不参与本期解析 |
| `diesel_ros_wrapper_navigation` | 非法 role | 非法 | `wrapper` 不在 ROS Role 词典中 |
| `diesel_proto_lib_robolink` | 非法 role | 非法 | `lib` 不在 proto Role 词典中 |
| `diesel_ros_codec_robolink` | family/role 错配 | 非法 | `codec` 是 proto Role，不能与 `ros` 配对 |
| `diesel_proto_node_robolink` | family/role 错配 | 非法 | `node` 是 ROS Role，不能与 `proto` 配对 |
| `diesel_node_ros_autonomy` | 错误字段顺序 | 非法 | family 与 role 交换 |
| `diesel_ros_autonomy_node` | 错误字段顺序 | 非法 | role 与 domain 交换 |
| `diesel_ros_node__autonomy` | 连续下划线 | 非法 | `node__autonomy` 切开空词元 |
| `diesel__ros_node_autonomy` | 连续下划线 | 非法 | `diesel__` 处出现空词元 |
| `Diesel_ros_node_autonomy` | 大小写错误 | 非法 | 项目标识必须小写 `diesel` |
| `diesel_ROS_node_autonomy` | 大小写错误 | 非法 | family 必须小写 |
| `diesel_ros_Node_autonomy` | 大小写错误 | 非法 | role 必须小写 |
| `diesel-ros-node-autonomy` | 非法分隔符 | 非法 | 只允许下划线，不允许连字符 |
| `diesel_ros_node_autonomy_` | 尾随下划线 | 非法 | domain 不得以下划线结尾 |
| `foray_ros_node_autonomy` | 错误项目标识 | 非法 | 新包必须以 `diesel_` 开头；`foray_` 只属于战队品牌与历史仓库 |

### 9.3 外形合法但语义不合法（人工边界）

以下名称可能通过 §2 的词法与解析，但**不能**自动视为合法命名；必须由评审按职能语义判定：

- `diesel_ros_node_mcu`：外形合法，但 domain 表达的是消费平台 MCU，不是代码职责/作用域，违反 D13；应拒绝或按实际职责重新命名。
- `diesel_ros_driver_navigation`：外形合法；只有包确实是硬件驱动时才可使用 `driver`，若其实为导航算法，则 role 与主职能不符，应拒绝。
- `diesel_ros_component_safety` 与 `diesel_ros_node_safety`：外形都合法；究竟用 `node` 还是 `component` 取决于实际执行形态，正则无法判断，需要人工核对。
- `diesel_ros_interfaces_onboard`：即使外形与词典都正确，也只有在它确实承载公共接口、满足 `interface_contract.md` 的准入时才成立；外形通过不等于契约准入通过。

**边界结论**：词法与解析只能证明"外形合法"；主职能、family/role 选择、domain 语义、是否按平台命名、公共接口准入，均须人工评审。不能因为名称符合正则就认定其职能语义一定合法（V03）。

---

## 10. 存量包迁移策略

### 10.1 新包强制、存量渐进

- **新包**：本规范落地后新增的软件包必须直接使用 §2–§8 规则，不得以"与同仓旧包保持一致"为理由沿用旧包名。
- **存量包**：继续使用既有包名，直到**下一次破坏性版本更新**时迁移；不执行全组织一次性强制重命名（D20），不因本规范落地而立即改名。
- P4 的 `foray_* → diesel_*` 前缀改名是历史迁移，不是四段式包名的先例；相关记录见 [`naming.md`](naming.md) §4.4、§6 与 [`diesel_naming_migration.md`](diesel_naming_migration.md)。不得把 P4 的全组织改名解读为"已经完成四段式迁移"。

### 10.2 现状登记

截至 2026-12-19 的审计记录中，既有 ROS 包使用历史 `diesel_<domain>_<module>` 形式；本文把审计所见的既有包均视为**存量包**，不声称它们已按四段式迁移，也不据此推断未核查仓库的状态。本阶段（Phase 1）不执行包改名、不新建目标包，也不修改任何业务仓。

### 10.3 下一次破坏性版本迁移的检查清单

1. **清点**：列出现包名、所在仓库、版本、生产者/消费者、依赖该包名的 launch/参数/`.repos`/脚本/测试与仿真，以及关联公共契约。
2. **定名与评审**：按 §2–§5 选定四段式包名与 role/domain，通过 §9.3 人工语义评审；如涉及新 family/role，先走 §11。
3. **六处同步**：同一次变更内对齐包目录名、`package.xml` 的 `<name>` 与依赖、CMake `project()` 与目标、公开 C++ 命名空间、头文件路径、ROS 2 类型路径；同时更新 launch、参数、`.repos`、文档与测试中的引用。
4. **公共契约**：若该包提供公共接口，包名/命名空间/类型路径变化属于不兼容变更，必须按 [`interface_contract.md`](interface_contract.md) 评估影响面、给出迁移安排并履行确认流程；不得因"只是改名"跳过。
5. **清理重建**：删除旧 `build/install/log` 中旧包名产物后再构建，避免新旧包目录/头文件共存；验证依赖方构建与测试。
6. **记录完成**：只有实际验证通过后才更新相关状态；不得提前声称迁移完成。

### 10.4 不在本期执行的动作

- 不执行全组织批量重命名；不创建或更名 Git 仓库；不删除历史分支或历史记录。
- 不强制 `diesel_algo_` 相关算法库迁移，也不扩充算法 Role 词典。
- D17 三个规划包名只作为目标登记，不在 Phase 1 创建、发布或宣称已存在（见 §6.2）。

---

## 11. 新增词汇审批流程

### 11.1 受控对象

以下为**受控词典**，只能经架构评审后按本文更新：

- 启用的 `family`：当前只有 `ros`、`proto`；`algo` 为预留、未启用。
- `role`：§4 的 ROS 8 个与 proto 5 个词元；family/role 配对关系同样受控。

`domain` 不是封闭词典；新增 domain 词按 §5 的词法与语义规则命名，在具体新包评审中判断，不要求逐词加入固定列表。

### 11.2 申请与批准

- 新增 family 或 role 前，必须提交架构评审；**未获批准前不得在包名中使用**，也不得先在文档中把候选写成现行词条。
- 申请至少说明：拟新增词元及定义、现有词典为何不足、与现有 role（尤其 `adapter`/`bridge`、`node`/`component`、`types`/`schema`）的边界、示例包名、依赖方向、受影响仓库/包、迁移或兼容影响。
- 批准记录必须可追溯（评审链接、结论、日期）；批准后由 PR 更新 §3/§4 词典并同步相关检查规则。
- 若提议 family/role 含下划线或改变字段数量，属于词法/解析规则变更，还须显式修订 §2 并重新评审。

### 11.3 禁止的捷径

- 不得以 `diesel_algo_` 预留言义扩充算法 Role 词典或强制算法库迁移（D18）。
- 不得以"临时包""实验包"为由绕过 Role 词典；实验包同样遵守新包规则，确需新职能时走评审。
- 不得仅凭 CI 正则通过就认定新 role/domain 已获批准；词典与语义评审仍是权威。

---

## 12. 面向未来 CI 的确定性检查规则

> **当前状态（2026-12-19）**：本阶段**不部署** CI，本规范不对应任何已生效的组织检查作业。以下规则是今后 CI 实现时的确定性判据，不是"当前已有门禁"的声明。旧 `naming.md` 与 `.github` 历史上的 `ci-template.yml`、`namespace-guard`、`style-config` 等机制属于历史设计，本规范不依赖它们的存在或运行。

### 12.1 检查范围

- CI 对**本次新增或重命名**的包执行新包规则：只要 PR 新增 `package.xml`、或重命名/移动包目录，或包名以 `diesel_ros_`/`diesel_proto_` 开头，即进入检查。
- 既有存量包未改名时，不以旧包名规则失败（避免阻断未迁移仓）；一旦在 PR 中改名/迁移，必须满足全部规则。
- `diesel_algo_*` 不按本期四段式解析或强制；只作为预留前缀记录，不产生"算法 role 合规"的判定。

### 12.2 确定性检查项

| 编号 | 检查 | 失败条件 |
|---|---|---|
| **N1** | 词法：新包名以 `diesel_` 开头；仅含 `[a-z0-9_]`；全小写；无连字符/点/空格/非 ASCII；无连续 `__`；无尾随 `_`；domain 符合 §2.2 | 任一不满足 |
| **N2** | 解析与词典：按 §2.3 的固定位置解析；family ∈ `{ros, proto}`；role ∈ 该 family 的 §4 词典；family/role 配对正确；domain 非空 | 解析失败、未知 family/role、错配或 domain 为空 |
| **N3** | 包身份：包目录基名、`package.xml` 的 `<name>`、CMake `project()` 三者逐字相等；三者等于目标包名 | 任一不一致，或仍使用旧 `diesel_<domain>_<module>` 形式作为新包 |
| **N4** | CMake 目标：包内显式声明的目标名等于 `<package_name>` 或以 `<package_name>_` 开头；依赖引用使用完整包名 | 出现不带包名前缀的显式目标，或引用旧包名/仓库名 |
| **N5** | 命名空间与头文件（适用 §8.1 的包；非 C++ 语言包与 ROS 2/rosidl 自动生成类型/头文件按 §8.2 例外）：新包手写 C++ 的公开头文件位于 `include/diesel/<family>/<role>/<domain>/`，公开命名空间为 `diesel::<family>::<role>::<domain>`；非 rosidl 生成的 C++ 命名空间/头文件同样按此映射；整个 domain 作为命名空间段按实际 C++ 标准不得是关键字、替代记号或保留标识符（只针对命名空间段，不针对头文件路径）；不出现旧 `include/diesel/<domain>/` 形式作为新包头文件根 | 不匹配；或适用 §8.1 的命名空间段为 C++ 关键字/替代记号/保留标识符即不匹配（不得静默映射或拆分复合 domain）；ROS 2 自动生成类型/头文件按 §8.2 例外处理 |
| **N6** | 纯协议依赖：`diesel_proto_*` 的声明依赖、链接依赖与源码 include/import 不得指向 ROS 2 运行时、ROS 消息类型或 `diesel_ros_*`；仅位于 ROS 工作空间或由 `colcon` 构建不单独判违规 | 发现直接 ROS 运行时/消息依赖或对 `diesel_ros_*` 的依赖 |
| **N7** | 引用同步：`package.xml` 依赖、launch 的 `package=`、`.repos` pin、CMake `find_package`/`ament_target_dependencies` 引用新包时使用其完整四段式包名 | 仍引用旧包名、仓库名或拼写不一致 |
| **N8** | 存量门：既有旧形式包未改名时不失败；新增或改名的包使用旧形式时失败；迁移 PR 必须同时满足 N1–N7 | 违反任一条 |

说明：N5 对 ROS 2 接口生成类型的包名命名空间与由工具链生成的头文件不作"改写"要求；N6 检查的是**依赖**，不是工作空间归属。CI 未来若加入传递依赖检查，必须保持"工作空间构建不等于运行依赖"的判定边界（§3.2）。

### 12.3 不可自动判定的人工边界

以下事项无法由确定性规则完全判定，必须由评审者按 §9.3、§11 人工确认，CI 不得代替，也不得仅凭正则通过就宣布合规：

- role 是否准确反映包的**主要职能**，`node`/`component`、`adapter`/`bridge`、`types`/`schema` 等角色选择是否恰当；
- domain 是否表达职责范围而非消费平台/仓库名，是否含混或误导；
- C++ 命名空间段命中目标标准的关键字/替代记号/保留标识符（§8.1）：如 `diesel_ros_node_class` 外形通过但 `diesel::ros::node::class` 不能建立 C++ 映射，须更换 domain/包名并按 §9.3 评审，或由架构评审给出显式方案。判定以实际映射后的完整命名空间标识符和项目实际使用的 C++ 标准为准；不得据此把 `class` 等词泛禁于所有包名、拆分 `class_name`，也不得把头文件路径或 ROS 2/rosidl 自动生成的全包名标识符判为不匹配；
- 新 family/role 是否已获 §11 的架构评审批准；
- 公共接口包是否满足 `interface_contract.md` 的准入、唯一权威与兼容性要求；
- 目标/规划包名是否被误称为现行发布产物（如 §6.2 三包）。

**判定口径**：CI 只对 N1–N8 的结构性、词法性、依赖与同步项给出通过/失败；语义与准入结论以人工评审和对应权威文档为准。本阶段不因本文而新增或修改任何 CI 工作流。
