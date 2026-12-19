# 命名与代码风格

> 上位机软件系统的名字是 **Diesel**。代码里的顶层命名空间标识是 `diesel`。
> **Git 仓库名、ROS 节点名沿用 `diesel_*`，代码风格的顶层标识沿用 `diesel::`**；
> ROS 话题与 tf frame 保持生态标准名——原因写在 §3。
> `foray` 只作为战队品牌留在组织名（`ZQU-Foray`）与非上位机仓（`foray_docs` / `foray_mcu` / `foray_mcu_controller` / `foray_web` / `foray-HelloWorld`）。
>
> 本文是组织内**系统命名、Git 仓库名、ROS 节点名、话题/tf 与代码风格**的权威，同时保留 P4 命名迁移的历史记录。
> **软件包命名（ROS 2 包与独立协议库的包名、包目录、包级 CMake project/目标、命名空间、头文件路径与 ROS 类型路径）的唯一权威是 [`package_naming.md`](package_naming.md)**；本文不再规定新包名，也不得把 §2、§4、§6、§7 的旧包名、旧 namespace/include 形式当作新包规则。
> 公共接口/契约治理以 [`interface_contract.md`](interface_contract.md) 为准；仓拓扑与职责以 [`repository_structure.md`](repository_structure.md) 为准。
> 配套：[`repository_structure.md`](repository_structure.md)（仓拓扑与协作）、[`package_naming.md`](package_naming.md)（软件包命名）、[`interface_contract.md`](interface_contract.md)（公共契约治理）、[`ZQU-Foray/.github/blob/main/CONTRIBUTING.md`](https://github.com/ZQU-Foray/.github/blob/main/CONTRIBUTING.md)（提交与评审流程）。
>
> 决策来源：[ZQU-Foray/.github Discussion #6](https://github.com/orgs/ZQU-Foray/discussions/6)
> ——「是否将 Diesel 作为 Foray 战队上位机软件控制系统命名，并统一 namespace」，投票 2 票「是」/ 0 否，2026-11-03 生效。
> 包命名的四段式裁决来源见 [`package_naming.md`](package_naming.md) 头部的 D13–D20 记录。

---

## 0. 一句话

**系统叫 Diesel：Git 仓库名、ROS 节点名沿用 `diesel_*`，代码风格与顶层命名空间标识沿用 `diesel::`；ROS 话题与 tf frame 保持生态标准名。**
**软件包（ROS 2 包与独立协议库）的命名与包级映射不再由本文规定，唯一权威是 [`package_naming.md`](package_naming.md)**：新包使用四段式，存量包在下一次破坏性版本迁移。
本文只保留仓名、节点名、话题/tf、风格与 P4 历史；各层想改，仓名/节点/风格走 §8，包命名走 `package_naming.md` §10–§12，公共契约走 `interface_contract.md`。

---

## 1. 三层命名边界

| 层 | 标识 | 取值 | 谁在用 | 能否随系统改名 |
|---|---|---|---|---|
| **品牌层** | 组织名与战队资产 | `ZQU-Foray` · `foray_docs` · `foray_mcu` · `foray_mcu_controller` · `foray_web` · `foray-HelloWorld` · `*-foray-fork` | GitHub 组织页、战队文档、下位机与门户仓、上游 fork | ❌ 战队品牌，与软件系统无关 |
| **系统层** | 产品名 | **Diesel** | README、答辩材料、release tag 说明、日志头 | ✅ 就是它 |
| **代码层** | Git 仓库名 · ROS 节点名 · C++ 顶层命名空间标识 | `diesel_<domain>` · `diesel_<module>` · `diesel::` | 仓库 URL、源码、launch、`ros2 node list`、文档 | ✅ 跟随系统层（仓名由业务语义确定，节点名保持 `diesel_<module>`） |
| **生态层** | ROS 话题 · tf frame | `/localization/state` · `map`/`odom`/`base_link` | Nav2、RViz、robot_state_publisher、第三方插件、外队共享接口 | ❌ 见 §3 |

**软件包命名不属于上表的代码层规则。** ROS 2 包与独立协议库的包名、包目录、包级 CMake project 与目标、包内 C++ 命名空间/头文件路径、ROS 2 类型路径，统一由 [`package_naming.md`](package_naming.md) 规定；`diesel_interfaces` 及其他旧包名只是存量/历史，不得从仓名推导新包名。本表代码层曾在 P4 时期包含 ROS 包名与包内 namespace/include 根；这些旧规则现仅作为存量历史记录保留在 §2、§4，不再对新包生效。

一句话记法：**Diesel 的 Git 仓名、节点名与顶层代码标识用 `diesel`，只有 ROS 生态约定的话题与 tf frame 不动；软件包名按 [`package_naming.md`](package_naming.md)，不是仓名的复刻。**

---

## 2. 代码层标识规范（仓名、节点名与 P4 存量）

本章保留 **Git 仓库名、ROS 节点名、Python 相关约定**，以及 P4 迁移形成的**存量代码标识**。新软件包的名称与包级映射一律以 [`package_naming.md`](package_naming.md) 为准；本章的旧包名、旧 namespace/include 对应关系只是 P4 历史/存量记录，**不是新包规则**。

P4 时期的对应关系（历史）：

```
仓库 diesel_<domain>  →  P4 包 diesel_<domain>_<module>  →  namespace diesel::<domain>::<module>
                            include/diesel/<domain>/[<module>/]  ·  节点名 diesel_<module>
```

> 仓名与包名分离：Git 仓库名仍使用业务语义名 `diesel_<domain>`（见 §2.1），软件包名不再由仓名或 §2.1 的 domain 推导。ROS 节点名按 §2.3 保持独立。

### 2.1 仓名 / 存量包名 / 存量 namespace 的对应关系

Git 仓库名继续按本表的业务语义 domain 使用 `diesel_*`；**新包名、包目录、包级 namespace/include 根不在这里定义**，见 `package_naming.md` §2–§8。下表与代码块中的包名和 namespace 仅用于识别 P4 迁移后的存量代码和迁移历史（完成情况见 §6.1）：

```
diesel::<domain>              ← P4 存量：domain = 仓的领域名（见下表）
diesel::<domain>::<module>    ← P4 存量：module = 旧包名去掉 diesel_<domain>_ 前缀后剩下的部分
diesel::<domain>::<module>::detail       ← 实现细节（内部可见）
diesel::<domain>::<module>::test_support ← 测试辅助
```

| 旧仓名 | 当前仓名 | domain（仓名） | 存量包/协议前缀（P4 历史） | namespace / 协议生成物示例（存量或目标，见 §6.1） |
|---|---|---|---|---|
| `foray_platform` | `diesel_platform` | `platform` | `diesel_platform_` | `diesel::platform` · `diesel::platform::hal` · `diesel::platform::driver::livox::detail` |
| `foray_localization` | `diesel_localization` | `localization` | `diesel_localization_` | `diesel::localization` · `diesel::localization::map` · `diesel::localization::ros::test_support` |
| `foray_interfaces` | `diesel_interfaces` | `interfaces`（接口/协议容器） | 协议与接口容器，无单一包前缀 | 存量协议生成物 `diesel::<protocol>`，如 `diesel::lower_link`；包名与包内映射按 `package_naming.md` |
| `foray_simulation` | `diesel_simulation` | `simulation` | `diesel_simulation_` | `diesel::simulation::bridge`（P4 目标示例；§6.1 记无 C++） |
| `foray_navigation` | `diesel_navigation` | `navigation` | `diesel_navigation_` | `diesel::navigation::planner`（P4 目标示例） |
| `foray_vision` + `foray_auto_aim` | `diesel_vision_frontend`（检测）/ `diesel_vision_backend`（融合 · 跟踪 · 瞄准） | `vision` | `diesel_vision_frontend_` / `diesel_vision_backend_` | `diesel::vision::frontend::…` / `diesel::vision::backend::…`（目标，见 §6.1） |
| `foray_decision` | `diesel_decision` | `decision` | `diesel_decision_` | `diesel::decision::tactic`（P4 目标示例） |

> **改名范围（P4 历史）**：上表 8 个仓（视觉分家后为 9 个）连同 `foray_ml` / `foray_robots` / `foray_ws`，共 11 个上位机仓
> 已按 P4 全部改为 `diesel_*`（2026-11-12）。`diesel_ml` / `diesel_robots` / `diesel_ws` 不参与编译装配，
> 所以没有 namespace 与 include 根。批次与逐仓回执见 [`diesel_naming_migration.md`](diesel_naming_migration.md)。
> P4 只做 `foray_* → diesel_*` 前缀切换，**不是** [`package_naming.md`](package_naming.md) 的四段式包名迁移；包名存量现状与后续迁移以该文为准。
>
> **不参与改名的仓**（`foray` 作为战队品牌保留）：`foray_docs`（战队文档）、`foray_mcu` / `foray_mcu_controller`（下位机）、
> `foray_web`（门户）、`foray-HelloWorld`（招呼仓），以及上游 fork 仓 `<upstream>-foray-fork`。
> 判据是「是否属于 Diesel 上位机软件栈」——只有上位机仓编译成一个系统，其余仓不参与编译装配。

**仓名规则（继续有效）**

- Git 仓库名 = `diesel_<domain>`，domain 取上表的业务领域名；仓库名保留业务语义，**不套用包的四段式模板**。
- 仓库名不因包升级或包改名而自动改名；包名也不从仓名推导。仓名与包名的独立性以 [`package_naming.md`](package_naming.md) §1.2、§6 为准。
- 新仓沿用业务语义命名；仓库是否属于上位机软件栈按上面的改名范围判断，不由是否含有 ROS 包决定。

**存量包名规则（仅 P4 历史）**

- P4 期间 ROS 包名 = `diesel_<domain>_<module>`，**只换前缀、保留原有结构**：`foray_localization_map` → `diesel_localization_map`，
  `foray_platform_driver_livox` → `diesel_platform_driver_livox`。
  后端两个包 `foray_rmul_2027_field` / `foray_simulation_bringup` 不以 domain 开头，同样只换前缀：
  `diesel_rmul_2027_field` / `diesel_simulation_bringup`。这是历史记录，不是新包模板。
- 新包不得沿用 `diesel_<domain>_<module>` 模板；必须按 [`package_naming.md`](package_naming.md) §2 的四段式（`diesel_<family>_<role>_<domain>`）命名。存量包在下一次破坏性版本按该文 §10 迁移。
- 消息/服务/动作包的新包名由 `package_naming.md` 的 ROS Role `interfaces` 与作用域决定；`diesel_interfaces` 是存量仓/接口容器，**不是**新接口包的默认名。ROS 生成类型由实际包名决定（`<package_name>::msg::X`，见 `package_naming.md` §8.2）。
- 存量迁移时 `package.xml` 的 `<name>` 与 `<depend>`、`CMakeLists.txt` 的 `project()`、包目录名、launch 的 `package=`、`.repos` 的 pin 仍需同 PR 对齐；新包的完整映射与校验口径见 `package_naming.md` §6–§8、§12。

**存量 namespace 与硬规则（P4 历史）**

- ✅ P4 存量包的第一段命名空间是 `diesel`，第二段是上表 domain；这是历史映射，不是新包规则。
- ❌ 存量代码不得用**包名整体**当 namespace：包 `diesel_localization_map` 对应的是 `diesel::localization::map`，
  既不是 `diesel::localization_map`，也不是叠一层前缀的 `diesel::diesel_localization_map`。
- ❌ 存量代码不得跳层或叠组织名：`diesel::hal`（缺 domain）、`diesel::platform::foray_platform_core`、`diesel::foray::…` 均为历史迁移中禁止的写法。
- ⚠️ 在 `diesel::localization::map` 等末段与标准库名相同（如 `map`）的命名空间内**禁用 `using namespace std;`**
  ——否则可读性与 ADL 推理都会受干扰。新包的 C++ 命名空间由 [`package_naming.md`](package_naming.md) §8 规定，不得套用本节的旧 `diesel::<domain>::<module>` 形式。

> **生成代码的 namespace 只能通过生成器改（P4 存量）。** `diesel_interfaces/generated/lower_link.hpp` 里的
> `diesel::lower_link` 是既有生成器（如 `scripts/gen_lower_link.py` 参照 `protocol/lower_link.yaml`）的产物：
> 要改这类存量生成物的命名空间，必须改生成器模板再重新生成，**不要手改 `generated/` 下的文件**（下次生成即被覆盖）。
> 这是 P4 存量协议的形态；新协议包的生成物命名空间、头文件根与生成器规则按 [`package_naming.md`](package_naming.md) §8.2，存量生成器在下一次破坏性版本迁移（该文 §10）。
> 另一方面，ROS 消息/服务/Action 的生成类型由**实际包名**自动决定（`<package_name>::msg::X`），不套额外前缀，见 `package_naming.md` §8.2。

### 2.2 存量 include 根：`include/diesel/<domain>/…`（P4 历史）

> 以下为 P4 迁移后的**存量** include 根，只用于识别与维护存量代码。**新包不得照抄**：新包头文件根为 `package_naming.md` §8.1 的 `include/diesel/<family>/<role>/<domain>/`。

```cpp
// 存量示例（P4 已迁移；新包勿照抄）
#include "diesel/localization/geometry.hpp"      // 原 foray/localization/（diesel_localization_core 包）
#include "diesel/localization/map/grid.hpp"      // 原 foray/localization_map/（diesel_localization_map 包）
#include "diesel/platform/hal/can.hpp"           // 原 foray/platform/hal/（diesel_platform_core 包）

// ❌ 禁止的 foray/ 前缀或省略 diesel/ 的 include
#include "foray/localization/geometry.hpp"
#include "localization/geometry.hpp"
```

- P4 存量包的 include 根为 `<pkg>/include/diesel/<domain>/[<module>/]`。
  目录层级与存量 namespace 层级**一一对应**：`diesel::localization` → `diesel/localization/`，
  `diesel::localization::map` → `diesel/localization/map/`。有 module 层就不许省。
- 对存量迁移，`CMakeLists.txt` 的 `include_directories` 与 `install(DIRECTORY include/)` 不用改（按目录整体安装）；但 `find_package()` / `ament_target_dependencies()` 里列的包名要随 P4 包改名同步（见 §4.4）。新包的 include/CMake 规则以 `package_naming.md` §7–§8 为准。
- 头文件名保持 `snake_case.hpp`（新包同样适用）。

### 2.3 ROS 节点名：`diesel_<module>`

```cpp
// ✅
rclcpp::Node("diesel_map_server")
// ❌
rclcpp::Node("foray_map_server")
```

节点名对 `ros2 node list`、`ros2 launch` 的 `__node:=` 重映射、以及排障脚本可见，属于**代码层**，跟随系统名。
launch 文件里如果用了节点名匹配，改名时要一起改（同一 PR 内完成）。
**节点名由本文规定，不属于 `package_naming.md` 的包命名范围**：软件包采用四段式包名，不自动改变其 ROS 节点名；要调整节点名体系，仍按本文章节及 §8 的变更流程处理。

### 2.4 Python

Python 侧没有可分发的包命名空间（launch / scripts 直接跑），因此**不引入 `diesel_` 模块前缀**。
只需两件事：对齐 §5 的 `ruff` / `black` 配置；把 launch 里引用的**包名**对齐到当前有效包名——新包按 `package_naming.md` 的四段式，存量包保持 P4 形式（那是 ROS 包名，不是 Python 模块名）。

---

## 3. 不变量：只留两样

| 对象 | 现状 | 为什么不动 |
|---|---|---|
| **ROS 话题** | `/localization/state`、`/localization/relocalize` 等 | 已有**模块域前缀**，语义清晰，与 [`repository_structure.md`](repository_structure.md) §6.6 的 scope 词表同构。加 `/diesel/` 只是重复一次系统名，收益为零，却会波及 Nav2 插件、`foray_robots` 的参数文件与跨队共享接口。 |
| **tf frame** | `map` / `odom` / `base_link` / 传感器 frame | ROS 生态约定名（REP-105），Nav2、robot_state_publisher、RViz 与第三方插件全部硬依赖。加前缀会直接打断 `tf2` 链路。 |

**仓名与包名为什么不在此列。** Git 仓库名保留业务语义名（§2.1），不因系统名或包名而放弃业务识别；软件包名的规则、迁移和成本由 [`package_naming.md`](package_naming.md) 单独管理（新包强制四段式、存量在下一次破坏性版本迁移）。改包名确实要同步 `.repos` 的 pin、`package.xml` 的 `<depend>`、launch 的 `package=` 与 `install/` 目录名；这份成本在包命名规范中处理，不由话题/tf 的不变量决定。话题与 tf 的处境相反：它们已经有正确的语义（`/localization/state` 本来就说明了模块与实体），改名只增加噪声，风险却是打断别人的 `tf2` 与 Nav2 配置。

> **ROS 消息/服务/动作生成的 C++ 类型**由实际包名直接决定（`<package_name>::msg::X`、`<package_name>::srv::X`、`<package_name>::action::X`）。这部分是生成代码，不手写、不要套额外的 `diesel::` 前缀；新包的生成类型规则与映射见 [`package_naming.md`](package_naming.md) §8.2。包名改变后必须清理并重建（如 `rm -rf build install log`），否则 `install/` 里会残留旧包名的头文件。

---

## 4. 旧 → 新映射表（P4 历史）

> 本章仅记录 **P4（`foray` → `diesel`）** 的迁移映射，供理解存量代码与历史回执；不是新包命名规则，也不得作为下一次四段式包名迁移的模板。新包与后续包名迁移统一按 [`package_naming.md`](package_naming.md) §2–§10。

P4 迁移时照抄。§4.1–4.3 是**代码内的字符串替换**，顺序自上而下（先长后短，避免 `localization` 先吃掉 `localization_map`）；
§4.4 是 P4 仓名与存量包名前缀的重命名，顺序见 §6.3（历史）。

### 4.1 namespace

| 旧 | 新 |
|---|---|
| `namespace foray::localization_relocalization` | `namespace diesel::localization::relocalization` |
| `namespace foray::localization_map` | `namespace diesel::localization::map` |
| `namespace foray::localization_ros` | `namespace diesel::localization::ros` |
| `namespace foray::localization` | `namespace diesel::localization` |
| `namespace foray::platform` | `namespace diesel::platform` |
| `namespace foray::<protocol>`（生成物，如 `foray_interfaces/generated/lower_link.hpp` 里的 `foray::lower_link`） | `namespace diesel::<protocol>`——改 `scripts/gen_lower_link.py` 模板后重新生成 |
| `foray::` 的其他任何出现（含 `} // namespace` 尾注释、限定调用 `foray::x::y`） | `diesel::` |

### 4.2 include 根

| 旧目录 | 新目录 |
|---|---|
| `include/foray/localization_relocalization/` | `include/diesel/localization/relocalization/` |
| `include/foray/localization_map/` | `include/diesel/localization/map/` |
| `include/foray/localization_ros/` | `include/diesel/localization/ros/` |
| `include/foray/localization/` | `include/diesel/localization/` |
| `include/foray/platform/…` | `include/diesel/platform/…` |

> 目录迁移用 `git mv`（保留历史），不要用 `cp` + `rm`。

### 4.3 节点名与字符串常量

| 旧 | 新 |
|---|---|
| `"foray_map_server"` | `"diesel_map_server"` |
| `"foray_livox"` | `"diesel_livox"` |
| launch / 参数 / 测试里的其他 `foray_*` 节点名 | `diesel_*` |

### 4.4 仓名与存量 ROS 包名（P4 历史）

仓库名（GitHub 上重命名，旧 URL 会 302 重定向到新地址）：

| 旧仓名 | 新仓名 |
|---|---|
| `foray_platform` | `diesel_platform` |
| `foray_localization` | `diesel_localization` |
| `foray_interfaces` | `diesel_interfaces` |
| `foray_simulation` | `diesel_simulation` |
| `foray_navigation` | `diesel_navigation` |
| `foray_vision` + `foray_auto_aim` | `diesel_vision_frontend`（检测）/ `diesel_vision_backend`（融合 + 跟踪 + 瞄准） |
| `foray_decision` | `diesel_decision` |
| `foray_ml` | `diesel_ml` |
| `foray_robots` | `diesel_robots` |
| `foray_ws` | `diesel_ws` |

ROS 包名（P4 迁移时的 10 个包，只换前缀）：

| 旧包名 | 新包名 |
|---|---|
| `foray_localization_bringup` | `diesel_localization_bringup` |
| `foray_localization_core` | `diesel_localization_core` |
| `foray_localization_map` | `diesel_localization_map` |
| `foray_localization_relocalization` | `diesel_localization_relocalization` |
| `foray_localization_ros` | `diesel_localization_ros` |
| `foray_platform_core` | `diesel_platform_core` |
| `foray_platform_driver_hikvision` | `diesel_platform_driver_hikvision` |
| `foray_platform_driver_livox` | `diesel_platform_driver_livox` |
| `foray_rmul_2027_field` | `diesel_rmul_2027_field` |
| `foray_simulation_bringup` | `diesel_simulation_bringup` |

> （P4 历史）迁移时一个包名分布在**五个必须同步的位置**：`package.xml` 的 `<name>` 与 `<depend>`、`CMakeLists.txt` 的 `project()`、
> 目录名 `src/<pkg>/`、launch/py 里的 `package='<pkg>'`、`.repos` 的 pin（仓内存在 `.repos` 时同改，没有则忽略）。
> 缺一个就是 `colcon build` 找不到依赖。**改完必须 `rm -rf build install log`**——`install/` 按包名建目录，
> 不清掉会同时留着新旧两套头文件，编译器可能吃到旧那份。执行顺序见 §6.3（历史）。
>
> 以上是 P4 只换前缀的结果，**不表示**这些包已经按四段式包名迁移；存量包现状与下一次破坏性迁移见 [`package_naming.md`](package_naming.md) §9–§10。后续新包不得沿用这些名字作为模板。
>
> P4 期间/之后仿真仓另新增 `diesel_sim_mcu` / `diesel_sim_tools` 两个包（沿用 `diesel_sim_` 前缀，属存量旧式），不在上表里；它们同样受 `package_naming.md` 的存量迁移策略约束。

### 4.5 迁移前先自查（P4 历史）

```bash
# P4 历史自查清单（仅用于理解旧迁移；新包命名检查见 package_naming.md §12）
grep -rn 'namespace foray\|foray::' --include='*.hpp' --include='*.cpp' --include='*.h' --include='*.cc' .
grep -rn '#include [<"]foray/' --include='*.hpp' --include='*.cpp' --include='*.h' .
find . -type d -name foray -path '*/include/*'
grep -rn 'Node("foray_\|"foray_[a-z_]*"' --include='*.cpp' --include='*.py' .
# 包名与目录（这一组容易被忘）
grep -rn '<name>foray_' --include='package.xml' .
grep -rn 'project(foray_' --include='CMakeLists.txt' .
grep -rn "package=['\"]foray_" --include='*.py' --include='*.xml' --include='*.yaml' .
find . -maxdepth 3 -type d -name 'foray_*' -path '*/src/*'
```

---

## 5. 代码风格的唯一源

风格配置**不再各仓自己定**，canonical 放在组织仓库：

| 文件 | 位置 | 作用 |
|---|---|---|
| `.clang-format` | [`ZQU-Foray/.github/config/.clang-format`](https://github.com/ZQU-Foray/.github/blob/main/config/.clang-format) | C/C++ 唯一风格（4 空格 · LF · 100 列 · 指针左靠） |
| `pyproject.toml` | [`ZQU-Foray/.github/config/pyproject.toml`](https://github.com/ZQU-Foray/.github/blob/main/config/pyproject.toml) | `ruff` + `black` 的唯一配置（py310 / 88 列） |
| `.editorconfig` | [`ZQU-Foray/.github/config/.editorconfig`](https://github.com/ZQU-Foray/.github/blob/main/config/.editorconfig) | 缩进 / 换行 / 末尾空行 / 编码，编辑器侧的兜底 |

**用法**：新建仓直接复制这三个文件到仓根；已有仓覆盖为 canonical 版本后跑一次格式化，单独提交 `chore(style):`。用法与各仓自建校验方式见 [`ZQU-Foray/.github/config/README.md`](https://github.com/ZQU-Foray/.github/blob/main/config/README.md)。

> **当前状态（2026-12-19 核实）**：`ZQU-Foray/.github` 的 `config/` 下已存在上面三个 canonical 文件；但组织 CI 的旧模板机制已调整：
> `workflows/ci-template.yml` 已删除（[`.github#27`](https://github.com/ZQU-Foray/.github/pull/27)）；当前组织工作流已核实没有 `namespace-guard` / `style-config` 作业，组织 CI 现为四个公共门禁（[`.github#26`](https://github.com/ZQU-Foray/.github/pull/26)）。
> 因此本节规定的是**风格配置来源**，不表示存在组织级 `style-config` 作业；各仓复制 canonical 并在本仓 CI 自建校验，具体以 `.github/config/README.md` 与各仓配置为准。

### 5.1 迁移前的实际差异（2026-11-03 盘点）

> 表内是 2026-11-03 的盘点快照（仓名已按 §4.4 改写为 `diesel_*`）；仓根文件的实际状态以各仓为准。

| 仓 | `.clang-format` | `pyproject.toml` | 处理 |
|---|---|---|---|
| `diesel_platform` | 34 行组织版 | 无 | 复制 canonical，补 pyproject |
| `diesel_simulation` | 34 行组织版 | 15 行（含 black 段） | 替换为 canonical |
| `diesel_interfaces` | 34 行组织版 | 无 | 替换为 canonical（含生成器脚本） |
| `diesel_localization` | **10 行精简版**（缺 `AllowShortIfStatements` 等） | 5 行（仅 ruff target-version） | **必须替换**，否则与其它仓格式化结果不一致 |
| `diesel_navigation` | 缺失 | 无 | 补 |
| 其余仓 | 缺失 | 无 | 建仓时复制 |

### 5.2 命名风格（语言层约定，不变）

| 项 | 规则 |
|---|---|
| Python | 变量/函数 `snake_case` · 类 `PascalCase` · 常量 `UPPER_SNAKE_CASE` · 私有 `_` 前缀 |
| C/C++ | 变量/函数 `snake_case` · 结构体/类 `PascalCase` · 宏/枚举 `UPPER_SNAKE_CASE` |
| 文件 | C++ `snake_case.hpp/.cpp` · Python `snake_case.py` · launch `<功能>.launch.py` |

---

## 6. P4 迁移状态与历史机制

> 本节保留 P4 命名迁移的收尾记录与当时设计的组织门禁方案，供追溯；其中 `.diesel-naming` / `namespace-guard` / `style-config` 属于**历史设计/未作为当前组织 CI 机制生效**，不是当前可依赖的门禁。包名四段式迁移与存量现状不在本节，见 [`package_naming.md`](package_naming.md) §9–§10。

P4 代码仓改名由**各仓负责人**自行跟进，组织当时计划只提供规范与门禁。以下是历史方案：每个仓在仓根放一个声明文件 `.diesel-naming`，当时的 CI 设计据此决定严格程度（**该机制未作为当前组织 CI 生效**）：

```yaml
# 历史设计示例：.diesel-naming —— 并非当前组织 CI 的生效配置
mode: migrating        # enforced | migrating | na
owner: 导航组
note: 预计 11 月第三周完成
```

| mode | namespace-guard（历史设计） | style-config（历史设计） | 用于 |
|---|---|---|---|
| `enforced` | 发现 `foray::` / `include "foray/` 即 **失败** | 配置与 canonical 不一致即**失败** | 已迁移完成的仓 |
| `migrating` | 只输出**警告注释**，作业通过 | 同上，只警告 | 迁移中的仓 |
| `na` | 跳过 | 跳过 | 非 C++ 仓 / 元仓 / 文档仓 |

> 历史设计：声明文件缺失时，CI 按 `migrating` 处理并给出一条提示——当时的目标是保证新仓和空仓不会因为还没改名就红。

> **当前状态（2026-12-19 核实）**：组织 `.github` 当前工作流没有读取 `.diesel-naming` 的 `namespace-guard` / `style-config` 作业，也没有 `workflows/ci-template.yml`；旧 #8 模板方案已被后续组织 CI 调整取代（#26、#27，见 §7）。已核查的 6 个代码仓未发现 `.diesel-naming`，但**不据此推断所有仓库或全组织都不存在**；各仓实际文件以仓内为准。本节其余内容均为 P4 历史/目标记录，不构成现状门禁或新包规范。

### 6.1 各仓 P4 状态（2026-11-16 历史快照）

> 仓名与包的 P4 前缀改名已完成；下表是 2026-11-16 的 **namespace / include 根历史快照**，不是当前状态承诺。存量仓库现状以各自实际为准；包名（含四段式迁移）一律以 [`package_naming.md`](package_naming.md) 为准。

| 仓 | 现状 | 还差什么 |
|---|---|---|
| `diesel_platform` | 包 `diesel_platform_core` / `_driver_hikvision` / `_driver_livox`；namespace 已是 `diesel::platform::<module>`（含 `::config`、`::driver::hikvision::detail`、`::test`）；include 根 `include/diesel/platform/…` | 无（§4.1 已达标） |
| `diesel_localization` | 5 个包已改名；namespace **仍是平铺** `diesel::localization_map` / `diesel::localization_ros` / `diesel::localization_relocalization` | 收敛成 `diesel::localization::<module>`：`git mv` 目录 + 按 §4 顺序替换 |
| `diesel_vision_frontend` / `diesel_vision_backend` | 单包平铺：包名 `diesel_vision_backend`、namespace `diesel_vision_backend`、include 根 `include/diesel_vision_backend/`（P4 历史快照） | P4 历史目标为收敛成 `diesel::vision::frontend` / `diesel::vision::backend`；新包与目录命名一律按 [`package_naming.md`](package_naming.md)，不再回填本文 |
| `diesel_interfaces` | 无手写 C++，协议生成器的产物 namespace 跟模板走（`scripts/gen_*.py`） | 无 |
| `diesel_simulation` | 无 C++，包为 `diesel_rmul_2027_field` / `diesel_sim_mcu` / `diesel_sim_tools` / `diesel_simulation_bringup` | 无 |
| `diesel_navigation` / `diesel_decision` | 骨架，尚无 C++（P4 历史快照） | 新建包按 [`package_naming.md`](package_naming.md) 的四段式与包级 namespace 规则；不得再按本节旧 `diesel::<domain>::<module>` 建新包 |
| `diesel_ml` / `diesel_robots` / `diesel_ws` | 已改名，非编译单元 | 无 |
| `foray_docs` / `foray_mcu` / `foray_mcu_controller` / `foray_web` | 非上位机软件栈 | 不改名 |

### 6.2 五步迁移法（P4 历史，单仓 namespace 部分）

> 以下仅为 P4 历史操作方法，不适用于新包；新包直接按 [`package_naming.md`](package_naming.md) 建包。P4 时只改 namespace / include 根 / 节点名；包名与仓名见 §6.3，包名必须在同一个 PR 内一起改，否则 `colcon build` 会在中途编不过。

```bash
# 1. 从 dev 切分支
git checkout dev && git pull && git checkout -b refactor/diesel-namespace

# 2. 目录先动（git mv 保留历史）
git mv src/*/include/foray/localization_map src/*/include/diesel/localization/map   # 逐包做

# 3. 代码替换（按 §4 顺序，先长后短）
grep -rl 'foray::localization_relocalization' --include='*.hpp' --include='*.cpp' . | xargs sed -i 's/foray::localization_relocalization/diesel::localization::relocalization/g'
# …同理处理 localization_map / localization_ros / localization / platform

# 4. include 与节点名
grep -rl '#include [<"]foray/' --include='*.hpp' --include='*.cpp' . | xargs sed -i 's|\(#include [<"]\)foray/|\1diesel/|g'

# 5. 验证（在容器里，不要在宿主上试）
docker exec foray_sim_run bash -lc 'source /opt/ros/humble/setup.bash; cd /ws && colcon build --base-paths src --packages-select <pkgs> && colcon test && colcon test-result --all'
```

P4 历史方案是全部通过后把 `.diesel-naming` 的 `mode` 从 `migrating` 改成 `enforced`，再开第二个 PR 对齐风格配置；该门禁未作为当前组织 CI 生效，不应作为现在的完成条件。

### 6.3 仓名与包名的改名顺序（P4 历史）

> 以下为 P4 历史顺序记录。今后**仓改名**只处理仓名与仓外引用，不自动改包名；**包名迁移**按 [`package_naming.md`](package_naming.md) §10 独立进行，`.diesel-naming` / CI 步骤属历史设计，当前不再作为组织门禁。

**前提：先等 open PR 合完**——改名会重写大量文件路径，未合并的 PR 必然冲突，rebase 的成本高于等几天。
（P4 改名时列的那批 PR 早已合入，现在再动 namespace 层面的目录，只受当时 open 的 PR 影响。）

单仓顺序（P4 历史）：**1–5 在同一个 PR 里完成，6–7 合并后做。**

1. **先记基线**：在容器里跑一次 `colcon build` + `colcon test`，确认改之前是绿的（否则改完分不清是谁的锅）。
2. **包名与目录**：`git mv src/<old_pkg> src/<new_pkg>`，改 `package.xml` 的 `<name>` / `<depend>`、
   `CMakeLists.txt` 的 `project()`、launch 里的 `package=`。
3. **namespace / include 根 / 节点名**：按 §4.1–4.3 替换（先长后短）。
4. **清干净重建**：`rm -rf build install log` 再 `colcon build`。
   包名变了，`install/` 下旧包的目录不会自动消失，会和新包同时存在。
5. **收紧门禁（P4 历史方案）**：`.diesel-naming` 改成 `mode: enforced`，推 PR、等 CI 绿、合并；该门禁未作为当前组织 CI 生效。
6. **GitHub 仓改名**：`gh repo rename diesel_platform --repo ZQU-Foray/foray_platform`。
   旧 URL 会自动 302 到新地址，但本地 clone 要跟上：`git remote set-url origin https://github.com/ZQU-Foray/diesel_platform.git`，
   目录名建议同时 `mv foray_platform diesel_platform`（否则容器挂载与文档路径全是旧名）。
7. **同步仓外引用**：组织 `.github/CODEOWNERS`、`foray_docs` 里的仓库链接、`diesel_robots` 的启动脚本与参数、
   以及 `foray_sim_run` 容器——它的 `/ws/src` 挂载路径是按仓名写死的，仓目录改名后要么更新启动脚本，要么重建容器。

> **P4 为什么先改包名再改仓名（历史）**：当时包名与目录要一起换成新前缀，仓改名只是 GitHub 侧的一次操作，随时能补；包名/目录不对齐，代码根本编不过，反过来做会让每个仓在最长的窗口里处于编不过的状态。现在仓名与包名已独立治理：仓改名不要求先改包名，包名迁移按 [`package_naming.md`](package_naming.md) §10 执行。

---

## 7. 门禁与检查

> P4 设计的组织 CI 模板门禁没有作为当前机制落地：`workflows/ci-template.yml` 已删除（[`.github#27`](https://github.com/ZQU-Foray/.github/pull/27)），当前组织工作流中没有 `namespace-guard` / `style-config` 作业、组织 CI 现为四个公共门禁（[`.github#26`](https://github.com/ZQU-Foray/.github/pull/26)；2026-12-19 核实）。下表保留 P4 历史设计，供追溯；它不是当前可依赖的 CI，也不适用于新包。

| 作业（P4 历史设计） | 检查内容 | 失败条件 |
|---|---|---|
| `namespace-guard` | `namespace foray` / `foray::` / `#include "foray/` / 遗留 `include/foray/` 目录 / `Node("foray_*")` / `package.xml` 的 `<name>foray_*` / `CMakeLists.txt` 的 `project(foray_*` | 仅 `mode: enforced` 时失败；`migrating` 输出警告 |
| `style-config` | 仓内 `.clang-format`、`pyproject.toml` 与 `config/` canonical 逐字节比对 | 仅 `mode: enforced` 时失败；`migrating` 输出警告 |

本地自查：风格配置可直接与 §5 的 canonical 比对（命令仍有效）；`foray` 搜索仅供 P4 存量追溯，不是新包命名检查（新包结构判据见 [`package_naming.md`](package_naming.md) §12）：

```bash
diff -u <(curl -fsSL https://raw.githubusercontent.com/ZQU-Foray/.github/main/config/.clang-format) .clang-format
# P4 历史：grep -rn 'namespace foray\|foray::' --include='*.hpp' --include='*.cpp' . | head
```

---

## 8. 变更流程

- 本文与 `config/` canonical 文件**同 PR 修改**，不允许只改一边。
- 包名、包目录、包级 CMake / namespace / include / ROS 自动类型映射以 [`package_naming.md`](package_naming.md) 为唯一权威；修改包命名边界须改该文并按 §11 评审，不能只改本文。
- 改命名边界（§1 三层、§3 不变量）需要先在 Discussions 投票，并在本文件头部记录结论与日期。
- 单纯补一张映射表条目、修错别字、更新迁移状态：直接 PR 到 `main`（文档仓免三级分支，见 `repository_structure.md` §6.1）。
- **仓名与包名分治**：仓改名按 §6.3（仅仓名与仓外引用），不要顺手改包名；存量包名的破坏性迁移按 [`package_naming.md`](package_naming.md) §10 整体进行，不要为了"顺手统一"单独改某一个包——装配链会断，别人拉下来就编不过。

---

## 9. 现状速查

```text
组织/品牌       ZQU-Foray · foray_docs / foray_mcu / foray_web     （不变）
系统名          Diesel                                             （投票结果）
仓库名          diesel_<domain>                                    （仓名规则继续有效）
新包名          diesel_<family>_<role>_<domain>                     （唯一权威：package_naming.md）
存量包名        diesel_<domain>_<module> 等 P4 旧式                 （不是新包模板；迁移见 package_naming.md §9–§10）
C++ namespace   存量 diesel::<domain>::<module>；新包 diesel::<family>::<role>::<domain>（package_naming.md §8）
include 根      存量 include/diesel/<domain>/…；新包 include/diesel/<family>/<role>/<domain>/（package_naming.md §8）
ROS 节点名      diesel_<module>
协议 namespace  diesel::<protocol>（存量 P4 记录；proto 生成物规则见 package_naming.md §8.2）
话题            /<module>/<entity>                                 （不变）
tf frame        map / odom / base_link …                           （不变）
风格配置        .github/config/ 下的三个文件（唯一源；用法见 .github/config/README.md）
```
