# 项目术语表

DOC 使用中文标准名，首次定义时可带英文标准名或代码标识。源码 docstring 使用英文标准名，按函数的实际行为选用相关术语。检索使用同一张表，将口语别名映射到检索目标的语言，保留用户给出的精确代码标识。

标准名用于对齐已经定义的概念。行为、职责和边界由「权威定义」列所指的文档规定。

<!-- retrieval-terms:start -->
| 中文标准名 | English standard | 代码标识 | 搜索别名 | 权威定义 |
| --- | --- | --- | --- | --- |
| 命令回执 | Command Receipt | `CommandReceipt` | 原回执；已保存的回执；saved receipt；stored receipt | [MC §6.2](MODULE_CONTRACTS.md#62-commandreceipt-decided-proposed-partially-implemented) |
| 命令编号 | Command ID | `command_id` | 同一个请求编号；同一请求编号；命令 ID；same request ID；game command identifier | [MC §2.2](MODULE_CONTRACTS.md#22-幂等语义-decided--proposed) |
| 命令指纹 | Command Fingerprint | `command_fingerprint` | 请求指纹；content fingerprint；request fingerprint | [MC §2.2](MODULE_CONTRACTS.md#22-幂等语义-decided--proposed) |
| 命令重放 | Command Replay | — | 原回执重放；幂等重放；idempotent replay | [MC §2.2](MODULE_CONTRACTS.md#22-幂等语义-decided--proposed) |
| 命令续办 | Command Continuation | — | 原键续跑；同键续办；原键续办；persisted continuation | [MC §6.4](MODULE_CONTRACTS.md#64-原子性与故障-decided) |
| 战斗遭遇 | Combat Encounter | `combat_id` | 战斗实例；active encounter | [SM §7.1](STATE_MACHINE_ARCHITECTURE.md#71-启动-encounter) |
| 参战关系 | Encounter Membership | `participant_ids` | 参战名单；在场名单；combat roster；confirmed participants | [SM §7.1](STATE_MACHINE_ARCHITECTURE.md#71-启动-encounter) |
| 先攻 | Initiative | — | 出手顺序；先攻顺序；combat initiative；initiative order；opening order | [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) |
| 先攻平手 | Initiative Tie | — | 先攻同分；initiative tie-break；initiative tie breaking | [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) |
| 个人回合 | Turn | — | 当前角色回合；actual Turn | [SM §7.2](STATE_MACHINE_ARCHITECTURE.md#72-战斗期间) |
| 回合开始 | Turn Start | `TurnStart` | 回合开场；开场阶段；start of turn；turn opening | [SM §7.2](STATE_MACHINE_ARCHITECTURE.md#72-战斗期间) |
| 回合结束 | Turn End | `TurnEnd` | 回合末；回合收尾；end of turn；turn ending | [SM §7.2](STATE_MACHINE_ARCHITECTURE.md#72-战斗期间) |
| 战斗轮 | Combat Round | — | 战斗整轮；整轮；combat round | [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) |
| 关闭战斗轮 | Combat Round Closure | — | 关轮；结算整轮；close the round；closing the round | [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) |
| 世界时钟 | World Clock | — | 游戏时钟；世界计时；world time；game clock | [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) |
| 行动窗口 | Action Window | — | 等待主动命令；主动行动窗口；active action window | [SM §7.2](STATE_MACHINE_ARCHITECTURE.md#72-战斗期间) |
| 遭遇胜负 | Combat Outcome | — | 战斗胜负；战斗终局；combat result；encounter outcome | [SM §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) |
| 战斗撤离 | Combat Withdrawal | — | 退出战斗；离场撤离；leave combat；withdraw from combat | [SM §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) |
| 固定防守 | Fixed Defense | — | 固定战区模式；固定区域模式；fixed defense mode | [SM §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) |
| 遭遇区域 | Encounter Region | `EncounterRegion` | 遭遇战区；fixed encounter region | [SM §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) |
| 距离追击 | Distance Pursuit | — | 距离追击模式；distance pursuit mode | [SM §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) |
| 距离撤离门槛 | Distance Withdrawal Threshold | `DistanceWithdrawal` | 撤离距离门槛；withdrawal distance threshold | [SM §7.3](STATE_MACHINE_ARCHITECTURE.md#73-战斗结束) |
| 效果实例 ID | Effect Instance ID | `effect_instance_id` | 效果实例编号；persisted effect instance identity | [MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界) |
| 骰据 | Roll Evidence | `roll_detail` | 掷骰记录；骰子证据；dice evidence；roll detail | [MC §4.2a](MODULE_CONTRACTS.md#42a-按规则声明补齐求值事实) |
| 重复豁免 | Repeated Saving Throw | — | ongoing save；repeated save | [MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界) |
| 死亡豁免 | Death Saving Throw | — | 死亡检定；death save | [MC C13](MODULE_CONTRACTS.md#c13-世界时间与调度) |
| 视线 | Line of Sight | — | 视线遮挡；line-of-sight | [MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界) |
| 定向视线 | Directed Line of Sight | — | 观察者到目标的视线；observer-to-target line of sight | [MC §4.2a](MODULE_CONTRACTS.md#42a-按规则声明补齐求值事实) |
| 完全掩护 | Total Cover | — | 全掩护；full cover | [World §2.0e](WORLD_SUBSYSTEM_DESIGN.md#20e-探索角色视图与光照失效) |
| 专注 | Concentration | — | 维持法术；maintaining a spell | [MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界) |
| 受伤专注豁免 | Concentration Saving Throw | — | 专注打断检定；concentration damage check；maintaining concentration after damage | [MC C12](MODULE_CONTRACTS.md#c12-effects-与规则角色世界) |
| 护盾术反应 | Shield Reaction | — | 护盾反应；答复护盾术；Shield response；Shield choice | [MC §8.1](MODULE_CONTRACTS.md#护盾术反应的同进程响应) |
| 偷袭 | Sneak Attack | — | 偷袭骰；sneak attack dice | [引用入口](REFERENCES.md) |
| 借机攻击 | Opportunity Attack | `combat.opportunity` | 机会攻击；attack of opportunity | [SM §7.2](STATE_MACHINE_ARCHITECTURE.md#72-战斗期间) |
| 可靠发件箱 | Outbox | — | 可靠通知；待投递事件；reliable outbox | [MC §6](MODULE_CONTRACTS.md#6-共享-atomic-commit-与-commandreceiptp0) |
| 认知评估回执 | Evaluation Receipt | `EvaluationReceipt` | NPC 认知回执；NPC evaluation receipt | [SM §3.9](STATE_MACHINE_ARCHITECTURE.md#39-npcevaluationtask-与-observationprocessingstatus) |
| 代理宿主 | Agent Host | — | 模型执行宿主；agent runtime | [Agent §2.1](AGENT_ARCHITECTURE.md#21-agent-host) |
<!-- retrieval-terms:end -->

## 容易混淆的概念

- **命令重放**返回已完成命令的原命令回执。**命令续办**在同一个命令编号下从持久进度继续尚未完成的工作。认知评估回执属于认知流程。
- **命令编号**识别游戏命令，**命令指纹**用于核对同一编号是否仍关联原请求。普通游戏命令结合会话 ID 确定命令键。各外部接口自己的 `request_id` 保留其协议含义。
- **个人回合**属于一位参战者。**战斗轮**包含一次先攻轮转，关闭战斗轮才推进适用的世界时钟。
- **效果实例 ID**识别具体的已应用效果。效果定义、来源和目标提供引用信息，多个同名效果可以有不同实例 ID。
- **定向视线**关联观察者与目标，**完全掩护**是独立的机械空间事实；环境可见性还涉及照明、遮蔽、感官和披露许可。
- **固定防守**采用遭遇区域。**距离追击**采用距离门槛。从遭遇离场的行为统一称为战斗撤离。
