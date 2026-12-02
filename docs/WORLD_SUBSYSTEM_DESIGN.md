# Agentic TRPG — World Subsystem Design

## 从这里开始

- 确认 World、Scene、对象和状态读写由谁负责，读 [§2](#2-职责与依赖-decided) 和 [MC §2.3a](MODULE_CONTRACTS.md#23a-实例字段关联与局部准入-decided)。
- 配置对象能力或复用公开操作，读 [§3 可选能力组合](#3-可选能力组合-decided-proposed) 和 [§3.1 锁具公开路径](#31-锁具公开路径)。
- 改容器重量或缓存，读 [§2.1b](#21b-容器重量派生与跨操作复用) 及 [实例归属与验收记录](reviews/RUNTIME_INSTANCE_OWNERSHIP.md)。
- 查一扇门变更会影响哪些场景的光照，读 [门与通路的光照依赖](#20d-门与通路的光照依赖)。查单格和整场景的读取边界，读 [§2.0b](#20b-grid-运行时输入复用-decided)。
- 核对其他已实现的 World 能力，从 [§1.1 能力表](#11-当前实现与目标的区别) 开始。历史分支和原验收记录见 [§6](#6-后续落实与修订关系)。

## 1. 基线、范围与规则依据

规则、世界观与工程资料统一登记于 [References](REFERENCES.md)。2026-10-21 的分支核对保留在 [MC §1.7](MODULE_CONTRACTS.md#17-2026-10-21-运行时复用与资料核对)，当前 World 行为见 §1.1。

本设计使用 **D&D 2024 修订规则：PHB 2024、DMG 2024、MM 2025、SRD 5.2.1**。这里的组件、字段和职责是项目工程设计，**不是官方数据库规范，也不宣称覆盖全部规则书**。官方版本依据：[PHB 2024](https://www.dndbeyond.com/posts/1810-updates-in-the-players-handbook-2024)、[DMG 2024](https://wpn.wizards.com/en/products/2024-dungeon-masters-guide)、[MM 2025](https://www.dndbeyond.com/posts/1913-updates-in-the-monster-manual-2025)、[SRD 5.2.1 发布与下载](https://www.dndbeyond.com/srd)。2026-10-15 核对公开版本信息及下列 SRD 条目；未逐章核对三本完整规则书，不从版本信息推断具体机制支持。

| 设计关注点 | 本次核对的公开依据 | 使用边界 |
|---|---|---|
| 对象互动与战斗时序 | [SRD 5.2.1](https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.1.pdf#page=11) p.11–12 Interacting with Objects、p.13–14 Combat | 对象互动需要按情境处理；本文不统一规定开门/取物/撬锁都免费或都耗 Action，具体成本/资格由 RE 的受支持规则或显式裁决决定 |
| 光照与遮蔽 | 同一 [SRD](https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.1.pdf#page=11) p.11 Vision and Light，p.15 Cover | 区分视觉遮蔽、遮挡和机械 Cover；不把阻挡移动等同阻挡所有感官，具体感官例外逐项待确认 |
| 物体受损 | 同一 [SRD](https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.1.pdf#page=180) p.180 Damage Threshold | 阈值是有条件适用的规则概念，不能给所有物体默认加阈值；材质 AC/HP 表、免疫/抗性和破坏后果的具体取值/映射 **待确认** |
| 环境与陷阱 | 同一 [SRD](https://media.dndbeyond.com/compendium-images/srd/5.2/SRD_CC_v5.2.1.pdf#page=195) p.195 Environmental Effects、p.199 Traps | 仅确认可供逐项映射的条目；DC、触发/解除、伤害和时序未在本文列为已核实规则 |
| 持续魔法区域 | SRD Spells 与具体已启用法术条目 | 本次不规定统一法术公式；区域、移动、进入/离开/回合触发、集中与到期须逐法术核实并由 RE 执行，**待确认** |

World 覆盖世界时间、场景、空间/地形/障碍、基础对象、位置关系、物体耐久、开合/通路、锁具、容器/资源、光源/遮蔽、环境、陷阱/危险、隐藏与感官来源、通用交互、持续魔法区域的建模方向。**组件目录不是当前 MVP 全部完成清单**：按 MVP 已选场景启用最小能力，缺口明确拒绝/记录。车辆、荒野旅行、巢穴、位面和 Bastion 为 **后续扩展**，不成为当前 MVP 门槛，不因此扩大内容或引入完整物理模拟。

### 1.1 当前实现与目标的区别

以下核对 SM `4d62c6e` 的公开路径、源码和代表性回归。架构规则见本文章节和 [Module Contracts](MODULE_CONTRACTS.md)。这里记录能从已提交代码和测试确认的行为，本轮未重跑这些业务回归。

| 任务 | 当前行为 | 仍需单独验证的范围 |
| --- | --- | --- |
| 首次进入或重访场景 | SceneLifecycle 创建实例并保留已有环境和配置。预初始化及 NPC 跨场景移动不增加 PC 访问数。[生命周期回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_scene_lifecycle.py) | 完整 Scene 协调职责见 §2.0。 |
| 开门、解锁和障碍 | 非战斗的开合、锁闩和凭据按对象能力检查。撬锁、强行开启和解除卡住适用受支持的 RE 检定。[实际检定回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_openable_checks.py)。[开合边界](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_openable_boundaries.py) | 非战斗命令在活跃战斗中被拒绝。Arcane Lock 和 Knock 在所测路径拒绝且不花资源。 |
| 容器与装备 | PutItem／TakeItem 复核子树、相关祖先容量和访问权限，同事务维护位置与库存。当前重量可在同一有效运行版本跨命令复用。已支持的装备按具体物品实例绑定。[容器准入](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_container_admission.py)、[装备绑定](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_equipment_instance_bindings.py) | 部分数量转移、通用调谐与持续效果生命周期扩展仍需单独核对。 |
| 通路、动态障碍与灯光 | 门变更沿共享索引取实际通路的端点场景，详见 [§2.0d](#20d-门与通路的光照依赖)。Light 对已支持的灯具模式、携带与容器透射提供投影。筛查局部占格使用局部依赖。[通路索引回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_runtime_passage_index.py)、[光照回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_world_lights.py)、[空间回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_object_spatial_service.py) | 要读完整场景时仍可能组装场景贡献。某些动态几何的光照或战斗查询明确返回未知或不支持。 |
| 环境与防护 | 已有授权环境读写、场景未进入时的预先修改，以及由真实物体姿态参与的防雨、防风投影。来源和防护版本分别追踪。[环境与物体防护回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_environment_service.py)、[版本回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_environment_versions.py) | 测试 Effects 提供方只能证明接口边界。生产法术、地形及消费规则按各真实路径核对。 |
| 世界时间 | 创建时固定 `world-time/1` 或 legacy 时钟。已支持换算、边界、显式倍率、暂停和有界推进。[时钟与重启回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_world_time_service.py)、[时间协调回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_session_time_coordination.py) | 时间适配逐个消费者验证。秒制不自动启用旧有 NPC 消费者。 |

## 2. 职责与依赖 `[DECIDED]`

StateMachine 是统一 API 和组件装配入口；WorldHandler / Service 编排世界操作，WorldFacts 读写所属事实，导航、时间、空间查询、规则适配与事件取证等按需作为 Supporting Components。通过显式依赖引用 CharacterFacts、Activity、CombatRecords、Effects 和共享 SqliteStore，不给每个对象类型配置一个 Handler，不机械套用全部层次，不强制 ECS。

**WorldFacts** 管场景、空间、对象、物体耐久、门锁、容器、物品实际位置关系及世界时钟。**CharacterFacts / 角色机械组件** 管唯一实际角色位置、HP、资源和装备。**CombatRecords** 管战斗运行记录；**Activity** 管进行中的活动与执行进度；**Effects** 管持续效果及其自身进度/时钟。Facts / Records 是统一事实访问与受控修改组件；SQLite 持久保存事实，已加载有效事实由 Session RAM 提供运行读取。Handler 不是另一份事实仓库，规则判断/计算归 RE。

World 的对象位置查询可以解析携带者的实际角色位置，不能复制一份可写角色坐标。Effects 区域引用 World 空间，World 的光照/阻挡等查询消费相关效果；效果实例、集中与到期不在 World 再存一套。物体耐久与角色 HP 分责，Creature/Actor 的伤害不能因使用“对象”统称转到 World。

### 2.0 World 与 Scene 的结构 `[DECIDED]`

以下为目标责任图。已有 WorldObjectService 与 WorldTimeService；SceneService 的完整协调职责仍为目标，当前 main 已有 SceneLifecycleService 切片。WorldHandler 保留操作入口与协调，WorldFacts 提供受控事实接口，所有写入共用 SQLite 事务。

```mermaid
flowchart TD
    SM[StateMachine 统一入口与装配] --> WH[WorldHandler 操作入口与协调]
    WH --> WO[WorldObjectService 物体查询与能力分派]
    WH --> SC[SceneService 场景子系统协调 目标]
    WH --> WT[WorldTimeService 统一游戏时间]
    WO --> WF[WorldFacts 受控事实读写]
    SC --> WF
    WT --> WF
    WF --> RAM[Session 一致 RAM 读取与隔离候选]
    RAM --> TX[共享 SQLite 增量 COMMIT]
    TX --> PUB[发布 RAM 并维护相关索引和派生依赖]
```

顶层只展示 SceneService；内部四组件责任如下。不要求所有查询经过 SceneService，可按需要直接使用内部只读能力。正式名称沿用 WorldTimeService，TimeService 仅是讨论简称。

| Scene 内组件 | 目标责任 [DECIDED] | 代码状态 |
|---|---|---|
| SceneService | 初始化、进入／离开、访问记录、Flags、生命周期及内部协调 | 已有 SceneLifecycleService 受限切片；完整目标仍待落实 |
| GridService | 网格定义、坐标有效性、邻接、距离及共享基础空间结构 | 已有独立组件、GridReader／GridView；复用只读解析地图及基础拓扑。已覆盖的局部动态占用与候选准入见 [§2.0b](#20b-grid-运行时输入复用-decided) |
| TerrainService | 地表、地面高度、困难地形及通行属性；基础地形与受控变化 | 独立实现／综合合并 [NOT IMPLEMENTED]；对象造成的困难地形等读取 ObjectSpatial 投影，不复制为另一份可写地形 |
| EnvironmentService | 基础环境管理，结合局部空间防护与有效 Effects，查询位置／区域的实际环境 | 已有独立服务、受控导入／变化、双版本及有界缓存；正式提供方与兼容边界见 MC §1.4 |

10 月 18 日已迁出的对象／时间业务继续保留；当前分支又提取场景生命周期与 Grid 查询切片，并接入 Environment。WorldHandler 仍承担操作入口、授权／能力验证、移动／通路及事务协调等职责；不是仅剩空路由器。A1／A2 不因这些组件已存在而整体完成。

### 2.0a 共享空间与环境边界 `[DECIDED]`

所有组件共用 Scene Grid 与坐标标识，不各建一套 Cell。Character 拥有角色实际位置；WorldObject 拥有物体位置与动态空间贡献；Terrain 拥有基础地形及受控变化。空间派生结果不成为另一份可写事实，Grid 沿用既有几何规则。

环境初值来自 Package 是目标内容约定，当前受控环境导入不等于 Loader 已接受候选环境字段。运行变化保存在 Session 的 World 状态。可选一批场景设置天气，不引入世界→地区→场景天气继承；作用域为整个场景或明确区域。首次进入前对场景环境的受控修改必须保存，后续初始化只补未建立基础，不能被模板覆盖；重访也不重置。有效 Cell 环境按需组合，派生结果不写回 Cell 独立维护。共同缓存规则以 [MC §2.3](./MODULE_CONTRACTS.md#23-运行时数据复用派生-snapshot-与版本有效性-decided) 为准；以下细化 Grid 和 Environment 的依赖，不另立一份完整缓存协议。

挡雨、挡风、视觉遮挡和移动阻挡各自独立，不能相互推导。当前 main 的物体姿态可以参与显式降水／风防护与空间投影，覆盖范围见 [§1.1](#11-当前实现与目标的区别)。Effects 保存法术效果来源、范围和生命周期；Environment 只消费其有效环境贡献，不复制权威或期限。天气生成、气候继承、流体模拟不作为前置；角色暴露进度归属仍 [OPEN]，本轮不替它选择所有者。

**2026-11-23 探测阻隔候选。** WorldObject 提供可选的类型化 `detection_barrier` 实例事实，包含 `material` 和整数 `thickness_mils`（1,000 等于 1 英寸）。候选从路径经过的物体占格和封闭祖先容器读取相关实例。对于路径经过的已配对门槛，两侧均沿通路关联定位同一持久门实例，读取当前开闭状态，并仅在门封闭时采用其材质和厚度。阻隔事实独立于移动、视觉及自由文本材质，RE 负责解释材料和厚度。静态墙段及实心地形仍缺可读取的材质和厚度事实（`LF1123-D49-01`）。[侦测魔法候选](MODULE_CONTRACTS.md#2026-11-23-探索法术联调候选)

### 2.0b Grid 运行时输入复用 `[DECIDED]`

Grid 提供已解析、可共享的场景地图输入及基础空间计算结构。宽、高、格子大小、坐标规范化和距离读取复用解析值及基础拓扑；按场景与实际配置来源识别基础地图，动态占格、门状态和物体贡献另验依赖。基础地图复用和局部占用准入已接入；早期 Schema40 的验收保留在 MC §1.8。当前读取范围和共同约束见本节。

Environment、Light、OSS 等消费者复用这份共同输入，不各自维护独立更新的地图副本。一次一致查询内准备共同输入供多个目标使用；事务修改阶段、跨查询及 Store／Scene 生命周期遵循 MC §2.3。基础地图复用不混同探索移动策略、动态占格、视觉、Cover 和战斗空间语义；未支持的通道仍明确 unsupported，不把探索 blocked_cells 当成全部空间事实。

**场景视图与局部查询。** 已加载的有效地图与占格事实使用同一个 Session 读取范围，候选和旧 View 隔离。单格占用或局部准入先定位目标，沿 `object_spatial_cells`、Actor 索引和 `local_topology` 查询必要依赖。请求完整场景输出或确有整场景计算依赖时，`read_scene` 才组装场景级只读 GridView。Full Audit 仍用于初始化、恢复、迁移或诊断。共同规则见 [MC §2.3a](MODULE_CONTRACTS.md#23a-实例字段关联与局部准入-decided)，实现见 [GridService](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/src/trpg_state_machine/grid.py) 与 [公开路径回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_scoped_runtime_validation.py)。

**目标接口使用：** 局部查询由 Grid 按必要范围提供；明确消费者需要批量计算或完整输出时才构建所需 View／Snapshot。Snapshot 构建同样从已加载有效 RAM 读取，不因 Snapshot 名称另行查库。Cell 不维护可独立修改的占据者列表；索引依赖位置／占地事实。已有合法场景接口保留，具体区域接口和完整 RAM 接入仍须独立验证。

**行为示例（范围目标，不代表新增公共 API）：** 门口准入读取该门、阈值和真实冲突占格；局部互动读取必要接触／视线／访问闭包；寻路重复查询时复用必要范围空间输入。公开 Actor 视图继续过滤权限，执行仍重验版本／前提；不凭本次文档宣称 Navigation／Planner 已接入某种 Snapshot。

### 2.0c Environment 双版本与按需派生 `[DECIDED]`

场景逻辑上维护两个依赖版本，具体持久字段与接入状态参见 MC §1.4 的历史记录及 §1.5 的本次有限核对；不是按缓存重建次数计数，也不替代命令 OCC 的 world_version。快照、缓存与查询索引的区别及共同失效约束只在 [MC §2.3](./MODULE_CONTRACTS.md#23-运行时数据复用派生-snapshot-与版本有效性-decided) 维护。

| 依赖版本 | 必须覆盖的变化 |
|---|---|
| 环境来源版本 | 基础天气、局部环境来源、有效 Effects 环境来源及其值、适用范围／有效性等相关变化 |
| 防护版本 | 空间防护属性、几何、姿态、相关地图配置，以及影响防护计算的有效风向及适用范围变化 |

**本次确认：风向变化同时推进两个版本。** 不仅是场景基础风向，还包括适用局部来源和 Effects 对有效风向、适用范围、选择／冲突结果的改变；提供方须覆盖其相关 owner 输入及时间有效性变化。允许保守的场景级失效，无需首次就精确分析局部影响；当前实现对完整 Wind 子输入保守失效是此原则的受限实现，不据此证明所有生产来源已接通。

中间防护缓存记录防护版本，并区分风向等实际计算参数；单格最终环境缓存同时记录环境来源版本和防护版本，任一不匹配不得复用。查询参数不同的结果不能互用；共享防护覆盖不等于共享完整环境。只保存已算出的格子／结果，不预建整张地图或填满所有高度。

例如，环境来源版本 9、防护版本 4，A 格完整缓存记录 `(9,4)`，防护中间结果记录防护版 4：

| 变化 | 下一次查询 A 格 |
|---|---|
| 仅雨强改变，成为 `(10,4)` | 复用有效防护，仅重新合成 A 格完整环境 |
| 防护改变 | 更新本次所需防护投影，再合成被查询格子的完整环境 |
| 风向改变 | 两版本均推进，按新风向重建所需防护并合成 |

项目保持二维格子地图，保留必要墙高、角色身高等判断参数，不引入三维地图或预建逐高度分层 Snapshot。已有单高度／高度区间接口可兼容保留；缓存必须区分实际使用的高度、区间及其他查询参数，不能把它们解释为三维地图设计已获批准。

MC §1.5 核对版本已具事务双版本及正式 SQLite owner 提供方的版本命中路径；未版本化／未登记提供方绕过跨查询缓存，冷结果仍准备原始输入。防护投影与单格最终环境的分层复用有实际价值：同一来源状态下，多格可复用昂贵投影并分别合成，不必为每个查询先创建完整 GridView，也不为填满快照合成整个场景。环境冷路径可能需要场景级防护输入，这不构成所有局部占用查询都须全量读取的理由，也不能称其冷路径已局部化。旧批全量输入比较只是历史阶段；生产 Effects／WO 接线及局部查询优化不能因已有缓存而标完成。具体代码、服务文档和 progress 集中引用 MC §1.5。

**Session RAM 接入约束（2026-10-21 决定）。** Environment 的来源／防护依赖版本语义和已有分层缓存保留；环境、光照的必要地图、物体姿态／光源、效果／高度及时间输入改由统一 RAM 一致读取范围提供。命中直接复用有效结果，不为核实有效性重读同批 SQL。候选联动读候选来源／门／灯／防护，提交成功后维护相关依赖与缓存；旧读取结果不能覆盖当前版本。冷依赖按 MC §2.3 加载，当前已证明的 WorldObject 防护接线见 [§1.1](#11-当前实现与目标的区别)，生产 Effects 端口仍需按法术验证。

### 2.0d 门与通路的光照依赖

普通门状态变更按门的 `object_id` 查询 `PassageIndex.door_scenes`，得到它关联的所有实际通路端点场景，结果按场景去重。未关联通路时该桶为空。物体本身的局部几何影响仍按其空间关系维护。读取某个场景的光照几何时，按场景取得相关通路。完整场景输出与局部准入的选择见 [§2.0b](#20b-grid-运行时输入复用-decided)。[门到场景的反向查找](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/src/trpg_state_machine/session_memory.py#L720)、[关联索引](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/src/trpg_state_machine/runtime_instances.py#L141)、[同一扇门涉及三个场景的回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_runtime_passage_index.py#L194)

### 2.0e 探索角色视图与光照失效

**2026-11-23 探索视觉与震感 [DECIDED; PARTIALLY IMPLEMENTED]。** 探索视觉以 [MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界) 的一次观察为准。World 提供当前光照、遮蔽、观察者到目标的定向视线（Directed Line of Sight）、完全掩护（Total Cover）、目标位置与配置的物体基础隐形。Effects 提供有身份的观察者／目标效果及随目标移动的微光来源。RE 结算，SM 的公开入口按观察者授权披露。妖火的施法立方用于施法时选定目标。其后每个被选目标独立提供 10 尺微光，范围内其他目标仍按原隐形状态判定。目标移动、来源结束及光照／几何变化维护受影响的视野依赖。旧读取与候选隔离遵循 MC §2.3。

**震感所需表面事实（RUO-55）[DECIDED; PARTIALLY IMPLEMENTED]。** World 对可接触表面提供稳定 `surface_id`。多个地图格子或线段可引用同一表面，多个表面通过 World 管理的一份无向边连接。首批基于已配置的地面、墙面、初始接触、离地及可由实际物体位置启停的连接。角色落脚提供地面接触，显式墙面接触和离地按已加载实例提供。普通地面移动清除原先的墙面、离地姿态，物体离开连接的锚点可切断它。查询从附近的角色和相关表面的邻接关系取得当前事实。冷准备解析场景表面配置，正常读取只扩展相关连接，材质按能力过滤。可授权给出的 `tremor_cells` 是位置线索，视野和详情继续使用各自的公开入口。[MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界)

**2026-11-21 联调候选 [PARTIALLY IMPLEMENTED]。** 细网格探索场景的对象详情、场景对象列表、空间视图和环境区域查询共用逐观察者的可见性判断。先按受支持的几何遮挡筛选目标，再为剩余目标及所需视线路径查询光照。角色当前基础感官和生效中的 Effects 共同决定其有效感官范围。场景视图按观察者保留已过滤的披露结果，读取时仍检查当前授权。旧读取和回滚候选保持隔离。授权约束见 [MC §3.5](MODULE_CONTRACTS.md#35-授权视图反馈与叙事-decided)。

**本批保留场景级光照失效。** 场景远处的灯光变化可能让角色下次读取时重新计算该次查询需要的视野，后续依赖未变化的读取仍可复用结果。只失效实际受影响的视野属于后续性能优化。战斗动态光照和 NPC 缓存自动激活沿各自待办推进。[RUO-6 角色视野](https://linear.app/agentictrpg/issue/RUO-6) · [RUO-10 感官和照明效果](https://linear.app/agentictrpg/issue/RUO-10) · [RUO-29 战斗动态光照](https://linear.app/agentictrpg/issue/RUO-29) · [RUO-30 NPC 激活策略](https://linear.app/agentictrpg/issue/RUO-30)

**持续区域的首批公开消费 [DECIDED]。** 雾云术由真实公开施法建立有来源身份的区域效果；角色视野按观察者的实际位置、感官和相关区域读取有效来源，再决定可见目标及披露。区域到期仅结束该确切来源，不清除重叠的其他来源；回滚与旧读取仍遵守 MC §2.3 的候选隔离和版本边界。强风驱散、沉默术及尖刺丛生分别需要规则事实与公开路径验收，不能从雾云术的视野消费推定已支持。[RUO-43](https://linear.app/agentictrpg/issue/RUO-43)

**2026-11-22 联调候选 [PARTIALLY IMPLEMENTED]。** RE `e3718d368c00f62b1e4540ed952d56f079745fe2`、SM `35bf39f2a864ae43a3eddb268174060c9a753977` 的真实公开施法建立来源所属的重度视觉遮蔽区域；获准观察者的空间视图在施法后不再披露被遮目标，结束专注或到期后恢复，其他独立雾来源仍保留。重开与旧快照隔离已有聚焦测试，早期合流 SM 57 项通过。该阶段独立审阅发现同场景远处大量雾云会重复投影；后续修复见下段。强风事实和对应驱散路径未接入，本段不是已发布能力声明。

**2026-11-22 局部性修复候选 [PARTIALLY IMPLEMENTED]。** SM `4b90e297076d619de96177282a1d02d1d8802127` 合流于 `64f846a225566419f9ae85f05b883ebdf9a2d245`，三个区域查询索引统一登记在 Schema67。固定近处视线下，从 0 增至 25 个同场景远端雾源，以及单个远端高环大半径雾源，均只定位相交来源并作精确投影，不逐一投影远处来源；旧读取仍保留原版本。SQLite 查询计划命中对应索引，合流独立复验 SM 83 项通过。此修复关闭了上段的候选局部性缺陷，最终依赖锁定、全量回归和发布仍待核对；强风驱散仍属后续切片。

### 2.1 身份、位置关系与库存

沿用现有 `session_id`、`scene_id`、`actor_id`、`object_id`，便携 `instance_id` 与 `objects.object_id` 是同一实例身份；不按名字另建 WorldEntity / InventoryItem 目录。模板绑定沿用 Package / 数据修订，新增关系键须先核对已有字段，本文字段拼写仅作候选。

当前便携物品落地为 `scene_id + cell`，携带为 `carrier_id`；位置互斥且引用有效。main 已支持置于容器；附着于对象仍为目标。对这些位置关系，同一物品仍只有一个直接实际位置关系，容纳/附着链不得成环；沿父关系解析实际空间。装备是角色机械绑定，不能自动等同位置；被装备实例仍须属于合法持有关系，取放应维护或拒绝无法安全解除的绑定。

`WorldFacts.transfer_item → CharacterFacts.project_item_transfer` 在同事务更新 World 位置、机械 `InventoryState.entries` 和 carried-slug 投影，并以 `validate_portable_inventory` 校验完整便携子集，再按角色投影。**持久化的库存投影不是另一份可独立改写的物品归属权威**。当前 `item_json` 含 item_slug、quantity、charges_remaining_per_unit 等，转移不能重置数量/充能或丢失非便携条目；相关规则消耗须按受控机械结果共同更新。受支持的装备绑定使用具体实例，搬运同种备用品不会等同于搬运已装备实例。容器转移仍复核祖先访问和容量，绑定和效果会按具体操作重新检查。部分数量转移、通用装备／调谐和持续效果扩展仍需逐项验收。[装备实例回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_equipment_instance_bindings.py)、[转移边界回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_container_admission.py)

### 2.1a 完整实例能力与统一读取 `[DECIDED; PARTIALLY IMPLEMENTED]`

遵循 [MC §2.4](./MODULE_CONTRACTS.md#24-package-创建参照与完整实例化-decided-partially-implemented)，WorldObject／Item 已创建后，其有效能力配置与当前状态都属于 Session 内实例记录。通过统一实例读取入口按实例 ID 读取各所属能力／领域的完整数据，Service 在此基础上执行行为、协调共享提交；不各自回查 Package 填字段，不要求新增一个保存全部状态的大对象或把全部字段放进 objects 表。

| 已声明能力 | 实例记录必须能提供的有效数据示例 |
|---|---|
| Container | 容量、接受内容的条件、相关访问配置及当前容纳关联 |
| Openable | 开合／操作配置、当前开合、卡死、上闩状态及必要锁关联 |
| Spatial | 形状、各空间通道属性、实际位置／关系、朝向及有效姿态 |
| Mechanism | 机关配置、组件／行为绑定、当前运行状态、剩余次数等 |
| Light | 光照配置、有效模式配置、当前模式及开启状态 |
| Durability | 最大 HP、当前 HP、损毁处理配置及必要关联 |

示例约束逻辑完整性，不在此冻结字段拼写、SQL 或新读取 API。WorldObject／Item 实例可变属性必须保存于实例层；Item 与角色的当前机械属性仍由原负责领域持有，统一读取组合其数据，不复制库存／位置／HP 权威。必要配置、状态和关联须版本化并足以一致恢复；缺失不能靠模板默认值修补。创建、延迟初始化、运行时生成、恢复及显式迁移统一遵循 MC §2.4。

当前 WorldObjectService 和各能力经 WorldFacts.instances 组合持久有效配置及领域状态。已有实例缺必要配置会被拒绝，尚未实例化的目标首次创建可用固定 Package。Schema39 及其旧库升级是历史迁移记录。当前开发存档政策和 Schema53 的恢复边界见 [Session Management](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/docs/SESSION_MANAGEMENT.md) 和 [缺失实例配置的恢复回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_session_management.py)。动态生成、一般依赖创建及完整 Effects 生命周期仍按各能力验证。

### 2.1b 容器重量派生与跨操作复用

**架构已决定，当前实现覆盖已加载容器的跨操作重量复用。** 遵循 [MC §2.3](./MODULE_CONTRACTS.md#23-运行时数据复用派生-snapshot-与版本有效性-decided)，本节只补充 Container 的依赖和重量语义。物品自身重量、数量、容纳关系属于所属领域保存的基础事实；内容物总重量属于可重建派生结果。本次确定的方向是按需建立、跨操作复用的内存缓存，不要求新增持久化总重量字段，也不新增第二套独立可写事实。

- **重量口径：** “内容物重量”合计直接内容物按实际规则对父容器的重量贡献；普通容器中该贡献包含每个内容物自身重量 × 数量和其后代。“容器自身加内容物的总重量”还包括容器自身重量，两者不能混用。特殊容器／效果如改变外部重量贡献，必须有明确规则、项目改编及受支持实现依据，不能凭名称套用普通递归或假定已支持。
- **变化范围：** 移动物品或整个已装载容器时，以移动子树的实际重量贡献覆盖旧、新容器的必要祖先。同一祖先同时受移出和移入影响时合并为一次净变化；仅在贡献确实相等时才可抵消，不能遗漏或重复扣加。相关容量判断仍覆盖完整必要依赖。
- **更新或失效：** 数量、实例有效重量、容纳关系及实际摧毁后果均属于依赖；销毁空壳、保留内容、散落或内容物实际被毁应按真实已提交后果处理，不能一律扣掉整个子树。只有修改前缓存有效且变化完整时才按差量更新，否则失效并按需重算；允许正确且明确的较粗粒度失效。冷查询不为填缓存加载整个世界。
- **未知和检查：** 未知重量保留未知语义，不能当作零；需要重量才能作出的决定须明确拒绝／报告缺口。缓存命中不替代容量、循环、嵌套、适配、访问权限、并发版本和事务检查。候选关系的结果不提前公开，回滚／重试／旧读取不能污染当前缓存，按 MC §2.3 管理容量、淘汰和生命周期。

**当前实现。** [ContainerService](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/src/trpg_state_machine/world_containers.py) 按目标计算自身重量、子树总重量和内容物重量，容器成员及其祖先的变动沿运行关系维护或失效相关字段。已修改的候选祖先使用独立的 `ContainmentState` 结果。回滚保留原读者版本。触发／组件查找使用场景机关索引，门相关的光照维护见 [§2.0d](#20d-门与通路的光照依赖)。[跨命令重量与关系索引回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_session_memory_runtime.py)、[候选与回滚回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_runtime_field_maintenance.py)、[通路回归](https://github.com/agentic-trpg/trpg-state-machine/blob/4d62c6ec23e06f8d13056414aee12d57e917c435/tests/test_runtime_passage_index.py)

**2026-10-21 历史核对。** 当日 SM main `d6be5a99b12fefcf8cfc57fdebb81493c1ac4d34` 已纳入局部化重构，但当时 `weights` 只有操作内复用。见 [MC §1.8](MODULE_CONTRACTS.md#18-2026-10-21-session-内存运行层基线核对)。

以下较早日期化证据原文保留，只记录其当时分支状态：

> **2026-10-21 当前实现核对（静态）：** SM `refactor/scoped-runtime-validation@4341f69cbb560edd9c9c1b1bd907ed6c599c0ed0` **尚未合并**；其 main 基线为 `7927a38`。`ContainmentState.weights` 仅在单次操作的状态对象内复用；`total_weight` 包含自身 × quantity 与后代，容量检查合计各直接内容物的 total_weight，未知传播为 None；`relocate` 更新候选邻接并清空 memo，不执行跨操作增量维护。`validate` 覆盖移动子树、旧／新祖先及必要聚合闭包。源码、测试及原验收记录见 [MC §1.7](./MODULE_CONTRACTS.md#17-2026-10-21-运行时复用与资料核对)；跨操作内存缓存是本次设计目标，不能因已有临时 memo 或本次文档修改标为已实现。

**2026-10-21 容器与机关索引的原设计和当时缺口。** 容器父子／carrier 关系和数量／有效重量是基础事实，跨命令邻接索引、重量结果从同版本 RAM 维护；有可靠差量则更新必要祖先，否则局部失效重算，未知不能当零。现有 ContainmentState 的操作内 memo 不升级为完成声明。机关的触发／组件关联索引来自已持久化实例配置；候选配置、目标关系、损坏／销毁、加载／卸载／恢复维护索引依赖，不改变触发去重和有界联动。当前 `_build_index`／`_batch_index` 仍每次／批内构建，跨命令复用需独立实施。SceneLifecycle 只负责必要实例创建／加载协调，不能为填索引实例化整个世界或重放入场。四类数据及提交故障只引用 MC，不另立协议。

### 2.2 客观世界与认知

墙体遮挡、暗门的物理伪装、锁的客观机制和感官源存在性属于 World。谁发现暗门、听到了什么、知道密码或相信门后有宝物，属于 Perception / Observation / Knowledge / NPC Cognition；不能用 `discovered_by` 一类世界对象字段替代角色认知记录。World 可保存受控机制引用，但密码知识、秘密与发现结果只能通过授权视图/证据进入角色上下文。

光源/声音来源、通路、物理 Cover、视觉遮蔽、声音传播分别建模/查询，不能用一个 `hidden` 或 `blocks_passage` 同时解释所有规则。角色感官能力和机械 Conditions 来自角色/Effects；Perception 在非战斗按实际阶段证据判断，战斗按固定 Episode 过滤依据判断。World 提供来源和客观环境，不能直接写“所有同场景 NPC 已发现”。

## 3. 可选能力组合 `[DECIDED; PROPOSED]`

对象只装配需要的能力：**门 = 基础对象 + 位置 + 可选耐久 + 开合 + 可选锁具 + 通路关联**；**箱子 = 基础对象 + 位置 + 可选耐久 + 开合 + 可选锁具 + 容器**。箱子可没有锁，门可不可破坏，光源可附着于任意合适对象；能力缺失不伪造默认行为。木门、铁门以模板材质/规则参数区分，共用能力操作逻辑，不分别实现木门/铁门处理器。

以下按组件列候选字段及用途。**T = 创建时的模板配置参照**（固定定义／初始值，不是现有实例的运行时属性来源）；**S = 持久实例有效配置与当前状态**（只由所属接口写）；**R = 关联**（引用同 Session 已有身份／来源）；**D = 派生查询**（可缓存，不能独立修改）。S 列只列部分示例；声明能力所需的 T 配置也须在创建时落实为所属实例记录的有效配置，不能理解成“实例只保存变化、其余永远回查 Package”。通用规则／固定行为引用按 MC §2.4 保留，不能代替实例字段。

表中拼写与尚未实现的扩展字段 `[PROPOSED; OPEN]`；已有代码与待迁移路径以 MC §1.4 固定源码为准，此表不重新冻结；与现有字段同义时复用现有结构，新增拼写不意味着新增 SQL 列或冻结跨模块协议。R 可持久化，但须指定唯一关系负责人；D 如物化，须有失效／一致性规则。

| 组件 / 用途 | T：创建参照候选 | S：实例有效配置／状态示例 | R：关联候选 | D：派生查询候选 |
|---|---|---|---|---|
| 世界时间：推进共同时间 | 已有完整 TimeBinding 配置，版本 world-time/1；legacy 保留 game-clock/1，见 MC §1.3 | 复用 game_tick 与固定绑定，保存唯一时间 | 复用 session_id；活动／效果接线仍待完成 | 已有日期／昼夜／边界换算；有序到期消费者待实现，不另建探索／战斗时钟 |
| 场景：实例化与边界 | 复用 Scene 定义、初始 flags、空间配置，提供首次基线 | 复用 scene_instances 的 flags / visited_count，保留回访后果 | `scene_id`、Package 版本/定义引用 | 当前在场角色/对象与授权出口；不按静态 actor_ids 重生角色 |
| 空间 / 地形 / 障碍：导航和机械输入 | 复用 grid、blocked_cells、地形定义；候选 `terrain_ref` / `geometry_ref` 描述成本/形状 | 候选地形覆盖/障碍实例变化，保存实际改变 | scene_id、对象/区域与 passage 引用 | 可通行边、距离、占用、LoS / Cover 输入；规则成本由 RE 算 |
| 基础对象：身份与能力装配 | 复用对象定义；候选 `template_ref`、`capabilities`、`material_ref` 表达可支持能力/材质 | 复用 objects 实例身份/普通 state；候选启用/失效状态 | session_id / object_id、Package 定义 | 可用能力集合、授权描述；不按名称推断新能力 |
| 位置 / 携带 / 容纳 / 附着：实际位置 | 复用 initial_cell / initial_owner_id；候选允许关系类型 | 复用 scene_id / cell / carrier_id；候选容纳/附着的互斥关系状态 | `container_id`、`attached_to_id`、候选局部锚点；复用 actor/object 身份 | 解析后的实际场景/坐标、直接持有者/祖先链；不存独立库存 owner |
| 物体耐久：受损与破坏 | 候选 `max_hp`、`ac_ref`、可选 `damage_threshold`、`damage_profile_ref`，指向经核实规则/裁决 | 候选 `current_hp`、`damage_state`，保存实际损坏 | object_id、规则来源/已提交结算关联 | 是否仍能承重/阻挡/使用；破坏并不默认删除身份或抹掉历史 |
| 开合 / 通路：状态影响世界连接 | 复用 open/closed 初始 state、passages / endpoints；候选允许开合政策 | 复用 objects.state；候选卡住/破损状态，不把 unlocked 等同 open | 复用 `door_object_id`、`passage_id`、两侧 scene/standing_cell/threshold_cell | 当前通路可用性、双侧交互可达性；不为门两侧各保存一份门状态 |
| 锁具：控制合法开启条件 | 复用 `initial_locked`、`policy`、`credential_instance_ids`；候选检定/密码机制引用 | 复用 door_locks.locked；候选损坏/禁用状态 | object_id、door_credentials 与物品实例；未来秘密机制受控引用 | 当前是否有合法开锁路径；不从查询泄漏密码、钥匙秘密或未知目标 |
| 容器 / 物资资源：容纳与有限存量 | 候选 `capacity_ref`、`accepts_ref`、`resource_kind`、`initial_quantity`，约束内容/计量 | 候选容器自身状态、未实体化物资的 `remaining_quantity`；实体物品不再计一份可写数量 | 容纳关系反向查询；实物实例/补给来源引用 | 内容列表、剩余容量/可访问性/合计重量；角色资源池留在 Character 机械组件 |
| 光源：提供客观照明 | 候选 `light_profile_ref`、`fuel_policy_ref`，定义范围/消耗来源 | 候选 `enabled`、实际燃料存量；有物品充能时引用原实例余额 | 来源 object_id / actor_id / effect_id、空间锚点 | 当前受照区域与强度；燃料/充能不在两处独立扣减 |
| 遮蔽 / 遮挡：按渠道描述物理影响 | 候选 `occlusion_profile_ref`、`cover_geometry_ref`、`channel_mask`，分别表达视线/声音/机械遮掩 | 候选启用状态或几何变化，必要时直接派生自门/障碍状态 | 对象/地形/效果来源及空间 | 各渠道连通、视觉遮蔽与 Cover 候选；不直接得出角色已察觉 |
| 环境：持续客观条件 | 候选环境初值、整场景／明确区域与规则引用 | Session World 保存受控变化，首次进入前修改不被覆盖 | scene_id 或一批 scene_ids、区域、效果来源及世界时间；不建天气继承树 | 按位置／区域组合实际环境，消费空间防护与有效 Effects；无逐格最终态权威，机械结算归 RE |
| 陷阱 / 危险：受控触发与后果 | 候选 `trigger_ref`、`resolution_ref`、`reset_policy`，绑定已支持规则/包声明 | 候选 armed / disabled / spent、剩余使用次数与触发采用记录 | 对象/区域、触发 Event、后续稳定 command_id | 可触发候选/受影响对象；发现/识破知识不存入陷阱状态 |
| 隐藏与感官来源：提供察觉依据 | 候选 `concealment_ref`、`sensory_profile_ref`，描述物理伪装与光/声等源 | 候选源启停、伪装实际状态及变化时间 | source object/actor/effect、空间与已提交阶段 | 供 Signals / Scope Discovery 的客观来源和环境；发现结果由既有感知组件管理 |
| 通用交互：按能力复用操作 | 候选 `interaction_refs`、支持操作/前提政策、规则/裁决引用 | 通常不复制事实；确有需要仅存交互自身冷却/使用进度 | actor、目标能力、Activity / Command / Event 关联 | 当前授权可用性；query 不支付资源，执行时重验 |
| 持续魔法区域：空间与效果协作 | 候选形状/锚定/传播政策与具体法术规则引用 | World 仅保存必要空间锚定变化；持续效果状态/进度由 Effects 持有 | effect_id、source/target、scene/anchor、集中来源 | 当前覆盖与进入/离开候选；RE 计算触发/结算，不能另存一份效果时钟 |

**字段演进顺序：** 先为一个已选场景核对定义/实例/关联/查询消费者，再提出最小字段与操作；优先复用现有 objects、passages、door_locks、door_credentials、portable_items、机械组件与活动结构。WorldTime / Position 等是逻辑称呼，不要求建同名表。不得因 `location` / `position`、`item_id` / `instance_id` 命名差异重复建设；具体 SQL、约束、迁移、版本和跨模块协议必须在实现切片另行评审。

### 3.1 锁具公开路径

锁具展示了 [MC §0.6](MODULE_CONTRACTS.md#06-a2statemachine-模块化与职责边界-decided) 的实例配置和操作复用原则。创建两扇门时，Package 为各门提供能力配置和初始值。即使两扇门接受同一把钥匙，它们的锁定状态也分别归各自实例。现有单锁通路夹具让两个目标走同一个 `world.unlock_door`（Python 类型 `UnlockDoor`）。锁上第二扇门后，第一扇门仍保持打开、未锁。[两扇门的公开路径回归](https://github.com/agentic-trpg/trpg-state-machine/blob/9f1d89d07abeaef962462c1bb717860b95e9d210/tests/test_lockable_passages.py#L162-L208)

给当前支持的 `world_objects` 对象声明可单独操作的锁时，在对应 `object_id` 的 `capabilities` 中配置 `kind: locks`，在 `locks` 列表为每把锁声明 `lock_id`、初始锁定状态、凭据实例、可操作侧和策略。命令使用这里声明的 `lock_id`。单锁通路示例使用 `lockable_doors`，多锁夹具改用对象能力并移除同一对象原有的通路锁定义。所用 Package 版本与 Loader 的范围见 [Package Schema §4.4](ADVENTURE_PACKAGE_SCHEMA.md#44-目标内容格式与当前-sm-loader-的区别)。[单锁配置](https://github.com/agentic-trpg/trpg-state-machine/blob/9f1d89d07abeaef962462c1bb717860b95e9d210/tests/lock_support.py#L94-L102) · [多锁配置](https://github.com/agentic-trpg/trpg-state-machine/blob/9f1d89d07abeaef962462c1bb717860b95e9d210/tests/test_world_locks.py#L9-L28)

当前非战斗对象锁具也有 `world.unlock_object` / `world.lock_object`。命令以 `object_id` 和 `lock_id` 选中具体对象的某一把锁，并提供凭据的 `credential_instance_id`。`OpenableService` 验证对象可达、锁属于该对象、角色当前持有可用且被该锁接受的凭据，然后经 WorldFacts 更新选中锁的状态。对有多把锁的通路对象调用 `world.unlock_door` 会得到 `ambiguous_lock`，应通过 `world.unlock_object` 明确指定。成功解开一把锁后，另一把仍可能挡住开门。对象锁具操作已覆盖有通路关联和无通路关联的目标。[执行源码](https://github.com/agentic-trpg/trpg-state-machine/blob/9f1d89d07abeaef962462c1bb717860b95e9d210/src/trpg_state_machine/world_openable.py#L75-L159) · [多锁公开路径回归](https://github.com/agentic-trpg/trpg-state-machine/blob/9f1d89d07abeaef962462c1bb717860b95e9d210/tests/test_world_locks.py#L31-L87)

## 4. 探索、战斗与底层互动 `[DECIDED]`

**探索移动：** `StateMachine → Navigation / Activity → WorldHandler → CharacterFacts.move`，World 提供空间/通路/门/障碍事实，ActivityRecords 只保存目标与进度。当前每步重验，活跃战斗拒绝探索执行；世界时间是否随某活动推进由具体受支持政策决定。

**战斗移动目标：** `StateMachine → CombatHandler → RE → CharacterFacts + CombatRecords + 相关领域共同提交`。从实际世界位置组装战斗空间投影，RE 计算移动资格/成本、触发与反应，结果落回唯一实际角色位置及相关记录。当前 `_current_cells` 使用同场景网格坐标；未来子地图原点/尺度/zone、跨场景与动态障碍映射保持 OPEN。无法表达的范围/障碍显式不支持；战后冻结记录只供审计，不能反向覆盖角色位置。

World 为撤离提供实际网格、已提交位置、通路、门和落点事实。固定防守的显式撤离可以经合法通路到相邻 Scene。距离追击使用同 Scene 的实际位置核对距离。两种策略的准入和共同提交按 [SM Architecture §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) 处理。跨场景持续作战仍 [OPEN]。

**共享互动目标：** 开门、解锁、取放、破坏障碍按能力调用共同领域操作。探索入口执行适用授权、可达性、凭据/活动约束及需要的 RE 检定；战斗入口额外经 RE 协调行动资格、行动资源、时序、触发与反应。Handler 组织顺序、适用记录通道和共同提交（非战斗阶段取证，战斗审计／Episode 来源），不能自定规则公式。门/箱/容器共享开合和锁具能力，不复制对象事实或取放权威。

**当前限制是实施边界：** `_world_operation_capability` 拒绝活跃战斗的非战斗命令；`_spatial_combat_guard` 拒绝部分动态障碍/关闭通路门；物品/锁具还有公开性、凭据、装备、效果/活动等限制。复用须先设计受控战斗执行上下文及 Delta 适配，并逐项证明原有限制仍正确或已有明确替代；不得删除 guard 或直接调用内部 `_operate*` 作为“支持战斗互动”。main 已支持非战斗撬锁、显式方法强行开启／解除卡住和容器取放；仍须遵守公开对象、角色状态、工具、祖先访问与空间保护。战斗费用、魔法生命周期和真实物体攻击继续是缺口，不能通过直接内部调用绕过。

## 5. 事务、尝试结果与阶段证据 `[DECIDED]`

各 Facts / Records 从统一 RAM／隔离候选读取并使用调用方共享 SQLite 事务增量持久化；COMMIT 后受控发布 RAM，再提供该版本投影（MC §6）；Handler / 提交设施组织边界，组件不自行 COMMIT。一次不可分割的互动应共同提交对象/角色/活动/战斗/效果变化、资源结算、RNG、触发采用记录、事件及实际阶段证据、Receipt / 可靠工作。求值、LLM、外部 I/O 与等待选择在写锁外，提交前重验权限、版本与前提。失败回滚还须防止缓存/已有引用泄漏候选状态。

| 情况 | 权威处理 | 反馈/重试 |
|---|---|---|
| 非法 / 越权 / 不支持的命令 | 不发生未获准行动、不消耗未获准资源、不发布动作事实；按已有协议保存允许的拒绝回执 | 授权范围内 rejected / unsupported 原因；不得编造骰点失败 |
| 版本 / 原值冲突 | 未提交变化和 RNG 不生效 | 原命令查询回执；刷新并改变内容/版本需新 command_id |
| 合法尝试成功或结果失败 | RE 或受控非机械政策确定实际后果；合法失败**可能仍消耗**行动、时间、工具/资源并产生可观察动作，必要变化原子提交 | 用已提交结果叙述；accepted 不保证任务目标成功，不能把结果失败统一回滚为未尝试 |
| 存储/提交故障或响应未知 | 明确未提交则回滚候选；未知查原回执；已提交发布异常暂停并重建 | 防止重复扣费/重掷，不把传输失败当角色尝试失败 |

非战斗实际阶段捕获 Evidence：例如取物前的地面源位置、放下后的实际源位置，或破坏前后的可观察分支，不能在操作全部结束后用当前坐标补造先前视听。可信阶段可先缓冲，最终与对应 Event / Signals / 可靠工作共同提交；缺失阶段明确记录缺口，不能让 JEV 猜历史。

沿用 MC §7 的 **Event / Episode / Observation** 职责、事件时证据、Outbox、游标与既有 NPC EVA/Knowledge 管线，不新增世界专属感知队列/记忆体系。战斗本场参战 NPC 接收 Turn 来源，外部接收 Round 来源；按范围／接收能力过滤，同 NPC／Episode 合批，不逐机械 Event 发信号或另建逐动作感知证据链。提交后需独立机械命令的后果按现有稳定 command_id 可靠交接，不宣称两个已提交操作可一起回滚；异步感知/认知处理仍在各自可靠事务完成。

### 5.1 空间、容量、时间与效果协作

未知重量／容量只阻止依赖该信息的操作；main 对相关容器容量 unknown 仍拒绝移出，但不检查无关容器局部容量。检查移动子树、原／目标祖先及受影响关系闭包。当前 main 的 ObjectSpatial 分别输出移动阻挡、困难地形、视觉遮挡和 Cover 的对象侧贡献；Light 独立输出受限光照，综合 Terrain／Perception／Light／RE 接入仍未完成。目标查询保留版本、单位与未知部分，不相互推导，不禁止 RE 已支持的合法特殊移动。

main 已有 WorldTimeService：显式 world-time/1 固定 1 tick = 1 游戏秒；legacy game-clock/1 仍为抽象 tick。Package 提供完整绑定，创建 Session 可强类型整体覆盖并持久固定；已有时间换算、昼夜及有界边界查询、获准 world.advance_time 推进委托。唯一 tick 仍由 WorldFacts 写入，旧存档不转秒。

秒制 Session 创建拒绝带配置型 NPC State 的 Package；未配置 Runtime 的物理 Actor 可存在，但 NPC observation access／宿主聚合感知投影受 unsupported_time_consumer 限制。旧日程／OB TTL／Gate 周期不能按秒解释；完整限制见 MC §1.3。

当前 `[PARTIALLY IMPLEMENTED]`：SessionTime／TimeDriver 已提供显式倍率、暂停／恢复、有界 Pending Time Work 和真实 RE Round 单轮 6 tick；Turn 不重复增加整轮。生产期限提供方是机关，完整 Activity／Effects、NPC Schedule／OB／Gate／燃料天气和生产等待回复仍待接入；默认倍率和宿主等待政策 OPEN。秒制 NPC 保护保留，legacy 不转秒；详见 MC §1.6／§6.6 C13。

开战后，非参战角色也按相同 Round 进行探索的调度目标，以及全员恢复实时探索的时点，统一由 [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) 定义。

Effects 管完整身份（现有 RE 为 target_id／id／origin）、Condition 多来源、专注及期限；World 管空间锚点，Character 读有效投影。取消单一来源不清其他来源，结束战斗／切场景不默认删除效果。Activity 每步重验事实，领域变化与游标共同提交，取消不撤销已发生步骤。完整接口仍待实现，未支持生命周期保持 unsupported，见 MC §6.6。

## 6. 后续落实与修订关系

以下带日期的段落保留当时所用分支、实现判断和验收记录。查当前行为请回到 [§1.1](#11-当前实现与目标的区别)。

### 2026-10-27 当前源码与说明维护入口

本批基线为文档 `88bb8dd`、SM `b9ae704`、RE `7bb02b9`（均已 fetch 核对）。
SM 当前 main 已包含 Session RAM、持久提交后发布、运行实例字段及通路反向索引的
受限实现；容器重量／机关索引跨命令复用已有生产接线。当前依据是源码和既有
[实例归属证据](reviews/RUNTIME_INSTANCE_OWNERSHIP.md)，不再把下方 10 月 21 日的
NOT IMPLEMENTED 或“仅配套分支”当作当前 main 的状态。完整恢复／未来多人等原有
限制不因本批说明补充关闭；本批没有重新运行历史游戏验收。

新增强制开发规范见 [源码说明维护](CODE_DOCUMENTATION.md)，覆盖持续维护、仓库级
Skills 和固定检索实验／未来索引输入；本批证据见
[核对报告](reviews/CODE_DOCUMENTATION_AND_SKILLS.md)。历史段落保留日期和原语境。


### 2026-10-22 World 通路关联与光照维护

MC §2.3a 已规定跨场景通路由 World 持有并按实例关联访问。配对 SM 本次让统一
InstanceData.passages 与光照几何版本维护共用 WorldRuntime.passages 的只读索引，
包含门→通路、场景／通路 ID 桶及门→去重端点场景；普通箱子直接得到空关系，多通路
共用门更新全部实际相关场景。地面阻挡维护仍独立，OLD/NEW 同对象关联只查一次。
相关配置修改维护单字段版本，热读不查库、不解析或遍历通路；冷准备从持久实例共享，
不以 Package 补字段。索引与事实沿同一候选／回滚／发布／恢复边界，保留预算／淘汰
与旧输入。冷布局准备、配置替换及实际完整输出仍有范围成本。实现状态 **[IMPLEMENTED，
限配对分支]**；计数、回归与限制见
[后续验收](reviews/RUNTIME_INSTANCE_OWNERSHIP.md#2026-10-22-shared-passage-reverse-association)。

### 2026-10-22 光照、固定视图及空间准备补齐

本批工程决定遵循 MC §2.3a。配对 SM 从 `a2a2fe0` 修复五组实际消费者：
Light.sources／current_cell 不再于有效读取时展开光源叶子，修改端分别维护源贡献和
遮挡几何版本，上层依赖组合字段版；PlaceObject 按目标格查现有占用索引；GridView
在自己的固定范围准备 Cell／实体索引、移动覆盖及各来源最高掩体结果；OSS 候选复用
地图版本的墙段支持资格与墙候选索引，再调用原 RE 精确算法；防护批准备共享尺寸，
不逐对象编码整图。规则、授权、未知／不支持拒绝、共享门双侧及旧输入隔离保留。

成员变化、位置／容器遮光、灯开关／模式、实际地面阻挡和地图分别维护，不因无关
空袋或非阻挡对象修改重建全部照明。必要移动子树和祖先沿现有关系取得；同一候选
事实与失效状态一起发布。防护提供方的登记／时间／版本政策不变；明确空贡献可以
提前排除，未登记 reader 不能擅自跨查询复用。首次准备、真实失效、方向复用、热读
和完整列表／Scene 输出的真实成本分别登记；不是全系统无扫描／无序列化声明。
实现状态、计数和边界见[本批报告](reviews/RUNTIME_INSTANCE_OWNERSHIP.md#2026-10-22-local-query-reuse)。

**2026-10-22 四项后续修复 [IMPLEMENTED，限配套 SM 分支]：** 库存失效区分角色位置／
HP／行动与实际库存依赖；归属、数量、充能、可访问性、容器祖先开合／锁闭／损毁及配置
继续维护实际拥有者，严格类型结果由组件投影和库存模型复用。NPC 局部目标检查只取两端
身份，保留前后确认。SQL 语句失败后当前候选范围不可读写或提交，回滚到有效保存点后可
继续；无保存点则整体回滚。版本根在事务／保存点／发布时共享不可变结构，局部推进复制
对数路径，明确预算整理间隔，不把全量准备移到修改路径。统一决定在
[MC §2.3a](MODULE_CONTRACTS.md#23a-实例字段关联与局部准入-decided)，真实调用链、计数、
恢复验证及冷聚合／完整输出限制见
[四项验收](reviews/RUNTIME_INSTANCE_OWNERSHIP.md#2026-10-22-four-fixes-transaction-and-local-costs)。
下述旧未修复状态保留其原时间，由本批具体证据取代对应部分。

**2026-10-22 地图／光照／库存缓存接入：** 共同规范与归属表见
[MC §2.3a](MODULE_CONTRACTS.md#23a-实例字段关联与局部准入-decided)。SM 本次让局部移动
共享 Scene.spatial 基础拓扑，以只读局部阻挡覆盖结合动态索引；普通角色／物体移动不重建
基础地图。公开单格 Light 使用同范围已准备拓扑，完整投影与单格成本分开。库存模型由
实际角色字段持有，容器／归属变化及受控库存补丁维护受影响拥有者；完整输出仍按条目处理。
EventCapture 共享 Scene.spatial 地图，但另做完整 MechanicalGrid 类型验证，保留旧阶段
固定证据及持久化编码。候选、保存点、卸载和跨连接恢复沿原协议，不用仅 scene_id 或
Python id() 替代版本。已实现入口、实测、保留编码与限制见
[后续审查](reviews/RUNTIME_INSTANCE_OWNERSHIP.md#2026-10-22-follow-up-managed-versioned-inputs)；
下文的历史目标／未实施状态保留原日期，具体字段名不成为跨仓库冻结 API。

**2026-10-22 运行实例归属 [DECIDED]：** 统一规则只维护于
[MC §2.3a](MODULE_CONTRACTS.md#23a-实例字段关联与局部准入-decided)，下述历史实现状态保留原日期。
本次实现核对另见 [分支证据](reviews/RUNTIME_INSTANCE_OWNERSHIP.md)。

**2026-10-22 性能后续 [IMPLEMENTED，限配套 SM 分支]：** 容器三个重量标量使用修改时
维护的对象版本，变化沿旧／新祖先失效；有效读取不比较各内容物版本。场景机关只读索引
按条目查询。能力成员进入／离开场景时沿实际移动子树或携带关系补丁更新；灯的同场景
遮光、开关和模式仍使所选贡献失效，无能力空袋子不使整个场景重新发现。地面遮挡几何
单独维护字段版本，避免照明命中传播无关物体负向配置依赖。事实、关系和失效状态按
MC §2.3a／§6 共同候选与发布；None、真实销毁后果、访问／容量／RNG 等语义不变。
新计数和限制见 [后续核对](reviews/RUNTIME_INSTANCE_OWNERSHIP.md#2026-10-22-follow-up-field-validity-and-local-associations)；
下文带日期的旧 NOT IMPLEMENTED 与测试记录保留其当时含义。

Scene 的 spatial 字段持有解析地图／基础拓扑及由实际位置维护的占用、阻挡索引；
environment 持有自身环境／来源、防护和有界位置／高度结果；lighting 持有光源贡献及
光照结果；mechanisms 持有事件／目标索引；objects 只列直接落地对象。
容器内部和携带物通过父子／carrier 关联解析有效场景，不能直接加入落地目录。
光源开关、数量、位置等仍归所属 Object，效果期限仍归实际效果持有者；共享门和跨场景
联动按真实作用范围持有。场景卸载不销毁角色或携带物，不新增 Cell 实例体系。

Object.container 的直接内容物关联来自唯一 parent 事实。重量区分自身重量 × quantity、
直接内容物的递归贡献，以及自身加后代总重量；None 仍表示未知。移动、数量／配置变化
维护两端必要祖先，摧毁按已有 shell／内容物后果处理；候选容量检查使用隔离候选。
不得排序或序列化整个候选状态来查重量缓存。机关触发关联在实例配置／有效场景改变后
维护或失效，零机关也可复用；无关事件先过滤，运行状态／频率／资格检查仍执行。

Environment area 校验直接用目标 Scene 的存在性与地图边界，不计算完整环境；单格照明
只合成请求格子。合法全图 View／机械闭包仍按明确范围计算。冷加载所需关系发现成本、
尚未接通的生产提供方及其他限制须与热字段复用分别报告。

**2026-10-21 运行读取目标 [DECIDED]：** 所属领域保存唯一事实，Session RAM 提供已加载有效事实的一致读取；每次修改通过 SQLite 增量提交后发布。统一规则引用 [MC §2.3／§6](./MODULE_CONTRACTS.md#23-运行时数据复用派生-snapshot-与版本有效性-decided)，完整 RAM 层 [NOT IMPLEMENTED]，本次无运行验收。历史日期／SHA 原样保留；当前 Schema40 及静态差距见 MC §1.8。

> **版本**：v0.4 / Draft；**日期**：2026-10-20
>
> **规范关系**：[Module Contracts](./MODULE_CONTRACTS.md) v0.18 §0.3 / §0.5–§0.6 为最高职责规范；本文细化 World 候选能力。配套 [State Machine Architecture](./STATE_MACHINE_ARCHITECTURE.md) v0.20、[Game Core Evolution Plan](./GAME_CORE_EVOLUTION_PLAN.md) v0.7、[Adventure Package Schema](./ADVENTURE_PACKAGE_SCHEMA.md) v0.14。
>
> **状态**：职责和 Scene 目标结构 `[DECIDED]`；新增字段／ABI `[PROPOSED; OPEN]`；受限实现按 MC §1 的日期化证据区分，Grid／Environment 本次核对见 §1.5，完整目标仍待落实。本文不冻结 SQL Schema、跨模块消息或公共操作集合；仅修改总控文档。

**2026-10-20 文档补充：** 快照与查询通用原则集中在 [MC §2.3](./MODULE_CONTRACTS.md#23-运行时数据复用派生-snapshot-与版本有效性-decided)，本次有限实现核对见 [MC §1.5](./MODULE_CONTRACTS.md#15-2026-10-20-快照与查询专项核对静态证据)。§2.0b–§2.0c 区分场景视图、局部查询与环境派生复用；本次仅完成文档约束，空间索引、局部校验及后续性能验收不标完成。下述 10 月 19 日及更早摘要保留为历史。

**2026-10-19 运行时复用同步：** Package 完整实例化以 MC §2.4 为准；共同复用约定以 [MC §2.3](./MODULE_CONTRACTS.md#23-运行时数据复用派生-snapshot-与版本有效性-decided) 为准；Grid／Environment 细化见 World §2.0b–§2.0c，RE 加载身份见 MC §4.3。当前实现专项核对见 [MC §1.4](./MODULE_CONTRACTS.md#14-2026-10-19-运行时复用专项核对当前分支静态证据)，下述较早日期摘要及待办保留原时点，不作为最新完成状态。本轮仅文档，未新增待办或运行验收。

**2026-10-17 v0.4 评审同步：** [Module Contracts](./MODULE_CONTRACTS.md) 继续是跨模块最终权威；[v0.4](./reviews/agentic-trpg-architecture-contracts-2026-10-17-v0.4.md) 仅保留审查记录。旧修订摘要中的整场 CombatEpisode／旧 OB 术语仅记录历史，现行目标为 Turn／Round Episode、单一有界 Recent OB List 和 `pending`／`processed`。每条新 OB 必经 Gate 决策（模型可选）；EVA 冻结完整授权近期窗口，processed 可影响 Meta，提交只完成固定 pending 覆盖。代码证据保持原日期／SHA，本次不刷新实现状态或冻结新增 ABI。

**2026-10-18 定向同步：** 上段为 10 月 17 日历史记录。本轮当前代码依据更新至 [MC §1.3](./MODULE_CONTRACTS.md#13-2026-10-18-远端实现核对定向静态调查)，区分 main 当前实现、ObjectSpatial 分支沿革与未实现目标；Scene 结构与环境边界遵循 MC §0.3a。保留 Turn／Round Episode、Recent OB／Gate／EVA、CombatPolicy 及版本／幂等／RNG／事务契约，不扩大 MVP，不冻结新 ABI。


**2026-10-20 三仓库对齐基线：** 当前实现和接口以 [MC §1.6](./MODULE_CONTRACTS.md#16-2026-10-20-三仓库-main-对齐) 的固定 main、源码／测试及 Progress 为准；§1.1–§1.5 与带日期 Review 保留历史适用范围。Schema39 实例配置、冻结规则复用、TimeDriver／Round 及受限 Availability 已有实现，完整动态实例／时间消费者／通用 API 仍有缺口。Full Audit、局部准入、查询及共享 Finalize 的共同规范只维护于 MC §2.3、§6.5–§6.6；本批只改 Markdown，不运行或宣称通过业务／性能测试。


**2026-10-20 文档进度：** 已补充通用查询／快照使用原则、领域引用及现状差异；未修改 SM／RE、数据库、依赖或接口。空间索引／定向占用查询、局部候选校验及真实调用链性能验收仍待后续实现或验证。本次不关闭既有待办，不建立平行 Backlog；较早“Grid 原始结构复用未实现”的记录按 MC §1.5 更新理解。

**v0.4（2026-10-19）：** 新增 §2.0b／§2.0c 的 Grid 复用与环境双版本要求，及 §2.1a 的完整实例能力／统一读取约定，遵循 MC §2.3／§4.3；当前已有实现按 MC §1.4 区分。本轮保留下述 10 月 18 日待落实记录而不改写清单，其中 Scene／环境缺口不作为最新完成状态；不新增性能待办。

唯一架构待办登记沿用 [MC §13](./MODULE_CONTRACTS.md#13-尚需显式批准或验证的开放问题) 的 **A1 / A2、C-18 / C-19、C-25–C-27**，实现验收复用演进计划 §8.1 的 DS-01–DS-07。本文不建平行 Backlog，不把完整组件目录变成强制 MVP 工程批次。

仍待确认／实现：最小场景所需能力与规则来源、坐标／战斗投影映射、实例装备与生命周期、物体攻击／破坏及内容物后果、隐秘锁发现／密码授权、尚未接通的时间消费者与宿主政策、Scene 四组件完整协作、环境／陷阱／区域逐规则 Delta、支持组件依赖与故障验证。已有非战斗锁具检定、两层容器访问与固定时间单位不再列为全部缺失。角色暴露进度归属继续 [OPEN]。新增字段/规则不能由本草案直接视作运行能力。

本草案细化 MC v0.14 的领域所有权决定，不撤销其单一事实权威、共享提交或 Host / RE 边界；与旧“Character / World Object 合并责任”表述冲突时，采用 MC v0.18 §0.3／§0.3a。历史 ADR / 决策登记及历史实现快照保留，不另建 ADR 体系；本次没有运行实现、Schema 迁移、规则依赖升级或全规则书覆盖验收。


### World 局部验证适用方式（2026-10-20）

共同定义、合法例外和性能验收只引用 MC §2.3、§6.5–§6.6。World 的移动候选覆盖完整 footprint／旋转、相关墙线、保留格和冲突实体；开合覆盖共享门双侧关系；取放覆盖移动子树与两端祖先、访问／容量／重量；机关或 Check 后果覆盖全部有序中间状态。2026-10-20 的旧路径仍有 Session 扫描，当前局部准入与 Full Audit 的边界见 [§1.1](#11-当前实现与目标的区别) 及 [MC §2.3a](MODULE_CONTRACTS.md#23a-实例字段关联与局部准入-decided)。读某 Cell／Object 的链路还须检查 Grid／Light／Environment 的整场投影和缓存未命中成本。生产 WO 防护与 Effects 提供方未全部接通；不因已有缓存宣称整体局部化。
