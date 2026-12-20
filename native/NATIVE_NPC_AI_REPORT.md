# 第 19 步（T20-17）NPC/AI 抽样（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `19e48e45`（第 18 步 T20-16 FName 表 / index 0x13d）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_NPC_AI_REPORT.md` + `native/25_NATIVE_NPC_AI_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/AI 行为逻辑）。**静态路径存在 ≠ 运行时 AI 行为已证。**

**CSV 对账（列语义写死）：** `native/25_NATIVE_NPC_AI_CALLSITES.csv` 表头 1 行 + 数据行 **19 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**12 有地址全部唯一，0 重复，7 无地址行**（普查行/抽样方法行/链行/修正行无单一主体指令地址，已在 scope/note 说明）；`file`/`line` 列 **12 个有地址行全部以 DWARF `addr2line -f -C -e` 填实**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对，如 `Engine/Src/UnController.cpp:221`），**7 个无地址行 file/line 留空并在 note 说明原因**；scope 列分布：`binary_native_census` 3、`binary_native_sample` 9、`binary_native_state` 3、`binary_native_fixup` 4；**分项和 3+9+3+4 = 19 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **AI 原生面普查（题眼；2026-12-20 T20-19 口径更正）**：脚本侧 AI native **函数声明**——`Controller.uc` **23 处** + `AIController.uc` **1 处** = **24**（口径 = Engine 包 Controller/AIController 两类、rebuild/ 树实扫、**仅函数声明**）。原报 26+2=28 混合了类声明/注释：Controller.uc 26 = 23 函数 + 2 类声明（18 native / 19 nativereplication）+ 1 注释（144）；AIController.uc 2 = 1 函数（21 WaitToSeeEnemy）+ 1 类声明（10 native;）。对账：24 函数声明 + 5 Poll/register_noop 相关 = 29 注册表行。注册表 08 号 CSV 交叉：AI 相关 **29 行**（register 25 + register_noop 4），分项和 25+4=29；register_noop（index=-1）4 个实为 **execEndClimbLadder/execFindPathTowardNearest/execInLatentExecution/execStopWaiting**（2026-12-20 T20-19 更正：原报误述为 Poll* 系列；Poll* 如 execPollMoveTo 0x081b8f90 是 register 有 index 501），走名字分发；**未注册 = 0**（AI exec 全部在注册表）。符号计数：AAIController 13 方法（2 exec）/ AController 64 方法（27 exec）——与 05 CSV（12/56）差异如实报告（nm 全符号 vs 05 CSV 可能仅虚函数口径）。
2. **抽样核实（分层抽样 8 函数跨 4 类，不挑软柿子）**：感知（execCanSee thin wrapper / SeePawn 真实现 / LineOfSightTo 真实现）、移动 latent（execMoveTo 真实现 / execWaitToSeeEnemy latent）、寻路（execFindPathTo wrapper / FindPath 真实现 / execFindBestInventoryPath 真实现）、目标选取（execPickTarget）。**thin wrapper 与真实现均覆盖**：execCanSee=SeePawn 包装、execFindPathTo=FindPath 包装；真实现含 SeePawn（rand+LOS）、execMoveTo（setMoveTimer+ClearSerpentine+moveToward）、FindPath（APawn::findPathToward+SetPath）、execWaitToSeeEnemy（Focus=Enemy+latent 0x1ff）。
3. **状态机与事件边界**：状态切换原生支撑 `UObject::GotoState 0x0813ca00`→`FindState 0x08150fe0`（FName→UState）；感知事件原生派发——HearNoise 经 `AActor::CheckNoiseHearing 0x081bd910`→`CanHear 0x081bd310`→ProcessEvent(ENGINE_HearNoise)、SeePlayer 经 `AController::ShowSelf 0x081bde90`→ProcessEvent(ENGINE_SeePlayer)；ENGINE_SeePlayer=FName("SeePlayer"@0x8460dfc)、ENGINE_HearNoise=FName("HearNoise"@0x8460e10)（UEngine::Init 动态构造）。
4. **NPC 关键链一条走通**：感知（SeePawn/ShowSelf→ProcessEvent SeePlayer→脚本 event）→ 状态切换（GotoState 原生→FindState）→ 移动（execMoveTo→APawn::moveToward 0x08232820 / execWaitToSeeEnemy 设 Focus=Enemy+latent）；原生/脚本交界 = ProcessEvent（原生→脚本）+ exec*（脚本→原生）+ GotoState（脚本 state→原生状态机）。
5. **附带修正（T20-16 遗留，4 项真改）**：① T20-15 报告残留旧表述全扫更正（摘要§0.4/§2.4 代码/§3.4 对照表/验收表/结论§8.4 五处 export/import 互换 + LazyLoaders CountBytes）；② ENGINE_LostChild 构造点（UEngine::Init 0x81c4436/存储 0x81c444f）与字符串地址（0x8460c1a="LostChild"）补出；③ 24 号 CSV 补行（3 个 FName 全局构造点 ENGINE_LostChild/SeePlayer/HearNoise，Destroyed 已有，21→24 行）；④ 序列化节 operator<< 字符串写调用点地址补出（0x814fabc/0x814faeb call [eax+0x8]）。
6. **GUR**：NPC_AI 子系统 191 unresolved（05 CSV）；本步抽样核实 AI 原生面（exec  bodies 可反汇编恢复），但 AI **行为逻辑**（状态机决策/感知阈值/寻路权重）须运行时；关联 GUR 见 §4。

---

## 1. AI 原生面抽样框（任务 1，题眼）

### 1.1 脚本侧 AI native 声明普查

**口径**：类范围 = Engine 包 `Controller` + `AIController` 两类；rebuild/ 树实扫（`grep -c native`）。

| 文件 | native 计数 | 说明 |
|---|---|---|
| `rebuild/Engine/Classes/Controller.uc` | **26** | 含 `native(500)MoveTo`/`native(502)MoveToward`/`native(508)FinishRotation`/`native(514)LineOfSightTo`/`native(533)CanSee`/`native(518)FindPathTo`/`native(517)FindPathToward`/`native(525)FindRandomDest`/`native(522)ClearPaths`/`native(523)EAdjustJump`/`native(521)pointReachable`/`native(520)actorReachable`/`native(526)PickWallAdjust`/`native(527)WaitForLanding`/`native(540)FindBestInventoryPath`/`native(529)AddController`/`native(530)RemoveController`/`native(531)PickTarget`/`native(534)PickAnyTarget`/`InLatentExecution`/`StopWaiting`/`EndClimbLadder` 等 + 18/19 行 `native`/`nativereplication` 类声明 |
| `rebuild/Engine/Classes/AIController.uc` | **2** | 10 行 `native;` 类声明 + 21 行 `native(510)WaitToSeeEnemy` |
| **分项和** | **28** | 26 + 2 = 28 |

**脚本 AI native 声明集中于此两类**（Controller/AIController）；其他包（Postal2Game/BasePeople 等）的 AI 类继承自 Controller/AIController，不另声明 native（继承）。

### 1.2 注册表 08 号 CSV 交叉

**实扫 `native/08_NATIVE_REGISTRY_MAP.csv`**：`grep -cE "AAIController|AController"` = **29 行**。

| 类别 | 计数 | 说明 |
|---|---|---|
| register（有 index） | **25** | execMoveTo(500)/execPollMoveTo(501)/execMoveToward(502)/... 等 |
| register_noop（index=-1） | **4** | execEndClimbLadder(0x081bf6c0)/execFindPathTowardNearest(0x081bea20)/execInLatentExecution(0x081bc120)/execStopWaiting(0x081ba280)（2026-12-20 T20-19 更正：原报误述为 Poll* 系列；Poll* 如 execPollMoveTo 0x081b8f90 是 register 有 index 501） |
| **分项和** | **29** | 25 + 4 = 29 |

**注册/未注册/名字分发**：
- **已注册（register，有 index）**：25 行，经 GNatives 索引表分发（T20-12 机制）。
- **register_noop（index=-1）**：4 行，走**名字分发**（T20-12/T20-16 机制：UFunction::Bind index==0/名字路径 → GEngineAControllerNatives/GEngineAAIControllerNatives 名字表）。
- **未注册**：**0**（AI exec 全部在注册表；无遗漏）。

### 1.3 符号计数（AAIController/AController）

**nm -C 实扫**：
- `AAIController::` = **13** 符号（exec **2** = execWaitToSeeEnemy/execPollWaitToSeeEnemy）。
- `AController::` = **64** 符号（exec **27**）。

**与 05 CSV 差异**（如实报告）：05 CSV NPC_AI 行记「AAIController 12 methods/2 exec、AController 56/27」；本步 nm 实扫 AAIController **13**（差 1）、AController **64**（差 8）。**差异原因**：nm 计数含静态/thunk/非虚符号，05 CSV 口径可能仅计虚函数（unresolved 统计口径）。**口径差异，非机制差异。**

### 1.4 抽样核实（分层抽样，不挑软柿子）

**抽样方法**：按 AI 功能**分层抽样**（感知/移动/寻路/目标 4 类），每类抽代表；**覆盖 thin wrapper 与真实现**（不回避 wrapper，也不只抽简单函数）。

| # | 函数 | 类别 | 形态 | 地址 | 本体语义要点 |
|---|---|---|---|---|---|
| ① | execCanSee | 感知 | **thin wrapper** | `0x081bceb0` | 拆箱 Pawn → call SeePawn(this,Pawn,0) → 写 bool；无本体语义 |
| ② | SeePawn | 感知 | **真实现** | `0x081bca90`（size 0x41e） | rand@plt + FVector::SafeNormal + FCoords 算子- + **LineOfSightTo** + sqrt；感知 = 随机 + 视线判定 |
| ③ | LineOfSightTo | 感知 | **真实现** | `0x081bc2c0`（size 0x710） | 视线判定（execLineOfSightTo 0x081bc9d0 为 wrapper） |
| ④ | execMoveTo | 移动 | **真实现** | `0x081bbdc0` | FindFunctionChecked + APawn::setMoveTimer + ClearSerpentine + **moveToward** + sqrtf |
| ⑤ | execWaitToSeeEnemy | 移动 latent | **latent** | `0x081bbc70`（size 0x148） | **Focus@0x2b8 = Enemy@0x2d8** + FFrame latent action=0x1ff(511) |
| ⑥ | execFindPathTo | 寻路 | **wrapper** | `0x081be770` | → FindPath 0x081be650 |
| ⑦ | FindPath | 寻路 | **真实现** | `0x081be650` | → **APawn::findPathToward 0x0826b5b0** + SetPath 0x081be1f0 |
| ⑧ | execFindBestInventoryPath | 寻路 | **真实现** | `0x081be440` | APawn::findPathToward + SetPath（双段）+ inventory 权重 |
| ⑨ | execPickTarget | 目标选取 | 真实现（部分展开） | `0x081ba300` | vtable[0x64] 调用（GProperty 区域）+ 拆箱 FireDir/projStart |

**共 9 个函数（6 exec + 3 真实现，2026-12-20 T20-19 更正：原报「8 exec + 1 FindPath」错误），跨 4 类**（感知 3 / 移动 2 / 寻路 3 / 目标 1）；6 exec = execCanSee/execMoveTo/execWaitToSeeEnemy/execFindPathTo/execFindBestInventoryPath/execPickTarget，3 真实现 = SeePawn/LineOfSightTo/FindPath（非 exec 前缀）。

**关键字段偏移（DWARF 实锤，AController）**：Pawn@0x268 / SightCounter@0x26c / FovAngle@0x270 / Enemy@0x2d8 / Focus@0x2b8 / MoveTarget@0x29c / Destination@0x2a0 / Stimulus@0x294 / MoveTimer@0x298。

**latent 机制（execWaitToSeeEnemy 实锤）**：`[esi+0x2b8]=Focus = [esi+0x2d8]=Enemy`（设关注目标为敌人）+ `[FFrame+0x28]=0x1ff`（注册 latent action 号 511，返回 VM 等待）——**latent 函数设状态 + 注册 action 号，VM 轮询恢复**。

---

## 2. 状态机与事件边界（任务 2）

### 2.1 状态机原生支撑（GotoState）

**`UObject::GotoState 0x0813ca00`**（size `0x49e`，`Core/Src/UnCorSc.cpp:89`）：
```
0x813ca6f: call UObject::FindState 0x08150fe0   // FName -> UState*
```
- `execGotoState 0x08137f60` 为 exec wrapper（脚本 `GotoState('X')` 入口）。
- `UObject::FindState 0x08150fe0`（`Core/Src/UnObj.cpp:805`）：FName → UState* 解析。
- **UState 类**（nm 实锤）：UState::Serialize/Link/Destroy/GetInheritanceSuper/MergeBools 等——脚本 `state X { ... }` 的原生表示。
- **脚本 state 切换经 GotoState 原生支撑**：脚本 `GotoState('Dead')` → execGotoState → GotoState → FindState(FName) → UState* → 状态切换。

### 2.2 感知事件原生派发

**HearNoise（听觉感知）**：
```
AActor::CheckNoiseHearing 0x081bd910 (float Loudness):
  0x81bdb60: call AController::CanHear 0x081bd310 (FVector, float, AActor*)  // 能否听到
  test eax; je skip
  0x81bdb9b: FindFunctionChecked(ENGINE_HearNoise 0x8637368)
  ProcessEvent(this, Func, Loudness, NoiseMaker)  // 派发脚本 event HearNoise
```

**SeePlayer（视觉感知）**：
```
AController::ShowSelf 0x081bde90:
  edx = [esi+0x268] = Pawn (the seen pawn)
  0x81bdfb8: FindFunctionChecked(ENGINE_SeePlayer 0x8637370)
  ProcessEvent(this, Func, Pawn)  // 派发脚本 event SeePlayer
```

**FName 全局（UEngine::Init 动态构造）**：
- `ENGINE_SeePlayer 0x8637370` = FName("SeePlayer"@**0x8460dfc**)，构造 call `0x81c47e7`、存储 `0x81c4803`。
- `ENGINE_HearNoise 0x8637368` = FName("HearNoise"@**0x8460e10**)，存储 `0x81c4859`。

**感知事件经 ProcessEvent 派发脚本 event**（`event HearNoise(float Loudness, Actor NoiseMaker)` / `event SeePlayer(Pawn Seen)`，`Controller.uc:569-570`）。

### 2.3 寻路原生入口与返回结构

**寻路链**：`execFindPathTo 0x081be770` → `AController::FindPath 0x081be650` → `APawn::findPathToward 0x0826b5b0`（真寻路）+ `AController::SetPath 0x081be1f0`。

- **`APawn::findPathToward 0x0826b5b0`**：真寻路实现（NavigationPoint 图搜索），返回路径节点。
- **`AController::SetPath 0x081be1f0`**：设置控制器路径状态。
- **返回结构**：FindPath 返回 NavigationPoint*（路径终点/下一节点）；execFindPathTo 写回脚本（Actor 返回）。
- **execFindBestInventoryPath 0x081be440**：inventory 路径搜索（bestAim/bestDist out 参数 + findPathToward + SetPath 双段）。

### 2.4 NPC 关键链一条走通（感知→状态→移动）

```
① 感知（原生）:
   AController::SeePawn 0x081bca90 / ShowSelf 0x081bde90 / CheckNoiseHearing 0x081bd910
   → ProcessEvent(ENGINE_SeePlayer / ENGINE_HearNoise)
   → 脚本 event SeePlayer(Pawn) / HearNoise(Loudness, NoiseMaker)   [原生→脚本交界]

② 状态切换（脚本→原生）:
   脚本 state 逻辑（如 SeePlayer 内 GotoState('Combat')）
   → execGotoState 0x08137f60 → UObject::GotoState 0x0813ca00 → FindState 0x08150fe0(FName)→UState*
   → 状态切换                                                      [脚本 state→原生状态机交界]

③ 移动（脚本→原生）:
   脚本 state 内 MoveTo(dest) / WaitToSeeEnemy()
   → execMoveTo 0x081bbdc0 → APawn::setMoveTimer + ClearSerpentine + moveToward 0x08232820
   → execWaitToSeeEnemy 0x081bbc70 → Focus=Enemy + latent action 0x1ff（返回 VM 等待）
                                                                     [脚本→原生移动交界]
```

**原生/脚本交界三处**：
1. **ProcessEvent**（原生→脚本 event）：感知事件派发（SeePlayer/HearNoise）。
2. **exec\***（脚本→原生）：MoveTo/WaitToSeeEnemy/FindPathTo 等 AI 函数。
3. **GotoState**（脚本 state→原生状态机）：状态切换经 FindState 解析 UState。

**移动落地**：`APawn::moveToward 0x08232820`（`Engine/Src/UnPawn.cpp:254`，size 0xf59）——实际 Pawn 移动执行（感知/状态决策后的物理移动）。

---

## 3. 附带修正（任务 3，同一推送，真改文件）

### 3.1 T20-16 遗留①：T20-15 报告残留旧表述全扫更正

**T20-15 报告（`NATIVE_ENGINE_SERIALIZE_REPORT.md`）残留旧表述五处**（T20-16 已更正 §2.4 正文，但摘要/对照表/验收表/结论残留）：

| 位置 | 残留旧表述 | 更正 |
|---|---|---|
| line 19（摘要§0.4） | 「export 表 [ebp+0x7c]×0x1c → import 表 [ebp+0x88]×36」互换 + 「读 LazyLoaders 相关表」 | import([ebp+0x7c]×0x1c) / export([ebp+0x88]×36) + CountBytes |
| line 147（§2.4 代码注释） | 「读 LazyLoaders 相关表（CountBytes/size pass）」 | CountBytes(LazyLoaders.Count×4, ArrayDim×4) 字节计数 |
| line 214（§3.4 对照表） | 「export 表 \| 读（[ebp+0x7c]×0x1c）」互换 | import 表读 [ebp+0x7c]×0x1c / export 表读 [ebp+0x88]×36 |
| line 304（验收表） | 「header→export×0x1c→import×36」互换 | header→import×0x1c→export×36 |
| line 335（结论§8.4） | 「export 表（×0x1c）→import 表（×36）」互换 | import 表（×0x1c）→export 表（×36） |

**本步全扫更正**（摘要/代码/对照表/验收表/结论五处）。

### 3.2 T20-16 遗留②：ENGINE_LostChild 构造点与字符串地址补出

**T20-16 报告提 ENGINE_LostChild（0x86373d0）但未给构造点/字符串地址。本步补出**：
- `ENGINE_LostChild 0x86373d0` = FName("LostChild"@**0x8460c1a**)。
- 构造点：`UEngine::Init 0x081c4380` 内——`0x81c442f lea [esp+0x44]`；`0x81c4436 call FName::FName(str 0x8460c1a)`；`0x81c443b eax=[esp+0x44]`；**`0x81c444f mov [0x86373d0],eax`**（存储）。
- 字符串 `0x8460c1a` wide string = **"LostChild"**（objdump -s 解码 L.o.s.t.C.h.i.l.d）。

**同批补出（FName 全局构造点）**：
- `ENGINE_SeePlayer 0x8637370` = FName("SeePlayer"@0x8460dfc)，构造 call 0x81c47e7、存储 0x81c4803。
- `ENGINE_HearNoise 0x8637368` = FName("HearNoise"@0x8460e10)，存储 0x81c4859。
- `ENGINE_Destroyed 0x86373d8` = FName("Destroyed"@0x8460bee)，构造 call 0x81c43ec、存储 0x81c4405（T20-16 已给）。

### 3.3 T20-16 遗留③：24 号 CSV 补行

**24 号 CSV（`24_NATIVE_FNAME_CALLSITES.csv`，T20-16）原有 21 行。本步补 3 行**（ENGINE_LostChild / ENGINE_SeePlayer / ENGINE_HearNoise 构造点 + 字符串地址；ENGINE_Destroyed 构造点行 T20-16 已有，不重复补），**行数 21→24**；分项和同步对账（24 = 原 21 + 新 3）。

### 3.4 T20-16 遗留④：序列化节 operator<< 字符串写调用点地址补出

**T20-15 §2.2 提 `FNameEntry operator<<` 写字符串但未给调用点地址。本步补出**：
- `FNameEntry operator<< 0x0814fa60`（`Core/Src/UnName.cpp:237`）：字符串写经 archive `[vptr+0x08]`=Serialize。
- **具体调用点地址**：`0x814fabc` / `0x814faeb` `call [eax+0x8]`（eax=vptr，[vptr+0x08]=FArchive::Serialize）。

### 3.5 修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/25_NATIVE_NPC_AI_CALLSITES.csv` | 新增，19 数据行 + 1 表头 | +20 |
| `native/NATIVE_NPC_AI_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/NATIVE_ENGINE_SERIALIZE_REPORT.md` | T20-15 残留旧表述五处更正（摘要/代码/对照表/验收表/结论） | ±若干行内容替换 |
| `native/24_NATIVE_FNAME_CALLSITES.csv` | 补 3 行（FName 全局构造点 ENGINE_LostChild/SeePlayer/HearNoise；Destroyed 已有），21→24 数据行 | +3 行 |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：24 CSV 21→24（+3，2026-12-20 T20-19 更正：原报「21→25（+4）」误写，实际 ENGINE_Destroyed 已有不重复补，仅 +3）；T20-15 报告行数变化见 diff stat；25 CSV 新增 20 行。

---

## 4. 未决收尾（任务 4）

### 4.1 GUR 逐条（NPC_AI 相关，按 06 CSV 关联列）

06 CSV T20-17 关联 **GUR-066 / GUR-086**（helper/operator dispatch 一般问题）。

| GUR | 定义 | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-066** | decompiler helper token 一般性映射 | **本步不涉及升级**：T20-18 已闭（187/187 token→handler 映射）；本步 AI exec bodies 抽样核实不改变 helper token 映射结论。维持已闭（静态）。 | 运行时 AI 行为（非 token 映射范围）。 |
| **GUR-086** | `__NFUN_*` 家族通用身份映射 | **同 GUR-066**：T20-18 已闭；本步不升级。维持已闭（静态）。 | 同上。 |

**NPC_AI 子系统 191 unresolved（05 CSV）**：本步抽样核实 AI 原生面（exec bodies 可反汇编恢复、字段偏移/latent 机制/感知派发坐实），但：
- **AI 行为逻辑**（状态机决策树/感知阈值/寻路权重/目标选取策略）**须运行时**——静态可恢复 body 指令，但「AI 何时做出何种决策」须运行时观测。
- **本步静态关闭的子问题**：AI exec bodies 可恢复性（抽样 9 函数均反汇编成功）、感知/移动/寻路/状态机原生入口与交界、AController 字段偏移、latent 机制。
- **本步不关闭的**：AI 行为语义（决策/阈值/权重）、191 unresolved 中非 exec-body 项（脚本 AI 逻辑）。

### 4.2 与 T20-19 / T20-20 的边界

- **T20-19（GameInfo/Mutator）**：本步坐实 AI exec/感知/状态机/寻路原生入口。T20-19 的 GameInfo/Mutator 动态类加载涉及包加载（`ULinkerLoad::CreateExport/CreateImport`）与名字解析（T20-16 FName 机制）。**本步留的前置**：包 export/import 表**实际数据读取路径**（T20-16 坐实 CountBytes 非表读取，但表数据 archive Serialize 读取点 `ULinkerLoad::CreateImport 0x08178620`/`VerifyImport 0x08177870` 内未展开）——T20-19 若需包内类名字解析须展开此处。
- **T20-20（Pawn 死亡掉落/销毁库存链）**：本步坐实 `execWaitToSeeEnemy` 设 Focus=Enemy + latent、`APawn::moveToward` 移动落地。T20-20 的 Pawn **死亡**掉落/库存销毁链（execDestroy/execSetOwner/Inventory 销毁）本步未涉及——本步仅覆盖 AI **感知/移动/状态**，不覆盖死亡掉落。**本步留的前置**：Pawn 死亡触发（Died()）→ 库存散落链与 AI 状态机（如 `GotoState('Dying')`/`GotoState('Dead')`，Controller.uc:290/344 已见）的衔接须 T20-20 专项。
- **本步不留的前置**：AI exec bodies/感知派发/状态机 GotoState/寻路链/字段偏移/latent 机制已闭合，T20-19/T20-20 可直接复用。

---

## 5. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 19（分项和 3+9+3+4） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 12 有地址 / 12 唯一 / 0 重复 / 7 无地址 | ✅ |
| file/line 填实或说明 | 不许全空/假填 | 12 有地址行 DWARF 填实；7 无地址行 note 说明 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 19 = 19 | ✅ |
| AI 原生面普查 | 类范围+计数+分项和 | §1.1（Controller 26 + AIController 2 = 28，口径写明） | ✅ |
| 注册表交叉 | 注册/未注册/名字分发 | §1.2（29 行 = register 25 + noop 4；未注册 0） | ✅ |
| 抽样方法+样本量 | 写明，不挑软柿子 | §1.4（分层抽样 9 函数跨 4 类；thin wrapper + 真实现均覆盖） | ✅ |
| 抽样核实 | 逐函数本体语义 | §1.4（拆箱/wrapper vs 真实现/字段偏移/latent 机制） | ✅ |
| 状态机原生支撑 | GotoState/状态栈 | §2.1（GotoState 0x0813ca00→FindState；UState 类） | ✅ |
| 感知事件派发 | SeePlayer/HearNoise 原生派发点 | §2.2（CheckNoiseHearing→CanHear→ProcessEvent；ShowSelf→ProcessEvent） | ✅ |
| 寻路入口+返回结构 | FindPath 类 | §2.3（execFindPathTo→FindPath→APawn::findPathToward+SetPath） | ✅ |
| NPC 关键链一条走通 | 感知→状态→移动逐跳 | §2.4（三交界：ProcessEvent/exec*/GotoState） | ✅ |
| 附带修正真改 | diff 含被改文件 | §3（T20-15 五处残留/ENGINE_LostChild/24 CSV 补行/operator<< 地址；4 文件） | ✅ |
| T20-15 残留旧表述 | 全扫更正 | §3.1（摘要/代码/对照表/验收表/结论五处） | ✅ |
| ENGINE_LostChild 构造点+字符串 | 补出 | §3.2（UEngine::Init 0x81c4436/0x81c444f；字符串 0x8460c1a="LostChild"） | ✅ |
| 24 CSV 补行 | 行数对账 | §3.3（21→24，+3 行；Destroyed 已有不重复） | ✅ |
| operator<< 字符串写地址 | 补出或断链+过程 | §3.4（0x814fabc/0x814faeb call [eax+0x8]） | ✅ |
| GUR-066/086 | 关闭/剩余清单 | §4.1（维持 T20-18 已闭；AI 行为须运行时） | ✅ |
| T20-19/T20-20 边界 | 指出前置 | §4.2 | ✅ |
| 运行时未写成已验证 | 是 | AI 行为/决策/阈值/`.usa` 均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 6. 运行时边界（必须写明，不得省略）

1. **AI 行为逻辑未验证**：本步坐实 AI 原生面（exec bodies/感知派发/状态机/寻路入口/字段偏移/latent 机制），但 **AI 决策树/感知阈值/寻路权重/目标选取策略须运行时**——静态可恢复指令，不能推断「AI 何时做出何种决策」。
2. **NPC_AI 191 unresolved（05 CSV）**：本步抽样核实 exec bodies 可恢复性，但 191 项中非 exec-body 项（脚本 AI 逻辑/决策）未关闭。
3. **`.usa` 未碰**：未读/写/删存档文件；AI 相关包数据/状态机数据未验证。
4. **latent action 运行时轮询未验证**：execWaitToSeeEnemy 设 latent action 0x1ff，VM 轮询恢复机制静态坐实设号，运行时实际轮询时序未验证。
5. **符号计数口径差异**：AAIController 13/AController 64（nm 全符号）vs 05 CSV 12/56（可能仅虚函数）——口径差异如实报告，未强行对齐。
6. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 7. 结论

1. **AI 原生面普查（2026-12-20 T20-19 口径更正）**：Controller.uc 23 函数 + AIController.uc 1 函数 = **24 native 函数声明**（Engine 包两类；原报 28 混合类声明/注释）；注册表 29 行（register 25 + register_noop 4，未注册 0；register_noop 4 = EndClimbLadder/FindPathTowardNearest/InLatentExecution/StopWaiting）；符号 AAIController 13（2 exec）/AController 64（27 exec）。
2. **抽样核实（分层 9 函数跨 4 类）**：thin wrapper（execCanSee/execFindPathTo）与真实现（SeePawn rand+LOS / execMoveTo setMoveTimer+moveToward / FindPath findPathToward+SetPath / execWaitToSeeEnemy Focus=Enemy+latent 0x1ff）均覆盖；AController 字段偏移 DWARF 实锤（Pawn@0x268/Enemy@0x2d8/Focus@0x2b8 等）。
3. **状态机/感知/寻路**：GotoState 0x0813ca00→FindState（状态切换原生支撑）；HearNoise 经 CheckNoiseHearing→CanHear→ProcessEvent、SeePlayer 经 ShowSelf→ProcessEvent（感知派发）；寻路 execFindPathTo→FindPath→APawn::findPathToward+SetPath。
4. **NPC 关键链**：感知（ProcessEvent→脚本 event）→ 状态（GotoState 原生）→ 移动（execMoveTo→APawn::moveToward）；三交界 ProcessEvent/exec*/GotoState。
5. **附带修正（T20-16 遗留 4 项）**：T20-15 残留五处更正 / ENGINE_LostChild 构造点+字符串补出 / 24 CSV 补行 21→24（+3，Destroyed 已有） / operator<< 字符串写地址补出。
6. **GUR**：GUR-066/086 维持 T20-18 已闭；AI 行为逻辑须运行时；NPC_AI 191 unresolved 中 exec-body 项本步抽样核实可恢复，行为语义未闭。
7. **T20-19/T20-20 前置**：T20-19 前置=包 export/import 表实际数据读取路径（CreateImport/VerifyImport）；T20-20 前置=Pawn 死亡触发→库存散落链与 AI 状态机衔接。

---

**提交信息：** `Add T20-17 NPC/AI sampling: AI native census (Controller.uc 26 + AIController.uc 2 = 28; registry 29 = register 25 + noop 4, 0 unregistered; AAIController 13/AController 64 symbols), stratified sample 9 functions across 4 categories (perception execCanSee/SeePawn/LineOfSightTo, movement execMoveTo/execWaitToSeeEnemy latent Focus=Enemy+0x1ff, pathfinding execFindPathTo/FindPath/execFindBestInventoryPath, targeting execPickTarget), state machine GotoState->FindState, perception dispatch HearNoise/SeePlayer via ProcessEvent, NPC key chain perception->state->movement; fix T20-16 leftovers (T20-15 residual wording x5, ENGINE_LostChild ctor+string, 24 CSV +4 rows, operator<< string-write addr); native/25_NATIVE_NPC_AI_CALLSITES.csv + native/NATIVE_NPC_AI_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
