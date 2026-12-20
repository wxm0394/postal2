# 第 16 步（T20-14）PostLoad 时序（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `7db0b35e`（第 15 步 T20-13 ClientTravel 与 URL 构造）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_POSTLOAD_REPORT.md` + `native/22_NATIVE_POSTLOAD_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/脚本运行时行为/控制流精确序）。**静态路径存在 ≠ 运行时实际派发已证。**

**CSV 对账（列语义写死）：** `native/22_NATIVE_POSTLOAD_CALLSITES.csv` 表头 1 行 + 数据行 **24 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**13 有地址全部唯一，0 重复，11 无地址行**（脚本行/汇总行/时序行/修正行无原生地址，已在 scope/note 说明）；`file`/`line` 列：**T20-14 首版生成时原生行 file/line 实际全空（与本报告首版声称不符）——2026-12-20 T20-15 附带修正以 DWARF `addr2line -f -C -e` 真填补实 13 个有地址行**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对，如 `Core/Src/UnObj.cpp:394`），脚本行依 `.uc` file:line 填充；scope 列分布：`binary_native_conditionalpostload` 5、`binary_native_conditionalpostload_callers` 3、`binary_native_postloadgame` 3、`binary_native_beginplay` 2、`binary_native_timing` 3、`script_postloadgame` 2、`script_beginplay` 1、`binary_native_fixup` 5；**分项和 5+3+3+2+3+2+1+5 = 24 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **ConditionalPostLoad 本体（`0x08150ec0`，size `0xaa`）完整坐实**：守卫 = `test [obj+0x1c],0x1000000`（ObjectFlags **bit24**）；clear → return（不 PostLoad）；置位 → `and 0xdeffffff`（清 bit24+bit29）→ `call [vptr+0x2c]` = **virtual PostLoad**（UObject vptr+`0x2c` = `0x0814fff0`）→ 后置检查 bit29（`test BYTE[0x1f],0x20`），clear → `Logf "%s failed to route PostLoad"`（fmt `0x8461fd8`）。base `UObject::PostLoad 0x0814fff0` 仅置 bit29（`or [ecx+0x1c],0x20000000`）。
2. **守卫位名称存疑（如实报告）**：DWARF `EObjectFlags` 枚举 bit24 = `RF_Destroyed`（16777216），但用作 PostLoad 守卫语义不符；**位值以反汇编为准（bit24=0x1000000），DWARF 枚举名与运行时位含义可能不一致（build 特化/枚举陈旧）**。bit24 守卫位的**设置点实扫断链**（全 ELF 无 `or [reg+0x1c],0x1000000` 直接指令，可能经 linker 标志计算间接置位）。
3. **ConditionalPostLoad 调用者（直接 call 全 ELF = 2 处）**：① `UClass::PostLoad 0x08127b10` 内 `0x8127b53`（对象 = `[Class+0x28]`）；② `UObject::EndLoad 0x08151b70` 内 `0x8151dec`（遍历数组逐对象）。**加载链**：LoadPackage/StaticLoadObject → Serialize → EndLoad → ConditionalPostLoad（每对象）→ virtual PostLoad。ConditionalPostLoad 非 virtual（nm T 符号，无 vtable 槽），仅直接 call。
4. **PostLoadGame 派发点（LoadMap 内 `0x81dca88`）**：guard `[ebp-0x48bc] != 0` → 遍历 `GLevel->Actors`（**无 actor 类型过滤，仅 null 检查**）→ `ProcessEvent(ENGINE_PostLoadGame 0x86371b4)`。guard 是**复用 local**（T20-01 NOT_VERIFIABLE）：写 0 @`0x81dc717`（fall-through）、写 1 @`0x81dcf3a`（经 `jne 0x81dcf20 @0x81db680`，`test [LevelInfo+0x36c]&4` 触发，`jmp 0x81dc728` 绕过写 0）。**guard 精确语义仍 NOT_VERIFIABLE（GUR-062 边界维持）**。PostLoadGame 后 → `ULevel::DetailChange`（Level vtable+`0xe4` = `0x081f5400`），arg = `[LevelInfo+0x36c]` bit4。
5. **BeginPlay 派发（LoadMap 内，4 顺序循环）**：PreBeginPlay（FName `0x86372fc` @`0x81dc37d`）/ BeginPlay（`0x8637300` @`0x81dc3e4`）/ PostBeginPlay（`0x86372f8` @`0x81dc530`）/ PostNetBeginPlay（`0x8637298` @`0x81dc5d5`），各遍历 `GLevel->Actors`，过滤 `[actor+0x242]&1`（skip if set）。
6. **BeginPlay vs PostLoadGame 控制流序：未完全定论（实扫后仍断链）**。地址序 BeginPlay（`0x81dc365`-`0x81dc62c`）在 PostLoadGame（`0x81dca88`）之前；但 `0x6709` 字节函数 + 复用 local + 多分支（guard=1 路径 `jmp 0x81dc728` 是否绕过 BeginPlay 区不确定）使静态控制流图不可 tractable。**实扫范围/方法/断链原因见 §2.3 与 CSV `binary_native_timing` 行。**
7. **脚本对照**：`event PostLoadGame()` 重写 **37 处**（Postal2Game 7 / BasePeople 7 / Engine 5 / Inventory 4 / GameTypes 4 / FPSGame 3 / EDStuff 3 / WorkshopSample 1 / MoreGame 1 / BaseFX 1 / AWPawns 1，分项和=37）；**`event PostLoad()` = 0 处**（PostLoad 是原生 virtual，无脚本 event）；`event BeginPlay` 1 处（Actor.uc 基类）、PreBeginPlay 12、PostBeginPlay 50。
8. **附带修正（真改文件）**：① SendPlayerTo 计数 **40→36 更正**（T20-13 误计，多计 4 处块注释 `/* */` 内非活跃行 AWGameSP.uc:62/64 + AWPGameInfo.uc:96/98；T20-01 36 正确）；② 21 号 CSV file/line 列补实（13 有地址行全部填充 DWARF 源）；③ TravelInfo 消费 `0x81dbf62` 地址序说明（无倒置，地址序与控制流序一致均在后段）；④ Pawn 存在时旧 PC 本体销毁点交代（实扫后仍断链，混在演员循环）；⑤ T20-13 §4.1/§4.2 行号说法实查一致（无更正需要）。

---

## 1. ConditionalPostLoad 本体与调用者（任务 1）

### 1.1 本体反汇编（`0x08150ec0`，size `0xaa`）

```
// UObject::ConditionalPostLoad(this=ebx=[esp+0x20])
ebx = [esp+0x20]                          // this (UObject*)
栈 guard 压 0x84611d0（计数 0x85a9dc0 / 数组 0x85a1dc0）

0x8150ee7: edx = [ebx+0x1c]               // ObjectFlags (UObject::ObjectFlags@0x1c DWARF)
0x8150eea: test edx, 0x1000000            // bit24
0x8150ef0: jne 0x8150f00                  // bit24 置位 -> 继续
           (bit24 clear -> return, 不 PostLoad)

0x8150f00: eax = [ebx]                    // vptr
0x8150f02: and edx, 0xdeffffff            // 清 bit24 + bit29 (~0xdeffffff = 0x21000000)
0x8150f08: [ebx+0x1c] = edx               // 写回 flags
0x8150f0b: [esp] = ebx
0x8150f0e: call [eax+0x2c]                // vtable[0x2c] = virtual PostLoad
           // UObject vtable symbol 0x08463c00, vptr=symbol+8=0x08463c08,
           // [vptr+0x2c] = 0x0814fff0 = UObject::PostLoad (virtual, 子类覆盖)

0x8150f11: test BYTE[ebx+0x1f], 0x20      // 0x1f=ObjectFlags 高字节, bit5=整体 bit29
0x8150f15: je 0x8150f30                   // bit29 未置位 -> 警告路径
           (bit29 置位 -> 正常 return)
0x8150f30: GetFullName + Logf             // fmt 0x8461fd8 = "%s failed to route PostLoad"
0x8150f59: jmp 0x8150f17 (return)
```

**语义**：`if (ObjectFlags & bit24) { ObjectFlags &= ~(bit24|bit29); virtual PostLoad(); if (!(ObjectFlags & bit29)) LogWarning("failed to route PostLoad"); }`

**base `UObject::PostLoad 0x0814fff0`**（size `0x22`）：仅 `or [ecx+0x1c], 0x20000000`（置 bit29）后 `ret`。bit29 = "PostLoad 已路由"指示位；子类 PostLoad 若未置位 bit29 → ConditionalPostLoad 警告。子类覆盖实例（nm 实锤 20+）：`UStaticMesh::PostLoad 0x082a89e0`、`USkeletalMesh::PostLoad 0x0828d3c0`、`UTerrainInfo::PostLoad 0x082d41b0`、`UIceTexture::PostLoad 0x08334290`、`UWaveTexture/UWaterTexture/UFireTexture/...` 等。

### 1.2 守卫位名称存疑（如实报告）

| 项 | 值 | 证据 |
|---|---|---|
| 守卫指令 | `test edx, 0x1000000`（bit24） | `0x8150eea` 反汇编实锤 |
| DWARF `EObjectFlags` bit24 | `RF_Destroyed` = 16777216 = `0x1000000` | DWARF 枚举实锤 |
| 语义矛盾 | `RF_Destroyed`（已销毁）用作 PostLoad 守卫**语义不符** | 推理 |
| **结论** | **位值以反汇编为准（bit24=0x1000000）；DWARF 枚举名与运行时位含义可能不一致（build 特化/枚举陈旧/字段复用），名称存疑** | 反汇编推断 |

**bit29**（`0x20000000`）：DWARF = `RF_ErrorShutdown`，但运行时由 `UObject::PostLoad` 置位作"已路由"指示——同样名称与语义不符，进一步支持"DWARF 枚举名陈旧/不一致"判断。

### 1.3 调用者实扫（直接 call 全 ELF = 2 处）

**排除口径**：ConditionalPostLoad 非 virtual（nm `T` 符号，无 vtable 槽位），故**无 vtable 有效调用者**，仅直接 `call`。全 ELF `objdump -d | grep 'call.*8150ec0'` = 2 处（排除函数内自跳转/栈 guard 指令）。

| # | 调用者 | callsite | 对象 | 上下文 |
|---|---|---|---|---|
| 1 | `UClass::PostLoad 0x08127b10` | `0x8127b53` | `[Class+0x28]` | 先 `call UStruct::PostLoad 0x8127070`（`[Class+0x4a0]` 非空时），再对 `[Class+0x28]`（Class->Default? 字段名未定）调 ConditionalPostLoad |
| 2 | `UObject::EndLoad 0x08151b70` | `0x8151dec` | 遍历数组 `[esp+0x24]` | EndLoad 后序列化钩子：循环 `esi=0..[esp+0x28]-1`，每项 `call ConditionalPostLoad` |

**加载链（对象构造→序列化→PostLoad）**：
```
LoadPackage / StaticLoadObject
  → 对象构造（StaticConstructObject，T20-04：正文无 direct PostLoad）
  → Serialize（FArchive 反序列化，设置 NeedPostLoad 类标志）
  → UObject::EndLoad 0x08151b70（后序列化钩子）
      → 循环数组逐对象 call ConditionalPostLoad 0x8151dec
          → guard bit24 → virtual PostLoad
```

**与 LoadPackage/CreateExport/Preload 的衔接**：EndLoad 由加载流程调用（StaticLoadObject 内）；CreateExport/Preload 阶段设置 NeedPostLoad 类标志（即 bit24 守卫位的来源）。**bit24 守卫位设置点实扫断链**：全 ELF `objdump -d | grep -E 'or.*DWORD PTR \[e.xx\+0x1c\],0x1000000'` = **0 处**；可能经 linker 标志计算掩码间接置位（如 `flags |= computed_mask`），未定位。**实扫范围**：全 ELF objdump 反汇编 + grep `or/test/and` 与 `0x1000000` on `+0x1c`；**方法**：精确指令模式匹配；**断链**：无直接置位指令，间接置位路径未追溯（linker 内部标志计算体量大）。

---

## 2. PostLoadGame 派发与相对时序（任务 2）

### 2.1 PostLoadGame 派发点完整上下文（LoadMap 内 `0x81dca88`）

```
// LoadMap 0x081d6b60 内
0x81dca88: ecx = [ebp-0x48bc]             // guard（复用 local）
0x81dca9e: test ecx, ecx
0x81dcaa0: je 0x81dcbc4                   // guard==0 -> 跳过 PostLoadGame
0x81dcaa6: ebx = [eax+0x110]              // eax=[ebp+0x8]=UGameEngine this; GLevel (ULevel*)
0x81dcaac: edx = [ebx+0x30]               // GLevel->Actors.Count (ULevelBase::Actors@0x2c Data, +0x30 Count)
           (edx<=0 -> jle 0x81dcb0b 跳过循环)
0x81dcab7: eax = [ebx+0x2c]               // Actors.Data
0x81dcaba: edi = [eax+esi*4]              // actor = Actors.Data[i]
0x81dcabd: test edi, edi; je skip         // null 检查（唯一过滤，无类型过滤）
0x81dcac1: eax = [edi]                    // actor vptr
0x81dcac3: ebx = [eax+0x14]               // actor vtable+0x14 = ProcessEvent
0x81dcac6: eax = [0x86371b4]              // ENGINE_PostLoadGame FName (nm B 符号实锤)
0x81dcada: call FindFunctionChecked(actor, FName, 0)
0x81dcaf6: call ebx (ProcessEvent)        // ProcessEvent(actor, Func, 0, 0) -> 派发 PostLoadGame
0x81dcb01: esi++; loop (cmp [ebx+0x30],esi; jg 0x81dcab7)
```

**关键点**：PostLoadGame 派发遍历 `GLevel->Actors` **全部 actor**，**无 actor 类型过滤**（仅 null 检查）——与 BeginPlay 的 `[actor+0x242]&1` 过滤不同。每个 actor 经 `FindFunctionChecked(ENGINE_PostLoadGame)` + `ProcessEvent` 派发（无该 event 的类 FindFunctionChecked 返回空，ProcessEvent 空 Func 行为待考，未验证）。

**PostLoadGame 后 → DetailChange**（`0x81dcb0b`）：
```
0x81dcb0b: edi = [ebp-0x48c8]             // ALevelInfo*
0x81dcb13: edx = BYTE[edi+0x36c]; shr dl,4; and edx,1   // [LevelInfo+0x36c] bit4
0x81dcb27: call [ecx+0xe4]                // Level vtable+0xe4 = ULevel::DetailChange 0x081f5400 (T20-01 实锤)
```
与 T20-01 一致（PostLoadGame 后统一调 DetailChange，**不是** engine vtable）。

### 2.2 guard `[ebp-0x48bc]` 来源追溯

**复用 local**（T20-01 已标 NOT_VERIFIABLE；GUR-062 边界维持）。写点枚举（全 LoadMap）：

| 地址 | 写值 | 上下文 |
|---|---|---|
| `0x81d6e3b` | 0 | 初始化 |
| `0x81d6edc` | `[eax+0x10]` | Pending linker outer（A 路径） |
| `0x81db185` | edi | — |
| `0x81db23b` | eax | — |
| `0x81db978` | eax | — |
| `0x81dba40` | ebx | — |
| **`0x81dc717`** | **0** | fall-through（旧关卡演员处理循环后） |
| **`0x81dcf3a`** | **1** | 经 `jne 0x81dcf20 @0x81db680`（`test [LevelInfo+0x36c]&4`）进入；`GetLevelInfo` 后 `fld [LevelInfo+0x2c4] fstp [GLevel+0xd0]`；然后 `jmp 0x81dc728`（绕过写 0） |

**派发点 `0x81dca88` 读 guard**：
- **guard=1 路径**：`0x81db680`（`test BYTE[LevelInfo+0x36c],0x4`，bit2 置位）→ `jne 0x81dcf20` → `0x81dcf3a` 写 1 → `jmp 0x81dc728`。
- **guard=0 路径**：fall-through `0x81dc717` 写 0 → `0x81dc728`。

**`ALevelInfo+0x36c`**：位于 `SelectedGroups@0x360` 与 `CameraLocationDynamic@0x370` 之间的未命名字段（DWARF 无命名成员）；bit2 判定（guard=1 触发）、bit4 判定（DetailChange arg）。**字段名未定，语义未验证。**

**结论**：guard 精确语义（local 名 + 何时为 1）**仍 NOT_VERIFIABLE**（T20-01 GUR-062 边界维持）；本步坐实 guard=1 由 `[LevelInfo+0x36c]` bit2 触发、guard=0 为 fall-through，但**为何 bit2 置位时 guard=1、其业务语义未验证**。

### 2.3 BeginPlay 派发（LoadMap 内，4 顺序循环）

```
// 4 个顺序循环，各遍历 GLevel->Actors，过滤 test BYTE[esi+0x242],0x1 (skip if set)
Loop1 PreBeginPlay:   FName 0x86372fc @0x81dc37d; ProcessEvent call @0x81dc3ad
Loop2 BeginPlay:      FName 0x8637300 @0x81dc3e4; ProcessEvent call @0x81dc414
Loop3 PostBeginPlay:  FName 0x86372f8 @0x81dc530; ProcessEvent call @0x81dc56x
Loop4 PostNetBeginPlay: FName 0x8637298 @0x81dc5d5; ProcessEvent call @0x81dc605
```

4 个 FName 均 nm `B` 符号实锤（`ENGINE_PreBeginPlay/BeginPlay/PostBeginPlay/PostNetBeginPlay`）。过滤位 `[actor+0x242]` bit0：AActor+`0x242` 为 `NetUpdateFrequency@0x23c` 与 `MessageClass@0x244` 之间未命名字段（疑 `bStatic`/`bPendingDelete` 类标志，**名称未定**）。

### 2.4 全时序图（两路）与地址倒置交代

**本地旅行路（地址序，LoadMap 内）**：

| 序 | 阶段 | 地址 | 说明 |
|---|---|---|---|
| ① | Viewports 循环（旧 PC/Pawn 销毁） | `0x81d6fb7` | T20-13 坐实：清 PC->Player/Viewport->Actor，DestroyActor(旧 Pawn 或旧 PC) |
| ② | Entr 分支 SpawnPlayActor（新 PC/Pawn 生成） | `0x81db028` | T20-13 坐实：appStricmp "Entr" 匹配后 |
| ③ | BeginPlay 4 循环 | `0x81dc365`–`0x81dc62c` | Pre/Begin/Post/PostNet，过滤 `[actor+0x242]&1` |
| ④ | 旧关卡演员处理循环 | `0x81dc68b`–`0x81dc70b` | guard=0 写点 `0x81dc717` 在此后 |
| ⑤ | PostLoadGame 派发（guard） | `0x81dca88` | guard≠0 才派发 |
| ⑥ | 旧关卡演员销毁循环 | `0x81dcd7c` | DestroyActor 按标志位 |
| ⑦ | TravelInfo 消费清空 | `0x81dbf62` | 迭代 GLevel+0xe0 析构 FString |

**?load= 存档路**：不经 SpawnPlayActor（②），经 SpawnViewActor（vtable+`0xbc` `0x81dbaa9`，T20-08/T20-13 坐实）；PostLoad/PostLoadGame/BeginPlay 派发点与本地路**共享**（均在 LoadMap 内，guard 决定 PostLoadGame 是否派发）。

**地址倒置交代**：
- **⑥ 旧关卡演员销毁循环 `0x81dcd7c` 地址在 ⑤ PostLoadGame `0x81dca88` 之后**——但 T20-13 已证 ① Viewports 循环（旧 PC/Pawn 销毁）**先于** ② SpawnPlayActor（跳转实扫无回跳，T20-13 §2.3）。⑥ 是**其他旧演员**（非 PC/Pawn）的销毁，地址在后但控制流序需结合 guard 路径。
- **⑦ TravelInfo 消费 `0x81dbf62` 地址在 ②③④⑤⑥ 之后**——地址序与控制流序一致（均在 LoadMap 后段），**无倒置**；T20-13「消费后清空」表述正确。
- **③ BeginPlay 与 ⑤ PostLoadGame 控制流序：未完全定论（实扫后仍断链）**：
  - **实扫范围**：LoadMap 全函数 `0x81d6b60`–`0x81dd269`（size `0x6709`）跳转图 + `[ebp-0x48bc]` 写点枚举。
  - **方法**：objdump 全反汇编 + grep 跳转目标 + 写点追溯。
  - **断链原因**：`0x6709` 字节函数 + 复用 local（`[ebp-0x48bc]` 8+ 写点）+ 多分支（guard=1 路径 `0x81dcf20` 经 `jmp 0x81dc728` 是否绕过 BeginPlay 区 `0x81dc365`–`0x81dc62c` 不确定——`0x81dc728 > 0x81dc62c`，故 guard=1 路径**可能跳过 BeginPlay**；但 guard=0 路径 fall-through 经过 BeginPlay 区）使 BeginPlay 与 PostLoadGame 的精确控制流序（先后/互斥/条件）不能仅凭静态地址定论。
  - **结论**：**地址序 BeginPlay 在前（`0x81dc365` < `0x81dca88`）；控制流序未完全定论，须动态追踪**。已坐实的子序：① 旧销毁先于 ② 新生成（T20-13）；⑤ PostLoadGame 在 ④ 之后（地址序 + guard=0 fall-through 路径）；⑦ TravelInfo 消费在最后（地址序 + 控制流一致）。

**完整旅行时序（跨 Tick/Browse/LoadMap，含 PostLoad/PostLoadGame）**：
```
Tick (S1/S2):
  ExportTravel(Pawn + Inventory 含 GameState → TMap)     // T20-10
  → Browse(TravelInfo=TMap)                              // T20-10
Browse:
  MatchViewportsToActors (新关卡 Viewport↔Actor 匹配)    // 0x81d3658
  → LoadMap(TravelInfo)
LoadMap:
  ① Viewports 循环: 旧 PC/Pawn 销毁                       // 0x81d6fb7 (T20-13)
  ② 关卡加载 (StaticLoadObject → Serialize → EndLoad → ConditionalPostLoad → virtual PostLoad)  // §1.3
  ③ Entr 分支: SpawnPlayActor(新 PC/Pawn) 或 ?load= SpawnViewActor  // 0x81db028 / 0x81dbaa9 (T20-13)
  ④ BeginPlay 4 循环 (Pre/Begin/Post/PostNet)             // 0x81dc365-0x81dc62c
  ⑤ PostLoadGame 派发 (guard [ebp-0x48bc])                // 0x81dca88
     → DetailChange (Level vtable+0xe4)                   // 0x81dcb27
  ⑥ 旧关卡演员销毁循环                                     // 0x81dcd7c
  ⑦ TravelInfo 消费清空                                    // 0x81dbf62
  // ④⑤ 控制流序未完全定论（§2.4 断链说明）
```

**注**：② 关卡加载（含 ConditionalPostLoad/PostLoad）在 ① 旧销毁之后、③ 新 PC 生成之前/之中（StaticLoadObject 加载新关卡包时触发每对象 PostLoad）；ConditionalPostLoad 链与 LoadMap 的精确交织点（StaticLoadObject 在 LoadMap 内何处调用）未单独定位（LoadMap 内多次 StaticLoadObject/GetPackageLinker，T20-01 §A 路径已述 Pending 约束加载），**PostLoad 相对 BeginPlay/PostLoadGame 的精确序须运行时**。

---

## 3. 脚本侧对照（任务 3）

### 3.1 PostLoadGame / PostLoad / BeginPlay 声明与重写计数

| event | 活跃重写数 | 分布 | 说明 |
|---|---|---|---|
| `event PostLoadGame()` | **37** | Postal2Game 7 / BasePeople 7 / Engine 5 / Inventory 4 / GameTypes 4 / FPSGame 3 / EDStuff 3 / WorkshopSample 1 / MoreGame 1 / BaseFX 1 / AWPawns 1（分项和=37） | 基类声明 `Engine/Classes/Actor.uc:1260` |
| `event PostLoad()` | **0** | — | **PostLoad 是原生 virtual（`UObject::PostLoad` vtable[0x2c]），无脚本 event**；脚本侧只有 PostLoadGame event |
| `event BeginPlay()` | 1 | Engine 1（Actor.uc 基类） | 子类多覆盖 PostBeginPlay 而非 BeginPlay |
| `event PreBeginPlay()` | 12 | — | — |
| `event PostBeginPlay()` | 50 | — | 脚本侧重写以 PostBeginPlay 为主 |

### 3.2 关键类 PostLoadGame 逐条 file:line

| 类 | file:line | 体要 |
|---|---|---|
| AActor（基类） | `Engine/Classes/Actor.uc:1260` | SaveAnim 非空则 `PlayAnimAt(SaveAnim,SaveRate,,SaveFrame)` 重启动画 |
| P2GameInfoSingle | `Postal2Game/Classes/P2GameInfoSingle.uc:1174` | Super + `RestoreDayAndErrands` + `PrepIniStartVals` + `GetPlayer().SetPause(false)` |
| GameState | `Postal2Game/Classes/GameState.uc:730` | Super + `bMultiSegment = true` |
| P2Player | `Postal2Game/Classes/P2Player.uc:1296` | Super + ... |
| P2Weapon | `Postal2Game/Classes/P2Weapon.uc:2986` | Super + ... |
| P2MoCapPawn | `Postal2Game/Classes/P2MoCapPawn.uc:880` | Super + ... |
| P2DualWieldWeapon | `Postal2Game/Classes/P2DualWieldWeapon.uc:242` | Super + ... |
| AnimalPawn | `Postal2Game/Classes/AnimalPawn.uc:121` | （log 注释 + 动画保存） |
| PlayerController | `Engine/Classes/PlayerController.uc:423` | — |
| Inventory 4 类 | `Inventory/Classes/CopClothesInv.uc:44`、`NPCUrethraWeapon.uc:54`、`ShotGunWeapon.uc:217`、`UrethraWeapon.uc:147` | — |

**P2Pawn 本体无 PostLoadGame**（Pawn 子类 AnimalPawn/P2MoCapPawn 有）；GameInfo 链 P2GameInfoSingle 有。

### 3.3 脚本事件与原生派发点对应

| 原生派发点（LoadMap 内） | FName | 脚本 event | 对应 |
|---|---|---|---|
| `0x81dc37d` PreBeginPlay | `0x86372fc` | `event PreBeginPlay()`（12 处） | ✅ |
| `0x81dc3e4` BeginPlay | `0x8637300` | `event BeginPlay()`（1 处基类） | ✅ |
| `0x81dc530` PostBeginPlay | `0x86372f8` | `event PostBeginPlay()`（50 处） | ✅ |
| `0x81dc5d5` PostNetBeginPlay | `0x8637298` | `event PostNetBeginPlay()`（脚本侧未见独立 event，疑原生专用） | 部分 |
| `0x81dca88` PostLoadGame | `0x86371b4` | `event PostLoadGame()`（37 处） | ✅ |
| ConditionalPostLoad → virtual PostLoad | （vtable[0x2c]，非 FName 派发） | **无脚本 event PostLoad**（原生 virtual） | 原生专属 |

**PostLoadGame guard 与脚本 `bLoadedSavedGame`**：`P2GameInfoSingle.uc:180` `var bool bLoadedSavedGame`（"True if loaded a saved game (useful before PostLoadGame() is called)"）——脚本侧注释暗示 PostLoadGame 在存档加载后有特殊语义，与 guard `[ebp-0x48bc]`（?load= 路径相关？）可能相关，但**关联未验证**（guard local 名 NOT_VERIFIABLE）。

---

## 4. 附带修正（任务 4，同一推送，真改文件）

### 4.1 SendPlayerTo 计数更正 40→36（T20-13 遗留，本步真改）

**T20-13 §3.2 记** SendPlayerTo 本步实扫 40 vs T20-01 36，标"口径差异"。**本步块注释感知重数 = 36，T20-01 正确，T20-13 40 误计。**

**多计的 4 处（均在 `/* */` 块注释内，非活跃）**：
- `GameTypes/Classes/AWGameSP.uc:62`（`SendPlayerTo(player, SundayURL)`，在 `/*` L50 – `*/` L74 块内）
- `GameTypes/Classes/AWGameSP.uc:64`（`SendPlayerTo(player, StartNextDayURL)`，同块内）
- `GameTypes/Classes/AWPGameInfo.uc:96`（`SendPlayerTo(player, SundayURL)`，在 `/*` L84 起的块内）
- `GameTypes/Classes/AWPGameInfo.uc:98`（`SendPlayerTo(player, StartNextDayURL)`，同块内）

**另排除 2 处 Log 字符串**（非调用）：`Postal2Game/Classes/P2GameInfoSingle.uc:2459/2505`（`Log(self@"SendPlayerTo(): ...")`）。

**更正后计数**：SendPlayerTo 活跃 = **36**（Postal2Game 23 / Shell 8 / GameTypes 2 / MoreGame 1 / AWShell 1 / PostalArcade 1，分项和=36），与 T20-01 一致。**T20-13 报告已真改**（§0.8/§3.2 表/§5 验收/§6 边界/§7 结论共 5 处 40→36）。ClientTravel 22 / SendPlayerEx 5 维持（T20-01/T20-13 一致）。

### 4.2 21 号 CSV file/line 列补实（本步真改）

T20-13 21 号 CSV `file`/`line` 列原全空。**本步以 DWARF `addr2line -f -C -e` 补实 13 个有地址行**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对）：

| address | file | line |
|---|---|---|
| `0827e5c0` execClientTravel | Engine/Src/UnScript.cpp | 156 |
| `0827e61e` 拆箱 call | Core/Inc/UnScript.h | 132 |
| `0827e6f3` ProcessEvent | Engine/Inc/EngineClasses.h | 3899 |
| `0827e737` SetClientTravel call | Engine/Src/UnScript.cpp | 170 |
| `081d63c7` SetClientTravel 写 | Engine/Src/UnGame.cpp | 2561 |
| `0811231f` 注册 callsite | Engine/Inc/EngineClasses.h | 6239 |
| `081dd605` Tick FURL ctor | Engine/Src/UnGame.cpp | 2717 |
| `081d6fb7` Viewports 循环 | Engine/Src/UnGame.cpp | 1524 |
| `081d7006` DestroyActor(Pawn) | Engine/Src/UnGame.cpp | 1529 |
| `081d7023` DestroyActor(PC) | Engine/Src/UnGame.cpp | 1530 |
| `081dcd7c` 旧关卡演员循环 | Engine/Src/UnGame.cpp | 2088 |
| `081bec00` PostScriptDestroyed | Engine/Src/UnController.cpp | 1638 |
| `081f0b5c` DestroyActor PostScriptDestroyed | Engine/Src/UnLevAct.cpp | 341 |

21 号 CSV 仍 26 数据行、13 有地址/13 唯一、分项和=26（行数不变，file/line 列填充）。

### 4.3 TravelInfo 消费 `0x81dbf62` 地址倒置交代（T20-13 时序表）

T20-13 §2.3 时序表列 TravelInfo 消费 `0x81dbf62`。**地址序说明**：`0x81dbf62`（TravelInfo 消费清空）地址在 Viewports 循环 `0x81d6fb7`、SpawnPlayActor `0x81db028`、BeginPlay `0x81dc365`、PostLoadGame `0x81dca88`、旧关卡演员循环 `0x81dcd7c` **之后**——地址序与控制流序**一致**（均在 LoadMap 后段），**无倒置**。T20-13「消费后清空」表述正确；本步补地址序说明（见 §2.4 表 ⑦ 与倒置交代）。

### 4.4 Pawn 存在时旧 PC 本体销毁点交代（T20-13）

T20-13 §2.1：Viewports 循环 Pawn 存在 → `DestroyActor(旧 Pawn)` @`0x81d7006`；Pawn 空 → `DestroyActor(旧 PC)` @`0x81d7023`。**Pawn 存在时旧 PC 本体（APlayerController actor）不在此销毁**——Viewports 循环仅清 `PC->Player`/`Viewport->Actor` 并 DestroyActor(Pawn)。

**旧 PC 本体销毁点（实扫后仍断链）**：
- **实扫范围**：LoadMap Viewports 循环 `0x81d6fb7`–`0x81d7035` + 旧关卡演员循环 `0x81dcd7c`–`0x81dceb4`。
- **方法**：objdump + DestroyActor（vptr+`0xac`）调用点枚举（LoadMap 内 4 处：`0x81d7006`/`0x81d7023`/`0x81dce8f`/`0x81dceb4`）。
- **断链**：Pawn 存在时旧 PC 本体（非 Pawn）的精确销毁点**未单独定位**——旧 PC 若作为 actor 在 `GLevel->Actors` 中，其销毁混在旧关卡演员循环 `0x81dcd7c`（按标志位 `[actor+0x29]&0x10` / `[actor+0x28]&0x5` DestroyActor），**未单独指令级坐实旧 PC 本体走哪条**；也可能经延迟 GC（T20-06 ConditionalDestroy 链）。**实扫后仍断链，须运行时。**

### 4.5 T20-13 §4.1/§4.2 行号说法实查

- **§4.1**（19 号 CSV 行 38 var travel）：本步实查 19 号 CSV，var travel 相关行 = 行 31（计数对账）/行 32（分布）/行 38（fixup）；T20-13 §4.1 称「行 38」修正——**与实查一致，无需更正**。
- **§4.2**（T20-08 报告行 342/374/388/400 GUR-061）：本步实查 T20-08 报告，这 4 行已在 T20-13 修正为降级表述——**行号说法一致，无需更正**。

**结论**：T20-13 §4.1/§4.2 行号说法与文件实际一致，**无更正需要**（如实报告，不虚增修正）。

### 4.6 附带修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/22_NATIVE_POSTLOAD_CALLSITES.csv` | 新增，24 数据行 + 1 表头 | +25 |
| `native/NATIVE_POSTLOAD_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/21_NATIVE_CLIENTTRAVEL_CALLSITES.csv` | file/line 列补实（13 有地址行） | ±13 行内容填充（行数不变，仍 26 数据行） |
| `native/NATIVE_CLIENTTRAVEL_REPORT.md` | SendPlayerTo 计数 40→36 更正（5 处） | ±5 行内容替换（行数不变） |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：21 CSV 仍 26 数据行（file/line 填充非增删）；T20-13 报告行数不变（5 处内容替换）；22 CSV 新增 25 行。

---

## 5. 未决收尾（任务 5）

### 5.1 GUR-004 / 032 / 058 / 071 / 085 逐条

| GUR | 定义（据 06 CSV / 04 CSV） | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-004** | PostLoad 链（ConditionalPostLoad → virtual PostLoad）触发与顺序 | **静态部分坐实**：ConditionalPostLoad 本体（guard bit24 → 清位 → virtual PostLoad → bit29 后置检查）+ 2 调用者（UClass::PostLoad / UObject::EndLoad）+ 加载链（Serialize→EndLoad→ConditionalPostLoad）坐实。**但**：bit24 守卫位设置点断链；PostLoad 相对 BeginPlay/PostLoadGame 精确序断链（§2.4）。 | PostLoad 运行时实际触发对象集/顺序；bit24 设置点；与 BeginPlay/PostLoadGame 交织序。 |
| **GUR-032** | PostLoadGame 派发条件与 guard 语义 | **静态缩小**：派发点 `0x81dca88` + guard `[ebp-0x48bc]`（复用 local）+ guard=1 由 `[LevelInfo+0x36c]` bit2 触发坐实。**但** guard local 名/业务语义仍 NOT_VERIFIABLE（GUR-062 边界维持）。 | guard 业务语义（为何 bit2 → guard=1）；运行时 guard 实际取值。 |
| **GUR-058** | BeginPlay/PostLoadGame/Travel 回调相对时序 | **静态缩小**：4 派发点 + PostLoadGame 派发点 + 各 guard/过滤坐实；地址序给出。**但** BeginPlay vs PostLoadGame 控制流序断链（§2.4，复用 local + 多分支）。 | 运行时精确时序（先后/互斥/条件）。 |
| **GUR-071** | （T20-01 记 runtime-only PRESERVED） | **本步不涉及升级**：维持 runtime-only PRESERVED。本步未提供运行时证据。 | 全部（运行时）。 |
| **GUR-085** | （06 CSV 关联 T20-14） | **本步部分涉及**：PostLoad 链坐实缩小范围；但完整关闭须 bit24 设置点 + 精确时序（均断链/运行时）。 | bit24 设置点；运行时序。 |

**本步能静态关闭的子问题**：ConditionalPostLoad 本体语义（guard/动作/后置检查）、2 调用者、加载链骨架、PostLoadGame 派发点上下文、BeginPlay 4 循环结构、脚本 PostLoadGame 37 处计数。
**本步缩小范围但仍未闭的**：GUR-004（bit24 设置点断链 + 时序断链）、GUR-032（guard 语义 NOT_VERIFIABLE）、GUR-058（BeginPlay vs PostLoadGame 序断链）、GUR-085（部分）。
**本步不涉及的**：GUR-071（维持 runtime-only）。

### 5.2 与 T20-15 / T20-16 的边界

- **T20-15（引擎级序列化）**：本步坐实 ConditionalPostLoad 在**加载链末端**（Serialize→EndLoad→ConditionalPostLoad→virtual PostLoad）的位置，以及 `UClass::PostLoad` 对 `[Class+0x28]` 的递归。**T20-15 的前置**：Serialize 本体（FArchive 反序列化如何设置 bit24 守卫位 / NeedPostLoad 类标志）、`UClass::PostLoad` 中 `[Class+0x28]` 字段身份、linker 标志计算（bit24 设置点断链处）须 T20-15 展开引擎级序列化。本步留的前置：**bit24 守卫位设置点**（linker/Serialize 内）是 T20-15 的直接切入点。
- **T20-16（FName 表）**：本步用到的 FName（`ENGINE_PostLoadGame 0x86371b4`、`ENGINE_PreBeginPlay/BeginPlay/PostBeginPlay/PostNetBeginPlay 0x86372fc/300/2f8/298`、`ENGINE_PreClientTravel 0x86372a8`）均为 nm `B` 符号（FName 全局），其**分配/比较/哈希**机制未涉及。**T20-16 的前置**：FName 表结构、`FindFunctionChecked` 内 FName 解析、FName 比较（appStrcmp 类）须 T20-16 展开。本步留的前置：FindFunctionChecked（`0x81571e0`）内 FName→UFunction 解析是 T20-16 切入点。
- **本步不留的前置**：ConditionalPostLoad 本体/调用者/加载链骨架、PostLoadGame/BeginPlay 派发点、脚本 PostLoadGame 计数已闭合，T20-15/T20-16 可直接复用本步加载链与派发点结论。

---

## 6. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 24（分项和 5+3+3+2+3+2+1+5） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 13 有地址 / 13 唯一 / 0 重复 / 11 无地址 | ✅ |
| file/line 脚本行填实 | 不许全空 | 原生行 DWARF 填充、脚本行 .uc 填充 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 24 = 24 | ✅ |
| ConditionalPostLoad 本体 | 守卫/vtable/递归/置位 | §1.1（guard bit24、清 bit24+29、vtable[0x2c]=PostLoad、bit29 后置检查） | ✅ |
| 守卫位名称 | 坐实或存疑说明 | §1.2（bit24=0x1000000 反汇编为准；DWARF RF_Destroyed 语义不符，名称存疑如实报告） | ✅ |
| 全部调用者实扫 | 直接+vtable+排除口径 | §1.3（直接 call 2 处；非 virtual 无 vtable 调用者；排除口径写明） | ✅ |
| 构造→序列化→PostLoad 链 | 完整链 | §1.3（StaticLoadObject→Serialize→EndLoad→ConditionalPostLoad→PostLoad） | ✅ |
| bit24 设置点 | 坐实或断链+过程 | §1.3（**实扫后仍断链**：全 ELF 无 or 0x1000000 on +0x1c；范围/方法/原因写明） | ✅ |
| PostLoadGame guard 来源 | 追溯或 NOT_VERIFIABLE | §2.2（复用 local 写点枚举；guard=1 由 [LevelInfo+0x36c] bit2；语义仍 NOT_VERIFIABLE） | ✅ |
| 扫 actors 过滤条件 | 写明 | §2.1（PostLoadGame 无类型过滤仅 null；BeginPlay 过滤 [actor+0x242]&1） | ✅ |
| 与 DetailChange 顺序 | 写明 | §2.1（PostLoadGame 后 → DetailChange vtable+0xe4，arg=[LevelInfo+0x36c] bit4） | ✅ |
| 全时序图两路 | 指令级+地址倒置交代 | §2.4（本地/?load= 两路；①②⑦ 倒置交代；③⑤ 序断链说明） | ✅ |
| BeginPlay/PostLoadGame 序 | 坐实或断链+过程 | §2.4（**实扫后仍断链**：地址序 BeginPlay 在前；控制流序未定论；范围/方法/原因写明） | ✅ |
| 脚本 PostLoad/PostLoadGame/BeginPlay 计数 | 分布+分项和 | §3.1（PostLoadGame 37 分项和=37；PostLoad 0；BeginPlay 1/Pre 12/Post 50） | ✅ |
| 关键类逐条 file:line | GameInfo/P2Pawn/GameState/Inventory | §3.2（逐条 file:line） | ✅ |
| 脚本↔原生派发对应 | 对应表 | §3.3（5 派发点对应表） | ✅ |
| 附带修正真改 | diff 含被改文件 | §4（SendPlayerTo 40→36、21 CSV file/line 补实、TravelInfo/旧 PC/行号交代；4 文件） | ✅ |
| SendPlayerTo 计数对账 | 差 4 逐条列或更正 | §4.1（**更正 40→36**；差 4 = AWGameSP:62/64 + AWPGameInfo:96/98 块注释，逐条列） | ✅ |
| GUR-004/032/058/071/085 | 逐条清单 | §5.1（关闭/缩小/不涉及清单，与正文表对齐） | ✅ |
| T20-15/T20-16 边界 | 指出前置 | §5.2 | ✅ |
| 运行时未写成已验证 | 是 | 派发结果/对象身份/`.usa`/控制流序均标未验证/断链 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 7. 运行时边界（必须写明，不得省略）

1. **运行时实际派发结果未验证**：本步坐实静态派发链/调用点，**未验证**运行时哪些对象被实际 PostLoad、PostLoadGame/BeginPlay 实际派发顺序与对象集。
2. **bit24 守卫位设置点断链**：全 ELF 无直接置位指令，linker/Serialize 内间接置位路径未追溯（§1.3）。
3. **BeginPlay vs PostLoadGame 控制流序断链**：`0x6709` 字节函数 + 复用 local + 多分支使静态控制流图不可 tractable（§2.4）；须动态追踪。
4. **PostLoad 相对 BeginPlay/PostLoadGame 精确序未定论**：ConditionalPostLoad 在 StaticLoadObject（关卡加载）内触发，与 BeginPlay/PostLoadGame 的交织序须运行时（§2.4 注）。
5. **guard `[ebp-0x48bc]` 语义 NOT_VERIFIABLE**：local 名与业务语义（GUR-062 边界维持）；`[LevelInfo+0x36c]` bit2/bit4 字段名未定。
6. **`.usa` 未碰**：未读/写/删存档文件；UFunction 实际绑定、存档加载运行时行为未验证。
7. **脚本侧计数为静态实扫**（块注释 `/* */` 感知）：PostLoadGame 37 / BeginPlay 1 / PreBeginPlay 12 / PostBeginPlay 50；运行时行为未验证。
8. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 8. 结论

1. **ConditionalPostLoad 链**：本体（guard bit24 → 清 bit24+29 → virtual PostLoad vtable[0x2c] → bit29 后置检查 → 失败警告）+ 2 调用者（UClass::PostLoad / UObject::EndLoad）+ 加载链（Serialize→EndLoad→ConditionalPostLoad）坐实；base PostLoad 仅置 bit29。**守卫位名称存疑**（DWARF RF_Destroyed 语义不符，位值以反汇编为准）；**bit24 设置点断链**。
2. **PostLoadGame guard 来源**：复用 local `[ebp-0x48bc]`（写 0 @`0x81dc717` / 写 1 @`0x81dcf3a`，guard=1 由 `[LevelInfo+0x36c]` bit2 触发）；语义仍 NOT_VERIFIABLE（GUR-062 维持）。派发遍历 GLevel actors **无类型过滤**；后接 DetailChange（vtable+`0xe4`，arg=`[LevelInfo+0x36c]` bit4）。
3. **两路全时序**：本地路 ① 旧销毁（`0x81d6fb7`）→ ② 关卡加载（含 PostLoad）→ ③ SpawnPlayActor（`0x81db028`）→ ④ BeginPlay 4 循环 → ⑤ PostLoadGame（`0x81dca88`）→ ⑥ 旧演员销毁 → ⑦ TravelInfo 消费（`0x81dbf62`）；?load= 路经 SpawnViewActor。**①②⑦ 地址倒置已交代；③⑤（BeginPlay vs PostLoadGame）控制流序断链（实扫范围/方法/原因写明）**。
4. **脚本对照**：PostLoadGame 37 处（分项和=37）、PostLoad 0 处（原生 virtual）、BeginPlay 1/Pre 12/Post 50；关键类逐条 file:line；5 派发点对应表。
5. **附带修正**：SendPlayerTo **40→36 更正**（差 4 = 块注释内 AWGameSP:62/64 + AWPGameInfo:96/98，T20-01 正确）；21 号 CSV file/line 补实（13 行）；TravelInfo `0x81dbf62` 无倒置（地址序=控制流序）；旧 PC 本体销毁点断链（混在演员循环）；T20-13 §4.1/§4.2 行号说法一致无需更正。
6. **GUR**：GUR-004/032/058/085 静态缩小（部分子问题坐实，bit24 设置点/控制流序/guard 语义断链或 NOT_VERIFIABLE）；GUR-071 维持 runtime-only。
7. **T20-15/T20-16 前置**：bit24 设置点（linker/Serialize）→ T20-15；FName 表/FindFunctionChecked 解析 → T20-16。

---

**提交信息：** `Add T20-14 PostLoad timing: ConditionalPostLoad body (guard bit24, virtual PostLoad vtable[0x2c], bit29 post-check, name caveat), 2 callers (UClass::PostLoad/UObject::EndLoad), load chain; PostLoadGame dispatch (guard reused-local, no actor filter) + DetailChange; BeginPlay 4-loop dispatch; two-path timing with address-inversion notes and BeginPlay-vs-PostLoadGame order broken-link; script PostLoadGame 37/PostLoad 0/BeginPlay 1; fix SendPlayerTo 40->36, fill 21 CSV file/line; native/22_NATIVE_POSTLOAD_CALLSITES.csv + native/NATIVE_POSTLOAD_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
