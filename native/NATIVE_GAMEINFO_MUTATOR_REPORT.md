# 第 20 步（T20-19）GameInfo/Mutator（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `e81a4239`（第 19 步 T20-17 NPC/AI 抽样）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_GAMEINFO_MUTATOR_REPORT.md` + `native/26_NATIVE_GAMEINFO_MUTATOR_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/脚本运行时行为）。**静态路径存在 ≠ 运行时实际行为已证。**

**CSV 对账（列语义写死）：** `native/26_NATIVE_GAMEINFO_MUTATOR_CALLSITES.csv` 表头 1 行 + 数据行 **19 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**5 有地址全部唯一，0 重复，14 无地址行**（普查行/结构行/修正行无单一主体指令地址，已在 scope/note 说明）；`file`/`line` 列 **5 个有地址行全部以 DWARF `addr2line -f -C -e` 填实**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对，如 `Engine/Src/UnGame.cpp:1954`），**14 个无地址行 file/line 留空并在 note 说明原因**；scope 列分布：`binary_native_gameinfo_census` 2、`binary_native_gameinfo_gen` 3、`binary_native_mutator` 4、`binary_native_pkgtable` 5、`binary_native_fixup` 5；**分项和 2+3+4+5+5 = 19 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **GameInfo 原生面（题眼）**：脚本 `GameInfo.uc` native 声明——**函数声明 3**（GetNetworkNumber/ParseKillMessage/DeleteSave）+ **类声明 native; 1** = 4（函数声明与类声明分开计数）；注册表 08 号 CSV 交叉 **3 行**（execDeleteSave/execGetNetworkNumber/execParseKillMessage）**全 register_noop**（index=-1，名字分发，GEngineAGameInfoNatives）；未注册 0。GameInfo 生成点 = LoadMap `SpawnActor`（vtable+0xb4）`0x81dd01e` → 写入 `[LevelInfo+0x410]`（ALevelInfo::Game@0x410 DWARF）；关系字段 AGameInfo::BaseMutator@0x368 / MutatorClass@0x35c。
2. **Mutator 链**：链表字段 AMutator::NextMutator@0x268（DWARF）/ AGameInfo::BaseMutator@0x368（链表头）；**AddMutator = 纯脚本**（GameInfo.uc:553 DynamicLoadObject+Spawn+链表插入；Mutator.uc:134 链插入），**无原生 exec**；**Mutator 事件（ModifyPlayer/ModifyLogin/CheckReplacement/PlayerChangedClass）= 纯脚本链式调用**（GameInfo.uc:1134 BaseMutator.ModifyPlayer；Mutator.uc:81 NextMutator 链），**无原生 ProcessEvent 派发**；POSTAL2 实际 Mutator 子类 **13 个**（MultiBase 1 + MultiGame 7 + MultiStuff 4 + Postal2Game 1，分项和=13）。
3. **包表数据读取路径（T20-16/17 前置回收）**：**T20-16「表读取不在 ULinker::Serialize」错误——表读取确在 ULinker::Serialize 内**。CountBytes 之后经 operator<< 循环读取：① `0x81753fe call operator<<(FArchive&,FCompactIndex&)`；② **export 循环 `0x8175460-0x8175483`：`call [eax+0x1c]=operator<<(FName&)` 读 ObjectName@0xc，stride 0x24**；③ **import 循环 `0x8175498-0x81754d4`（第 21 步更正）：`call [eax+0x20]=operator<<(UObject&)` 读 SourceLinker@0x14 + `call [eax+0x1c]=operator<<(FName&)` 读 ClassPackage@0/ClassName@4，stride 0x1c；XObject@0x10/ObjectName@0xc 不在该循环读取**。FObjectExport（36B）/FObjectImport（28B）字段偏移 DWARF 实锤；FArchive vtable +0x1c=operator<<(FName&)、+0x20=operator<<(UObject*&)。CreateExport/IndexToObject 衔接：表数据读取先于对象构造。
4. **附带修正（T20-17 遗留 5 项，真改文件）**：① 普查 28→24 口径更正（函数声明 23+1=24，非 28；28 混合类声明/注释）；② register_noop 4 个误述更正（实为 EndClimbLadder/FindPathTowardNearest/InLatentExecution/StopWaiting，非 Poll* 系列）；③ 抽样计数统一（9 = 6 exec + 3 真实现，非「8 exec + 1 FindPath」）；④ 24 号 CSV +3 误写 +4 更正（T20-17 line 209 残留）；⑤ 25 号 CSV operator<< 行 address 改调用点（0814fa60→0814fabc）、evidence_level 回三档（符号表实锤）。
5. **GUR-045/050**：本步 GameInfo/Mutator 原生面坐实（生成点/关系字段/Mutator 链/包表读取），但 GUR-045（weekend mode 改变 day/errand/travel 行为）/GUR-050（autosave 与 day commit 交互）属**脚本/数据层行为**，本步未深入；维持既有判定。

---

## 1. GameInfo 原生面（任务 1，题眼）

### 1.1 脚本 GameInfo native 声明普查（函数声明与类声明分开计数）

**实扫 `rebuild/Engine/Classes/GameInfo.uc`**：

| 类别 | 计数 | 明细 |
|---|---|---|
| **函数声明**（native function） | **3** | `205: native function string GetNetworkNumber()`；`1199: static native function string ParseKillMessage(...)`；`1672: native function bool DeleteSave(int slotNo)` |
| **类声明**（native;） | **1** | `17: native;`（类级） |
| 注释（不计） | 1 | `1671: // Kamek 1/17 - add native function for deleting saves` |
| **总** | **4** | 函数声明 3 + 类声明 1 |

**口径**：函数声明（native function）与类声明（native;）**分开计数**（任务要求）；注释不计。

### 1.2 注册表 08 号 CSV 交叉

**实扫 `native/08_NATIVE_REGISTRY_MAP.csv`**：`grep -cE AGameInfo` = **3 行**，**全 register_noop**（index=-1）：

| exec | 地址 | 表 | 分发 |
|---|---|---|---|
| execDeleteSave | `0x0827d0b0` | GEngineAGameInfoNatives | register_noop（名字分发） |
| execGetNetworkNumber | `0x082806f0` | GEngineAGameInfoNatives | register_noop（名字分发） |
| execParseKillMessage | `0x08280a30` | GEngineAGameInfoNatives | register_noop（名字分发） |

**3 个 native 函数声明全注册（名字分发），未注册 0**；类声明 native; 不对应注册行。**与 AI exec（register 有 index）不同**——GameInfo exec 全走名字分发（T20-12/T20-16 机制）。

### 1.3 GameInfo 生成点与 LevelInfo 关系字段

**GameInfo 生成点（LoadMap 内）**：`SpawnActor`（ULevel vtable+0xb4 = `0x081f20a0`）`0x81dd01e`（`Engine/Src/UnGame.cpp:1954`）；`StaticLoadClass @0x81dcfd7`；生成 AGameInfo 类；**写入 `[LevelInfo+0x410]`**（T20-08 已述，本步坐实）。

**关系字段（DWARF 实锤）**：
- `ALevelInfo::Game@0x410`（GameInfo 指针）/ `NavigationPointList@0x414` / `ControllerList@0x418`。
- `AGameInfo`（byte_size 964）：`MutatorClass@0x35c` / `BaseMutator@0x368`。
- GameInfo `eventInitGame` 调用点 `0x81db8aa`（`[LevelInfo+0x410]`=GameInfo）。

**GameInfo↔LevelInfo 关系**：`LevelInfo.Game@0x410` ↔ `GameInfo`；`GameInfo.BaseMutator@0x368` = Mutator 链表头。

---

## 2. Mutator 链（任务 1）

### 2.1 Mutator 链表字段

**DWARF 实锤**：
- `AMutator`（byte_size 676）：`NextMutator@0x268`（AMutator* 链表下一项）。
- `AGameInfo::BaseMutator@0x368`（链表头）。
- 脚本侧：`var Mutator NextMutator`（`Mutator.uc:15`）/ `var Mutator BaseMutator`（`GameInfo.uc:93`，注释「linked list of Mutators」）。

**Mutator 链表**：`BaseMutator`（头）→ `NextMutator` 链。

### 2.2 AddMutator 归属：纯脚本，非原生

**实扫**：
- `rebuild/Engine/Classes/GameInfo.uc:553`：`function AddMutator(string mutname, optional bool bUserAdded)`——`DynamicLoadObject(mutname, class'Class')` → `Spawn(mutClass)` → `BaseMutator.AddMutator(mut)`（链表插入）。
- `rebuild/Engine/Classes/Mutator.uc:134`：`function AddMutator(Mutator M)`——`NextMutator.AddMutator(M)` 链插入。
- `rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:4942`：覆盖。
- **nm 无 `AMutator::execAddMutator` / `AGameInfo::execAddMutator` 原生符号**。

**结论**：**AddMutator = 纯脚本**（DynamicLoadObject + Spawn + 链表插入），**无原生 exec**；Mutator 加载经脚本 `DynamicLoadObject`。

### 2.3 Mutator 事件派发：纯脚本链式调用，无原生 ProcessEvent

**实扫**：nm **无** `ModifyPlayer`/`CheckReplacement`/`ModifyLogin`/`PlayerChangedClass` 原生符号。Mutator 事件经**脚本链式调用**：
- `GameInfo.uc:1134`：`BaseMutator.ModifyPlayer(PlayerPawn)`。
- `Mutator.uc:81`：`NextMutator.ModifyPlayer(Other)`（链传递）。
- `GameInfo.uc:718`：`BaseMutator.ModifyLogin(Portal, Options)`。
- `GameInfo.uc:925`：`BaseMutator.PlayerChangedClass(aPlayer)`。
- `Mutator.uc:201`：`bResult = CheckReplacement(Other, bSuperRelevant)`（链）。

**结论**：**Mutator 事件（ModifyPlayer/ModifyLogin/CheckReplacement/PlayerChangedClass）= 纯脚本链式调用，无原生 ProcessEvent 派发点**。与 GameInfo event（eventLogin/eventInitGame 经原生 ProcessEvent）不同。

### 2.4 POSTAL2 实际 Mutator 使用

**实扫 `rebuild/` 树**：`grep -rln "extends Mutator" --include=*.uc` = **13 文件**：

| 包 | 计数 | 类 |
|---|---|---|
| MultiBase | 1 | DMMutator |
| MultiGame | 7 | MutCTFNoTouchReturns / MutEDStuff / MutMachete / MutNoCrack / MutNoSavedHealth / MutScythe / MutSledge |
| MultiStuff | 4 | MutAlwaysGib / MutGBDoubleStrength / MutInstaKill / MutLowGrav |
| Postal2Game | 1 | P2GameMod |
| **分项和** | **13** | 1+7+4+1 = 13 = 总数 |

**多为多人游戏/彩蛋 Mutator**；`P2GameMod` 是 Postal2 主 Mod 基类（`SendPlayerTo` PreTravel hook 所在，T20-13 已述）。

---

## 3. 包表数据读取路径（任务 2，T20-16/17 前置回收）

### 3.1 T20-16 错误更正：表读取确在 ULinker::Serialize 内

**T20-16 §2.4/§6 称**：「表数据读取经 archive Serialize（operator<<）……实际表读取在别处（LoadPackage/CREATEEXPORT 路径）」「ULinker::Serialize 内 [eax+0x18] 调用均为 CountBytes（字节计数），非表读取」。

**本步更正（反汇编实锤）**：**表读取确在 ULinker::Serialize 内**，位于 CountBytes **之后**，经 operator<< 循环读取：

```
ULinker::Serialize 0x08175320:
  ① 0x8175355: call UObject::Serialize 0x08153250        // 包 header
  ② 0x8175372/0x817539a: call [eax+0x18]=CountBytes      // import/export 字节计数（T20-16 改判正确）
  ③ 0x81753fe: call operator<<(FArchive&,FCompactIndex&) 0x08153010   // 读 FCompactIndex
  ④ 0x8175425: FArray::Realloc(4)                         // 分配数组
  ⑤ export 循环 0x8175460-0x8175483:
       edx=[ebp+0x84]=ExportMap.Data; edi=index*0x24 (stride 36); edx+=edi+0xc (ObjectName@0xc)
       call [eax+0x1c]=operator<<(FName&)                 // 读 ObjectName (FName) per export
       loop: edi+=0x24, cmp [ebp+0x88]=ExportMap.Count
  ⑥ import 循环 0x8175498-0x81754d4（第 21 步 T20-20 实扫更正）:
       esi=[ebp+0x78]=ImportMap.Data + index*0x1c (stride 28)
       0x81754a4: lea edx,[esi+0x14]; call [eax+0x20]=operator<<(UObject&)   // 读 SourceLinker@0x14（**非 XObject@0x10**）
       0x81754b7: call [eax+0x1c]=operator<<(FName&)  arg=entry+0           // 读 ClassPackage@0
       0x81754c6: call [edx+0x1c]=operator<<(FName&) arg=entry+4           // 读 ClassName@4
       // XObject@0x10 / ObjectName@0xc 不在此循环读取（本循环只读 SourceLinker + ClassPackage + ClassName）
```

**T20-16 错误**：把 CountBytes（②）当作全部，遗漏了 CountBytes **之后**的 operator<< 表读取循环（⑤⑥）。**表数据读取确在 ULinker::Serialize 内**（operator<< 循环），非「别处」。

### 3.2 FObjectExport / FObjectImport 结构（DWARF 实锤）

**FObjectExport**（byte_size=36=0x24）：

| 字段 | 偏移 | 说明 |
|---|---|---|
| ClassIndex | 0x0 | int |
| SuperIndex | 0x4 | int |
| PackageIndex | 0x8 | int |
| ObjectName | 0xc | FName（经 operator<< 读取） |
| ObjectFlags | 0x10 | int |
| SerialSize | 0x14 | int |
| SerialOffset | 0x18 | int |
| _Object | 0x1c | UObject* |
| _iHashNext | 0x20 | int |

**FObjectImport**（byte_size=28=0x1c）：

| 字段 | 偏移 | 说明 |
|---|---|---|
| ClassPackage | 0x0 | int |
| ClassName | 0x4 | int |
| PackageIndex | 0x8 | int |
| ObjectName | 0xc | FName |
| XObject | 0x10 | UObject*（**不在** import 循环读取——第 21 步更正） |
| SourceLinker | 0x14 | ULinker*（经 operator<<(UObject&) 读取——第 21 步更正） |
| SourceIndex | 0x18 | int |

**stride 一致**：FObjectExport 0x24=36 与 export 循环 `edi+=0x24` 一致；FObjectImport 0x1c=28 与 import 循环 `esi+=0x1c` 一致。

**第 21 步更正（T20-20）**：import 循环（`0x8175498-0x81754d4`）实扫：`operator<<(UObject&)` 的实参是 `entry+0x14=SourceLinker`（**非 XObject@0x10**）；两次 `operator<<(FName&)` 实参是 `entry+0=ClassPackage` 与 `entry+4=ClassName`（**非 ObjectName@0xc**）。XObject@0x10/ObjectName@0xc 不在该循环读取（由其他循环/路径读取，未逐字段定位——断链，范围：ULinker::Serialize 全函数）。

### 3.3 FArchive vtable 槽位（表读取用）

FArchive vtable（vptr=symbol+8）：
- `+0x18` = CountBytes（`0x0811bd60`，stub）——字节计数（②）。
- `+0x1c` = **operator<<(FName&)**（`0x0811bd70`）——读 FName（⑤⑥ ObjectName）。
- `+0x20` = **operator<<(UObject*&)**（`0x0811bd80`）——读 UObject*（⑥ XObject）。

### 3.4 CreateExport / IndexToObject 衔接（表项→对象）

**包加载链**（T20-04/14/15/19 综合）：
```
ULinker::Serialize（读 header + CountBytes + operator<< 表读取循环 ⑤⑥）
  → CreateExport 0x08178a60（读 ExportMap[index] FObjectExport → StaticConstructObject 构造新对象，置 bit24 via flags or 0x1000200，T20-15）
  → IndexToObject 0x081786f0（解析 index→既有对象，无 +0x1c 写，不置 bit24）
  → Preload 0x08175710（set bit15 包裹 obj->Serialize）
  → EndLoad 0x08151b70 → ConditionalPostLoad 0x08151dec（读 bit24 → virtual PostLoad，T20-14/15）
```

**表数据读取（ULinker::Serialize operator<<）先于 CreateExport/IndexToObject（对象构造）**——表项先读入内存（FObjectExport/FObjectImport 数组），再由 CreateExport/IndexToObject 逐 index 构造/解析对象。

---

## 4. 附带修正（任务 3，同一推送，真改文件）

### 4.1 T20-17 遗留①：普查 28→24 口径更正

**T20-17 称**：Controller.uc 26 + AIController.uc 2 = 28 native 声明。

**本步更正（口径细化）**：
- `Controller.uc` 26 = **23 函数声明** + 2 类声明（18 `native` / 19 `nativereplication`）+ 1 注释（144 `// native AI functions`）。
- `AIController.uc` 2 = **1 函数声明**（21 `WaitToSeeEnemy`）+ 1 类声明（10 `native;`）。
- **函数声明普查 = 23 + 1 = 24**（非 28；28 混合了类声明/注释）。
- **对账（第 21 步 T20-20 逐项构成）**：注册表 29 唯一 exec = **24 脚本函数声明**（Controller.uc 23 + AIController.uc 1）+ **5 个 Poll\* latent 轮询 exec**（execPollMoveTo/execPollMoveToward/execPollFinishRotation/execPollWaitForLanding/execPollWaitToSeeEnemy——rebuild/ 树 .uc 实扫无声明，由 VM/编译器为 latent 函数生成轮询 exec）。24 + 5 = 29 ✓。**24 函数声明中对应注册表 register 有 index 者另计**（注册表 29 = register 25 + register_noop 4；register_noop 4 = execEndClimbLadder/execFindPathTowardNearest/execInLatentExecution/execStopWaiting，见 §4.2）。

### 4.2 T20-17 遗留②：register_noop 4 个误述更正

**T20-17 称**：register_noop 4 = Poll* latent 轮询系列。

**本步更正（实扫 08 CSV）**：4 个 register_noop 实为：
- `execEndClimbLadder 0x081bf6c0`
- `execFindPathTowardNearest 0x081bea20`
- `execInLatentExecution 0x081bc120`
- `execStopWaiting 0x081ba280`

（均 AController，表 GEngineAControllerNatives）。**非 Poll* 系列**——Poll* 如 `execPollMoveTo 0x081b8f90` 是 **register 有 index 501**（非 noop）。

### 4.3 T20-17 遗留③：抽样计数统一

**T20-17 称**：「8 exec + 1 FindPath」= 9。

**本步更正**：9 函数 = **6 exec**（execCanSee/execMoveTo/execWaitToSeeEnemy/execFindPathTo/execFindBestInventoryPath/execPickTarget）+ **3 真实现**（SeePawn/LineOfSightTo/FindPath，非 exec 前缀）= 9。**全文统一一个数 9**（T20-17 报告 §1.4/§4.1/验收表/结论中「8 exec + 1 FindPath」更正为「6 exec + 3 真实现」）。

### 4.4 T20-17 遗留④：24 号 CSV +3 误写 +4 更正

**T20-17 报告 line 209 残留**：「24 CSV 21→25（+4）」，与 §3.3/§3.5/验收表/结论（21→24，+3）**不一致**。

**本步更正**：实际 24 CSV 21→24（**+3**，ENGINE_LostChild/SeePlayer/HearNoise；Destroyed 已有不重复）；line 209 更正为 +3。

### 4.5 T20-17 遗留⑤：25 号 CSV operator<< 行修正

**T20-17 25 CSV operator<< 行**：address=`0814fa60`（FNameEntry operator<< 函数入口）、evidence_level=反汇编推断。

**本步更正（任务要求）**：
- **address 改调用点**：`0814fa60`（函数入口）→ **`0814fabc`**（`call [eax+0x8]` 指令地址，operator<< 内字符串写调用点）。
- **evidence_level 回三档**：调用点地址系 objdump 实扫指令地址，标 **符号表实锤**（指令地址实锤；三档 = 符号表实锤/反汇编推断/未验证）。
- file/line 同步更正：`Core/Inc/UnArc.h:164`（addr2line 0814fabc 实值）。

### 4.6 修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/26_NATIVE_GAMEINFO_MUTATOR_CALLSITES.csv` | 新增，19 数据行 + 1 表头 | +20 |
| `native/NATIVE_GAMEINFO_MUTATOR_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/NATIVE_NPC_AI_REPORT.md` | T20-17 遗留 5 项更正（普查 28→24 / register_noop 误述 / 抽样计数 / 24 CSV +3 / 见 25 CSV） | ±若干行内容替换 |
| `native/25_NATIVE_NPC_AI_CALLSITES.csv` | operator<< 行 address 0814fa60→0814fabc、evidence_level 回三档、file/line 更正 | ±1 行内容替换（行数不变，仍 19 数据行） |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：25 CSV 仍 19 数据行（operator<< 行内容替换）；T20-17 报告行数变化见 diff stat；26 CSV 新增 20 行。

> **第 21 步（T20-20）后续更正**：26 号 CSV 中 6 行 evidence_level 原标「脚本源码(行为未动态验证)」（非三档标准），已于第 21 步统一回三档之「未验证」（构成：gameinfo_census 1 + mutator 3 + fixup 2）。**行数/地址四数/scope 分布均不变**（仍 19 数据行、5 有地址、分项和 2+3+4+5+5），仅 evidence_level 字段值替换。详见 `native/NATIVE_PAWN_DEATH_DROP_REPORT.md` §3.4。

---

## 5. 未决收尾（任务 4）

### 5.1 GUR 逐条（GameInfo/Mutator 相关，按 06 CSV 关联列）

06 CSV T20-19 关联 **GUR-045**（weekend mode）/ **GUR-050**（autosave/day 交互）。

| GUR | 定义 | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-045** | AWPGameInfo/TWPGameInfo weekend mode 如何改变 day/errand/travel 行为 | **本步部分涉及**：GameInfo 原生面坐实（生成点 SpawnActor→[LevelInfo+0x410]、关系字段 BaseMutator@0x368、3 exec 名字分发）；但 weekend mode 的 day/errand/travel 行为改变是**脚本/数据层逻辑**（AWPGameInfo/TWPGameInfo 脚本子类），本步未深入脚本行为。 | weekend mode 脚本行为（day/errand/travel 改变）须脚本层分析/运行时。 |
| **GUR-050** | autosave 是否与 day commit 或首关初始化交互 | **本步不涉及升级**：autosave/day commit 交互属 SAVEGAME_SERIALIZATION + DAY_TRANSITION 交叉，本步聚焦 GameInfo/Mutator 原生面与包表读取；维持既有 HANDED_OFF 判定。 | autosave/day 交互须运行时/专项。 |

**本步静态关闭的子问题**：GameInfo 原生面（普查/注册/生成点/关系字段）、Mutator 链（字段/AddMutator 脚本归属/事件脚本派发/POSTAL2 子类计数）、包表数据读取路径（T20-16/17 前置回收，operator<< 循环坐实）。
**本步不关闭的**：GUR-045（weekend mode 脚本行为）、GUR-050（autosave/day 交互）——均脚本/数据层/运行时。

### 5.2 与 T20-20 的边界

- **T20-20（Pawn 死亡掉落/销毁库存链，Top20 最后一项）**：本步坐实 GameInfo/Mutator 原生面与包表读取。T20-20 的 Pawn **死亡**掉落/库存销毁链（execDestroy/execSetOwner/Inventory 销毁/AInventory::StaticClass/APickup::StaticClass/APawn::StaticClass）本步未涉及——本步仅覆盖 GameInfo/Mutator/包表，不覆盖死亡掉落。**本步留的前置**：
  - Pawn 死亡触发（Died()）→ 库存散落链与 GameInfo（`BaseMutator`/`eventInitGame`）的衔接须 T20-20 专项。
  - Mutator `CheckReplacement`/`ReplaceWith`（`Mutator.uc:145/223`，actor 替换）与 Pawn 死亡掉落的交互（Mutator 可替换死亡掉落 actor）须 T20-20 展开。
  - 包表读取路径（本步坐实）为 T20-20 提供包加载基础（Inventory/Pickup 类经包加载实例化）。
- **本步不留的前置**：GameInfo 原生面/Mutator 链/包表读取路径已闭合，T20-20 可直接复用包加载链（ULinker::Serialize→CreateExport→Preload→EndLoad→ConditionalPostLoad）与 GameInfo 生成点结论。

---

## 6. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 19（分项和 2+3+4+5+5） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 5 有地址 / 5 唯一 / 0 重复 / 14 无地址 | ✅ |
| file/line 填实或说明 | 不许全空/假填 | 5 有地址行 DWARF 填实；14 无地址行 note 说明 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 19 = 19 | ✅ |
| GameInfo 普查 | 函数/类声明分开计数 | §1.1（函数 3 + 类 1 = 4，分开计数） | ✅ |
| GameInfo 注册表交叉 | 注册/未注册 | §1.2（3 行全 register_noop，未注册 0） | ✅ |
| GameInfo 生成点 | LoadMap 内构造/Spawn 链 | §1.3（SpawnActor 0x81dd01e → [LevelInfo+0x410]） | ✅ |
| LevelInfo 关系字段 | 字段偏移 | §1.3（ALevelInfo::Game@0x410；AGameInfo::BaseMutator@0x368/MutatorClass@0x35c） | ✅ |
| Mutator 链表字段 | 字段偏移 | §2.1（NextMutator@0x268/BaseMutator@0x368） | ✅ |
| AddMutator 归属 | 原生/脚本 | §2.2（纯脚本，无原生 exec） | ✅ |
| Mutator 事件派发抽样 | ModifyPlayer/CheckReplacement | §2.3（纯脚本链式调用，无原生 ProcessEvent） | ✅ |
| POSTAL2 Mutator 使用 | 脚本实扫计数 | §2.4（13 子类，分项和 1+7+4+1=13） | ✅ |
| 包表读取路径 | 表项结构+读取循环+CountBytes 区分+CreateExport 衔接 | §3（FObjectExport/Import 结构；operator<< 循环；CountBytes 区分；CreateExport/IndexToObject 衔接） | ✅ |
| T20-16 表读取错误更正 | 更正 | §3.1（表读取确在 ULinker::Serialize operator<< 循环） | ✅ |
| 附带修正真改 | diff 含被改文件 | §4（T20-17 五项；4 文件） | ✅ |
| 普查 28→24 | 口径更正+对账 | §4.1（函数声明 24=23+1；对账 24+5=29 注册表） | ✅ |
| register_noop 4 误述 | 更正 | §4.2（EndClimbLadder/FindPathTowardNearest/InLatentExecution/StopWaiting，非 Poll*） | ✅ |
| 抽样计数统一 | 一个数 | §4.3（9 = 6 exec + 3 真实现） | ✅ |
| 24 CSV +3 误写 +4 | 更正 | §4.4（line 209 +4→+3） | ✅ |
| 25 CSV operator<< 行 | address 改调用点+evidence 三档 | §4.5（0814fa60→0814fabc；符号表实锤） | ✅ |
| GUR-045/050 | 关闭/剩余清单 | §5.1（本步部分涉及/不涉及；脚本层须运行时） | ✅ |
| T20-20 边界 | 指出前置 | §5.2 | ✅ |
| 运行时未写成已验证 | 是 | weekend mode/autosave/`.usa`/脚本运行时均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 7. 运行时边界（必须写明，不得省略）

1. **运行时实际行为未验证**：GameInfo event（eventLogin/eventInitGame）/Mutator 事件运行时实际派发结果/对象身份未验证。
2. **weekend mode（GUR-045）/autosave-day 交互（GUR-050）未深入**：属脚本/数据层逻辑，本步聚焦原生面与包表读取。
3. **`.usa` 未碰**：未读/写/删存档文件；包文件实际 export/import 表内容未验证。
4. **Mutator 脚本链运行时行为未验证**：Mutator 事件链式调用（ModifyPlayer 等）静态坐实脚本归属，运行时实际链遍历/替换结果未验证。
5. **包表读取运行时序未验证**：ULinker::Serialize operator<< 循环静态坐实，运行时实际表项内容/对象构造结果未验证。
6. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 8. 结论

1. **GameInfo 原生面**：函数声明 3（GetNetworkNumber/ParseKillMessage/DeleteSave）+ 类声明 1 = 4（分开计数）；注册表 3 行全 register_noop（名字分发）；生成点 SpawnActor `0x81dd01e` → `[LevelInfo+0x410]`（ALevelInfo::Game@0x410）；关系字段 BaseMutator@0x368/MutatorClass@0x35c。
2. **Mutator 链**：NextMutator@0x268/BaseMutator@0x368；AddMutator 纯脚本（DynamicLoadObject+Spawn）；事件纯脚本链式调用（无原生 ProcessEvent）；POSTAL2 子类 13（1+7+4+1）。
3. **包表读取路径（T20-16/17 前置回收；第 21 步 T20-20 更正 import 偏移）**：**T20-16「表读取不在 ULinker::Serialize」错误更正**——表读取确在 ULinker::Serialize 内 CountBytes 之后经 operator<< 循环（export 读 ObjectName FName& stride 0x24；import 读 **SourceLinker@0x14 UObject& + ClassPackage@0/ClassName@4 FName&** stride 0x1c，第 21 步更正——非 XObject@0x10）；FObjectExport（36B）/FObjectImport（28B）结构 DWARF 实锤；CreateExport/IndexToObject 衔接（表读取先于对象构造）。
4. **附带修正（T20-17 遗留 5 项）**：普查 28→24 / register_noop 误述 / 抽样计数 9=6exec+3真实现 / 24 CSV +3 / 25 CSV operator<< address+evidence。
5. **GUR**：GUR-045/050 本步部分涉及/不涉及（脚本/数据层须运行时）；本步静态关闭 GameInfo 原生面/Mutator 链/包表读取路径。
6. **T20-20 前置**：Pawn 死亡掉落链与 GameInfo/Mutator 衔接、Mutator CheckReplacement 与死亡掉落交互须 T20-20 专项；本步包加载链可复用。

---

**提交信息：** `Add T20-19 GameInfo/Mutator: GameInfo native census (3 func decls + 1 class decl, registry 3 register_noop name-dispatch), GameInfo gen point SpawnActor 0x81dd01e -> [LevelInfo+0x410], Mutator chain (NextMutator@0x268/BaseMutator@0x368, AddMutator script-only, events script-chain no native ProcessEvent, 13 POSTAL2 subclasses), package table read path recovered (T20-16 error corrected: table read IS in ULinker::Serialize via operator<< loops after CountBytes, export ObjectName FName& stride 0x24 / import XObject UObject& stride 0x1c, FObjectExport/Import DWARF structs); fix T20-17 five items (census 28->24, register_noop misstatement, sampling count 9=6exec+3real, 24 CSV +3, 25 CSV operator<< addr+evidence); native/26_NATIVE_GAMEINFO_MUTATOR_CALLSITES.csv + native/NATIVE_GAMEINFO_MUTATOR_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
