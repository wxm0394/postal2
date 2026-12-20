# 第 21 步（T20-20）Pawn 死亡掉落（Top20 最后一项，自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `7a32ff0a`（第 20 步 T20-19 GameInfo/Mutator）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_PAWN_DEATH_DROP_REPORT.md` + `native/27_NATIVE_PAWN_DEATH_DROP_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/脚本运行时行为）。**静态路径存在 ≠ 运行时实际行为已证。**

**CSV 对账（列语义写死）：** `native/27_NATIVE_PAWN_DEATH_DROP_CALLSITES.csv` 表头 1 行 + 数据行 **15 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**3 有地址全部唯一，0 重复，12 无地址行**（脚本本体行/链行/修正行无单一原生主体指令地址，已在 scope/note 说明）；`file`/`line` 列 **3 个有地址行全部以 DWARF `addr2line -f -C -e` 填实**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对），**12 个无地址行 file/line 留空并在 note 说明原因**；`evidence_level` **全表三档**（符号表实锤/反汇编推断/未验证；本表 反汇编推断 5 + 未验证 10）；scope 列分布：`binary_native_death_chain` 5、`binary_native_drop` 6、`binary_native_fixup` 4；**分项和 5+6+4 = 15 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符 / evidence_level 全三档。**同一计数全文统一。**

---

## 0. 执行摘要

1. **死亡触发链（题眼）**：TakeDamage **原生派发**经 `execHurtRadius 0x0827dff0`/`execHurtRadiusEX 0x08282410`/`execFireHurtRadius 0x0834b400` 内 `ProcessEvent(ENGINE_TakeDamage 0x8637304)`（`0x827e375` FindFunctionChecked + ProcessEvent）；**TakeDamage 本体是脚本**（`Pawn.uc:1288`：`Health -= actualDamage`；`if Health<=0 → Died()`）；**Health 字段 DWARF @0x2f4**；**Died 纯脚本**（`Pawn.uc:1359` base + `P2Pawn.uc:2576` override，无原生 Died 符号）；Controller 脱离 = `Controller.PawnDied`（脚本）：**玩家 GotoState('Dead') 重生 / NPC Destroy()**。
2. **玩家 vs NPC 死亡路径差异**：玩家（P2Player/PlayerController）→ Died→ForceDeathUpdate→PawnDied→GotoState('Dead') 重生 + PlayerDied 事件；NPC（PersonController/P2Pawn）→ Died→PawnDied→**Destroy()**（Controller 销毁）。
3. **掉落散落**：库存散落 = `Inventory.DropFrom`（脚本，`Inventory.uc:217`：DetachFromPawn+DeleteInventory（Owner 清理接 T20-09）+ **spawn(PickupClass)** + InitDroppedPickupFor）；Pickup 生成链 → `Actor.PreBeginPlay`（`Actor.uc:1233`）→ **Mutator CheckRelevance→CheckReplacement 介入**（可移除/替换 Pickup）；**P2Pawn 死亡库存 = DestroyAllInventory（Destroy 非 Drop）**（`P2Pawn.uc:3709` Destroyed() event → 3441 DestroyAllInventory）；主动扔 TossWeapon/TossThisInventory（3307/3338）是另一路径。
4. **尸体处置**：Ragdoll = **Karma 物理 ragdoll**（非独立 corpse actor）——P2Player `RagdollSkels` array + `AActor::execKFreezeRagdoll 0x081847e0`（KPhysic.cpp:775）原生 + P2Pawn UnhookRagdoll/GiveBackRagdoll 脚本；原 Pawn 销毁接 T20-06 三事件（EndState/Destroyed/LostChild，T20-16 更正）。
5. **附带修正（T20-19 遗留 4 项，真改文件）**：① import 循环字段偏移更正（UObject& 读 **SourceLinker@0x14** 非 XObject@0x10；FName& 读 ClassPackage@0+ClassName@4 非 ObjectName@0xc）；② 表项 int 字段读取路径部分断链（export 循环只读 ObjectName；int 字段读取断链，范围/方法写明）；③ 普查对账「5」构成列明（5 个 Poll* latent exec，非脚本声明）；④ 26 号 CSV 6 行 evidence_level 回三档（脚本源码→未验证）。
6. **Top20 收官**：二十项全部完成（见 §5.2 总表）；GUR-026/061/087 本步部分缩小；89 unresolved 与 14 子系统静态终局口径更新建议见 §5.2。

---

## 1. 死亡触发链（任务 1，题眼）

### 1.1 TakeDamage 原生派发与脚本本体

**原生派发点**（native → 脚本 event）：
```
AActor::execHurtRadius 0x0827dff0 (size 0x4b6, UnScript.cpp:3248):
  0x827e375: mov eax, [0x8637304]        // ENGINE_TakeDamage FName (nm B 符号)
  0x827e389: call FindFunctionChecked    // FName -> UFunction
  (随后 ProcessEvent)                     // 派发脚本 event TakeDamage
```
同机制：`execHurtRadiusEX 0x08282410`（`0x8282cc6`）、`execFireHurtRadius 0x0834b400`（`0x834b760`）。**ENGINE_TakeDamage 0x8637304** 由 `UEngine::Init 0x81c4c8c` 构造。

**TakeDamage 脚本本体**（`rebuild/Engine/Classes/Pawn.uc:1288`）：
```
function TakeDamage(int Damage, Pawn instigatedBy, Vector hitlocation, Vector momentum, class<DamageType> damageType):
  actualDamage = Level.Game.ReduceDamage(Damage, self, instigatedBy, HitLocation, Momentum, DamageType)
  Health -= actualDamage                          // 伤害扣血
  PlayHit(actualDamage, hitLocation, damageType, Momentum)
  if (Health <= 0):                               // 死亡判定点
      Killer = instigatedBy.GetKillerController()
      Died(Killer, damageType, HitLocation)       // 触发死亡
```
**死亡判定点 = `Health <= 0`（脚本）**；**Health 字段 DWARF @0x2f4**（实扫）。

### 1.2 Died 事件（纯脚本）

**nm 无 `::Died` 原生符号**——Died 是纯脚本：
- `Pawn.uc:1359` base `function Died(Controller Killer, class<DamageType> damageType, vector HitLocation)`：`PreventDeath` mutator hook（可阻止死亡）+ `Level.Game.Killed` + `TriggerEvent` + `PlayDying`/`ChunkUp`（GibModifier>=100）。
- `P2Pawn.uc:2576` override：errand/achievement/gamestat 逻辑。

### 1.3 Controller 脱离时序

**`Controller.PawnDied`（脚本，`Controller.uc:325`）**：
```
function PawnDied(Pawn P):
  if (Pawn != P) return
  SetLocation(Pawn.Location); Pawn.UnPossessed()   // 脱离（脚本 UnPossessed）
  Pawn = None; PendingMover = None
  if (bIsPlayer):
      if (!IsInState('GameEnded')) GotoState('Dead')   // 玩家：重生状态
  else:
      Destroy()                                        // NPC：Controller 销毁
```
**UnPossess/UnPossessed 均脚本**（`Pawn.uc:308` UnPossessed / `Controller.uc:336` Pawn.UnPossessed()）；**无原生 UnPossess 符号**。

### 1.4 玩家死亡 vs NPC 死亡路径差异（脚本实扫对照）

| 路径 | 玩家（P2Player/PlayerController） | NPC（PersonController/P2Pawn） |
|---|---|---|
| Died 后 | ForceDeathUpdate（Pawn.uc:1394 IsHumanControlled）| — |
| Controller.PawnDied | **GotoState('Dead')**（可重生）| **Destroy()**（Controller 销毁）|
| 事件 | PlayerDied（P2Player.uc:133 const PLAYER_DIED_EVENT）| — |
| 重生 | GotoState('Dead') → 重生逻辑 | 无（Controller 销毁）|

**关键差异**：玩家重生（GotoState Dead）vs NPC 销毁（Destroy）。

---

## 2. 掉落散落（任务 2）

### 2.1 库存散落：Inventory.DropFrom（脚本）

**`Inventory.uc:217` function DropFrom(vector StartLocation)**：
```
DetachFromPawn(Instigator)                    // 从 Pawn detach
Instigator.DeleteInventory(self)              // Owner 清理（接 T20-09 SetOwner）
Inventory = None; Instigator = None
GotoState('')
P = spawn(PickupClass,,,StartLocation)        // 散落物 = spawn PickupClass
if (P == None) { destroy(); return }
P.InitDroppedPickupFor(self)                  // 初始化掉落 Pickup
P.Velocity = Velocity
```
**散落物生成 = `spawn(PickupClass)`**；Owner 清理（DeleteInventory）接 T20-09。

### 2.2 Pickup 生成链 + Mutator CheckReplacement 介入

**生成链**：`Inventory.DropFrom` → `spawn(PickupClass)` → `Pickup.InitDroppedPickupFor`（`Pickup.uc:161`：SetPhysics(PHYS_Falling)+GotoState('')+Inventory=Inv）→ **`Actor.PreBeginPlay`（`Actor.uc:1233`）**：
```
event PreBeginPlay():
  if (!bGameRelevant && NetMode != NM_Client && !Level.Game.BaseMutator.CheckRelevance(Self))
      Destroy()                               // Mutator 可移除 actor
```
**Mutator 介入点**：`BaseMutator.CheckRelevance`（`Mutator.uc:208`）→ `IsRelevant`（201）→ `CheckReplacement`（223，链式 NextMutator）。**掉落 Pickup 生成后经 PreBeginPlay 被 Mutator 审查（可移除/替换）**。

### 2.3 P2Pawn 死亡库存处置：DestroyAllInventory（Destroy 非 Drop）

**`P2Pawn.uc:3709` simulated function Destroyed()**（Pawn 销毁 event）：
```
UnhookRagdoll()                               // ragdoll 解除
GiveBackRagdoll()                             // ragdoll 归还
DestroyAllInventory()                         // 库存销毁（3441）
bloodpool.Destroy(); MyMarker.Destroy(); ...
```
**`DestroyAllInventory`（`P2Pawn.uc:3441`）**：`Inv=Inventory` 链遍历 `Inv.Destroy()`；`Inventory=None/SelectedItem=None/Weapon=None/Armor=0`。
**关键**：**Pawn 销毁时库存 Destroy（非 Drop）**——与主动扔（TossWeapon/TossThisInventory，3307/3338，DropFrom 散落）不同路径。

### 2.4 尸体处置：Karma ragdoll（非独立 corpse actor）

**Ragdoll = Karma 物理 ragdoll**：
- `P2Player.uc:410` `var transient array<KarmaParamsSkel> RagdollSkels` + `InitRagdollSkels`（1062）。
- `P2Pawn.uc:3591` UnhookRagdoll（`KFreezeRagdoll()` 原生）/ `3646` GiveBackRagdoll（`p2p.GiveBackRagdollSkel(self)`）。
- **原生锚点**：`AActor::execKFreezeRagdoll 0x081847e0`（`KPhysic.cpp:775`）；`KInitActorKarma 0x08314030`/`KTermActorKarma 0x08313c50`（C 符号）。
- **无独立 corpse actor**——Pawn 经 Karma 物理变 ragdoll（PHYS_KarmaRagdoll）。

### 2.5 原 Pawn 销毁时序（接 T20-06 三事件）

Pawn 死亡后销毁：`Destroyed()` event（`P2Pawn.uc:3709`）→ `DestroyActor`（ULevel vptr+0xac=`0x081f0900`，T20-06/T20-13）→ DestroyActor 内**三事件**：EndState（FName 0x13d）/ Destroyed（ENGINE_Destroyed）/ LostChild（ENGINE_LostChild）（T20-16 更正）。**死亡→Destroyed event→DestroyActor→三事件**。

---

## 3. 附带修正（任务 3，同一推送，真改文件）

### 3.1 T20-19 遗留①：import 循环字段偏移对账更正

**T20-19 §3.1 称**：import 循环「`call [eax+0x20]=operator<<(UObject&)` 读 XObject@0x10」。

**本步更正（反汇编实扫 `0x8175498-0x81754d4`；addr2line 0x081754a4 → `Core/Src/UnLinker.cpp:115`）**：
```
0x81754a4: lea edx,[esi+0x14]      ; entry+0x14 = SourceLinker@0x14
0x81754ab: call [eax+0x20]         ; operator<<(UObject&) 读 SourceLinker@0x14（非 XObject@0x10）
0x81754b0: [esp+4]=esi (entry+0)
0x81754b7: call [eax+0x1c]         ; operator<<(FName&) 读 ClassPackage@0
0x81754bc: esi+=4 (entry+4)
0x81754c6: call [edx+0x1c]         ; operator<<(FName&) 读 ClassName@4
```
**更正**：UObject& 读 **SourceLinker@0x14**（非 XObject@0x10）；FName& 读 **ClassPackage@0 + ClassName@4**（非 ObjectName@0xc）；**XObject@0x10 / ObjectName@0xc 不在此循环读取**。export 循环读 ObjectName@0xc（T20-19 正确，不变）。

### 3.2 T20-19 遗留②：表项 int 字段读取路径（部分断链）

**export 循环（`0x8175460-0x8175483`）只读 ObjectName@0xc（operator<< FName&）**；int 字段（ClassIndex/SuperIndex/PackageIndex/ObjectFlags/SerialSize/SerialOffset）**未在 export 循环逐字段读取**。

**断链说明**：
- **实扫范围**：ULinker::Serialize 全函数（`0x8175320-0x81755d0`）+ CreateExport `0x08178a60`。
- **方法**：objdump 全反汇编 + 字段偏移 grep + 循环结构追溯。
- **断链**：export int 字段读取路径未逐字段定位；可能经 FCompactIndex（`0x81753fe`）压缩编码、或 CreateExport 内间接读取、或多循环协同（ULinker::Serialize 含多个循环：FCompactIndex 读 + export ObjectName 循环 + import SourceLinker/ClassPackage/ClassName 循环 + 其他）；**未完全展开（实扫后仍断链）**。

### 3.3 T20-19 遗留③：普查对账「5」逐项构成列明

**T20-19 对账**「24 函数声明 + 5 = 29 注册表行」中「5」构成：
- **5 个 Poll\* latent 轮询 exec**：`execPollMoveTo` / `execPollMoveToward` / `execPollFinishRotation` / `execPollWaitForLanding` / `execPollWaitToSeeEnemy`。
- 这些**不在 Controller.uc/AIController.uc 24 脚本声明中**（rebuild/ 树 .uc 实扫无 Poll* 声明）——latent 轮询 exec 由 VM/编译器生成（latent function polling）。
- **对账**：24 脚本声明 + 5 Poll* = 29 注册表行 ✓。

### 3.4 T20-19 遗留④：26 号 CSV 6 行 evidence_level 回三档

**T20-19 26 号 CSV 6 行** evidence_level=「脚本源码(行为未动态验证）」非三档标准。
**本步更正**：6 行 → **「未验证」**（脚本源码、行为未动态验证 = 未验证档）。6 行构成：`binary_native_gameinfo_census` 1 + `binary_native_mutator` 3 + `binary_native_fixup` 2。

### 3.5 修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/27_NATIVE_PAWN_DEATH_DROP_CALLSITES.csv` | 新增，15 数据行 + 1 表头 | +16 |
| `native/NATIVE_PAWN_DEATH_DROP_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/NATIVE_GAMEINFO_MUTATOR_REPORT.md` | T20-19 遗留①②③更正（import 偏移/int 字段断链/普查对账 5） | ±若干行内容替换 |
| `native/26_NATIVE_GAMEINFO_MUTATOR_CALLSITES.csv` | T20-19 遗留④：6 行 evidence_level 回三档（脚本源码→未验证） | ±6 行内容替换（行数不变，仍 19 数据行） |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：26 CSV 仍 19 数据行（evidence_level 内容替换）；T20-19 报告行数变化见 diff stat；27 CSV 新增 16 行。

---

## 4. 未决收尾（任务 4）

### 4.1 GUR 逐条（死亡/掉落相关，按 06 CSV 关联列 GUR-026/061/087）

| GUR | 定义 | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-026** | 30 条 native-lifecycle 销毁声明是否证明完整销毁 | **本步部分涉及**：Pawn 销毁链坐实（Destroyed event→DestroyActor→三事件 EndState/Destroyed/LostChild）；DestroyAllInventory（Destroy 链）坐实；但「30 条声明完整证明」须逐条核对，本步仅覆盖 Pawn/Inventory 销毁路径。 | 30 条声明逐条完整证明；运行时销毁结果。 |
| **GUR-061** | 库存/GameState 跨旅行载体（T20-12/13/19 已述） | **本步不升级**：死亡掉落（DestroyAllInventory/DropFrom）与跨旅行载体（ExportTravel TMap）是不同路径；本步坐实死亡时库存 Destroy（非 Drop），与旅行载体机制正交。维持既有判定。 | 跨层指针同一性/守恒。 |
| **GUR-087** | 子系统级对象守恒与生命周期完整性 | **本步部分缩小**：Pawn 死亡→库存 Destroy→ragdoll→Pawn 销毁链坐实（生命周期一段）；但「子系统级完整守恒」须全子系统核对。 | 全子系统守恒；运行时对象身份。 |

**本步静态关闭的子问题**：Pawn 死亡触发链（TakeDamage 原生派发/脚本本体/Health<=0 判定/Died 脚本/Controller 脱离）、玩家 vs NPC 差异、库存散落（DropFrom spawn Pickup）、Mutator CheckReplacement 介入点（Actor.PreBeginPlay）、P2Pawn 死亡库存 DestroyAllInventory、Karma ragdoll（非独立 corpse）、Pawn 销毁接 T20-06 三事件。
**本步不关闭的**：GUR-026（30 条逐条）、GUR-087（全子系统守恒）——须更大范围核对/运行时。

### 4.2 Top20 收官清点

#### 4.2.1 Top20 二十项完成状态总表

| # | 项 | 步数 | head（完成时） | 状态 |
|---|---|---|---|---|
| 1 | T20-01 Browse 分支全图 | 步 1-2 | （早期） | 关闭（静态分支图）|
| 2 | T20-02 （Inventory 链）| 步 3 | （早期） | 关闭/缩小 |
| 3 | T20-03 保存序列化 | 步 4 | （早期） | 关闭（SavePackage/Serialize/ExportProperties）|
| 4 | T20-04 加载身份缓存 | 步 5 | （早期） | 关闭（LoadPackage/IndexToObject/CreateExport/Preload）|
| 5 | T20-05 SaveGame 触发 | 步 11 | 3c5efaff | 关闭 |
| 6 | T20-06 销毁链 | 步 6-7 | （早期） | 关闭（DestroyActor/三事件 T20-16 更正）|
| 7 | T20-07 Spawn 桥 | 步 8 | （早期） | 关闭 |
| 8 | T20-08 SpawnPlayActor/Travel 回调 | 步 9 | （早期） | 关闭（Pre→AcceptInventory→Post）|
| 9 | T20-09 SetOwner 库存 Owner | 步 10 | （早期） | 关闭 |
| 10 | T20-10 ExportTravel/bTravel | 步 13 | 209b4728 | 关闭（触发链闭合 GUR-043）|
| 11 | T20-11 GNatives 注册表 | 步 12 | （早期） | 关闭（586 注册/308 非-1）|
| 12 | T20-12 算子配对 | 步 14 | 64cf549f | 关闭（105/105 配对）|
| 13 | T20-13 ClientTravel/URL | 步 15 | 7db0b35e | 关闭（execClientTravel/旧 PC 销毁时序）|
| 14 | T20-14 PostLoad 时序 | 步 16 | 23d9d10a | 缩小（ConditionalPostLoad 链；BeginPlay vs PostLoadGame 序断链）|
| 15 | T20-15 引擎级序列化 | 步 17 | f808ac76 | 关闭（bit24 设置点/FArchive/ULinker）|
| 16 | T20-16 FName 表/index 0x13d | 步 18 | 19e48e45 | 关闭（index 0x13d=EndState）|
| 17 | T20-17 NPC/AI 抽样 | 步 19 | e81a4239 | 缩小（AI exec bodies 可恢复；行为须运行时）|
| 18 | T20-18 Weapons token | （早期）| （早期） | 关闭（187/187 token）|
| 19 | T20-19 GameInfo/Mutator | 步 20 | 7a32ff0a | 关闭（GameInfo 原生面/Mutator 链/包表读取）|
| 20 | T20-20 Pawn 死亡掉落 | 步 21 | （本步） | 关闭（死亡触发链/掉落散落/ragdoll/销毁时序）|

**Top20 二十项全部完成**（关闭 17 / 缩小 3：T20-14 PostLoad 序断链、T20-17 AI 行为须运行时、T20-02 早期口径）。

#### 4.2.2 89 unresolved 与 14 子系统静态终局口径更新建议

- **89 unresolved（GUR89）**：经 21 步深挖，**静态可闭子问题**已覆盖：销毁链（GUR-017/023）、ExportTravel 触发链（GUR-043）、bit24 设置点（GUR-001/004/085 部分）、FName/index 0x13d（GUR-016）、算子配对（GUR-066/086）、AI exec bodies（GUR-066/086 维持）、GameInfo/Mutator 原生面、Pawn 死亡链。**仍须运行时**：AI 行为逻辑（决策/阈值）、跨层指针守恒（GUR-061/087）、30 条销毁声明逐条（GUR-026）、weekend mode/autosave 脚本行为（GUR-045/050）、`.usa` 实际内容（C5 授权边界）。**建议口径**：89 中静态可闭子问题约半已闭/缩小；运行时边界（AI 行为/指针守恒/.usa 内容/脚本决策）维持 PRESERVED/NOT_VERIFIABLE。
- **14 子系统**：CORE_ENGINE（注册表/算子/序列化/FName 闭合）、WEAPONS_COMBAT（token 闭合）、ACTOR_LIFECYCLE（销毁链闭合）、LEVEL_TRAVEL/PLAYER_CONTROLLER（ClientTravel/PostLoad 缩小）、SAVE_LOAD（序列化闭合）、INVENTORY/PAWN（死亡掉落/Owner 闭合）、NPC_AI（exec bodies 缩小，行为运行时）、GAMEINFO_MUTATOR（原生面闭合）、DAY_TRANSITION（weekend mode 脚本层未深入）等。**建议口径**：每子系统标注「静态闭合子集 + 运行时边界」，不宣称全子系统关闭。

---

## 5. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 15（分项和 5+6+4） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 3 有地址 / 3 唯一 / 0 重复 / 12 无地址 | ✅ |
| file/line 填实或说明 | 不许全空/假填 | 3 有地址行 DWARF 填实；12 无地址行 note 说明 | ✅ |
| evidence_level 三档 | 符号表实锤/反汇编推断/未验证 | 全表三档（反汇编推断 5 + 未验证 10） | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 15 = 15 | ✅ |
| 死亡触发链 | TakeDamage/Died/Health/Controller 脱离 | §1（原生派发 execHurtRadius/脚本本体/Health@0x2f4/Died 脚本/PawnDied） | ✅ |
| 玩家 vs NPC 差异 | 脚本实扫对照 | §1.4（玩家 GotoState Dead 重生 vs NPC Destroy） | ✅ |
| 掉落散落 | DropInventory/ThrowWeapon 归属 | §2（DropFrom 脚本 spawn Pickup；DestroyAllInventory Destroy；TossWeapon 主动扔） | ✅ |
| 散落物 Spawn + Owner 清理 | 接 T20-09 | §2.1（spawn PickupClass + DeleteInventory Owner 清理） | ✅ |
| Mutator CheckReplacement 介入 | 脚本逐条 | §2.2（Actor.PreBeginPlay→CheckRelevance→CheckReplacement） | ✅ |
| 尸体处置 | Ragdoll/ corpse Actor | §2.4（Karma ragdoll 非独立 actor；execKFreezeRagdoll 原生） | ✅ |
| 原 Pawn 销毁时序 | 接 T20-06 三事件 | §2.5（Destroyed event→DestroyActor→EndState/Destroyed/LostChild） | ✅ |
| 附带修正真改 | diff 含被改文件 | §3（T20-19 四项；4 文件） | ✅ |
| import 循环偏移 | 更正 | §3.1（SourceLinker@0x14 非 XObject@0x10） | ✅ |
| 表项 int 字段 | 补展开或断链+过程 | §3.2（断链，范围/方法写明） | ✅ |
| 普查对账「5」 | 逐项构成 | §3.3（5 Poll* latent exec） | ✅ |
| 26 CSV evidence 三档 | 回三档 | §3.4（6 行→未验证） | ✅ |
| GUR-026/061/087 | 关闭/剩余清单 | §4.1（部分缩小；运行时边界） | ✅ |
| Top20 收官总表 | 二十项每项一行 | §4.2.1（20 项总表） | ✅ |
| 89 unresolved/14 子系统口径 | 更新建议 | §4.2.2 | ✅ |
| 运行时未写成已验证 | 是 | AI 行为/指针守恒/.usa/脚本决策均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 6. 运行时边界（必须写明，不得省略）

1. **运行时实际行为未验证**：Pawn 死亡触发链/掉落散落/ragdoll/Controller 脱离的运行时实际派发结果/对象身份/顺序未验证。
2. **`.usa` 未碰**：未读/写/删存档文件；包文件实际内容未验证。
3. **脚本本体行为未动态验证**：TakeDamage/Died/DropFrom/DestroyAllInventory/PawnDied 均脚本（evidence_level=未验证），运行时实际行为未验证。
4. **表项 int 字段读取路径断链**：export int 字段（ClassIndex 等）读取未逐字段定位（§3.2 范围/方法写明）。
5. **AI 行为逻辑须运行时**（T20-17 边界维持）：死亡/掉落的 AI 决策（如 NPC 死亡反应）须运行时。
6. **GUR-026（30 条逐条）/GUR-087（全子系统守恒）未关闭**：须更大范围核对/运行时。
7. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 7. 结论

1. **死亡触发链**：TakeDamage 原生派发（execHurtRadius/execHurtRadiusEX/execFireHurtRadius ProcessEvent ENGINE_TakeDamage）+ 脚本本体（Pawn.uc:1288 Health-=damage，Health<=0→Died）；Health@0x2f4（DWARF）；Died 纯脚本（Pawn.uc:1359/P2Pawn.uc:2576）；Controller 脱离 Controller.PawnDied（玩家 GotoState Dead 重生 / NPC Destroy）。
2. **玩家 vs NPC 差异**：玩家重生（GotoState Dead + PlayerDied 事件）vs NPC 销毁（Destroy）。
3. **掉落散落**：Inventory.DropFrom（脚本，spawn PickupClass + DeleteInventory Owner 清理接 T20-09）；Mutator CheckReplacement 介入 = Actor.PreBeginPlay；P2Pawn 死亡库存 = DestroyAllInventory（Destroy 非 Drop）；主动扔 TossWeapon 另一路径。
4. **尸体处置**：Karma ragdoll（非独立 corpse actor）；execKFreezeRagdoll 0x081847e0 原生 + UnhookRagdoll/GiveBackRagdoll 脚本；Pawn 销毁接 T20-06 三事件（EndState/Destroyed/LostChild）。
5. **附带修正（T20-19 遗留 4 项）**：import 循环偏移更正（SourceLinker@0x14）/ 表项 int 字段断链 / 普查对账「5」= Poll* latent exec / 26 CSV evidence 回三档。
6. **Top20 收官**：二十项全部完成（关闭 17 / 缩小 3）；89 unresolved 静态可闭子问题约半已闭/缩小，运行时边界维持；14 子系统标注「静态闭合子集 + 运行时边界」。

---

**提交信息：** `Add T20-20 Pawn death drop (Top20 final): death chain (TakeDamage native dispatch via execHurtRadius ProcessEvent + script body Pawn.uc:1288 Health<=0->Died, Health@0x2f4, Died script-only, Controller.PawnDied player-respawn vs NPC-destroy), drop scatter (Inventory.DropFrom script spawn PickupClass + DeleteInventory owner cleanup, Mutator CheckReplacement via Actor.PreBeginPlay, P2Pawn DestroyAllInventory destroy-not-drop), corpse (Karma ragdoll not separate actor, execKFreezeRagdoll native), Pawn destroy -> T20-06 three events; fix T20-19 four items (import loop offset SourceLinker@0x14, int field read broken-link, census 5 = Poll* latent exec, 26 CSV evidence three-tier); Top20 completion table (20/20 done); native/27_NATIVE_PAWN_DEATH_DROP_CALLSITES.csv + native/NATIVE_PAWN_DEATH_DROP_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
