# 第 15 步（T20-13）ClientTravel 与 URL 构造（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `64cf549f`（第 14 步 T20-12 算子配对）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_CLIENTTRAVEL_REPORT.md` + `native/21_NATIVE_CLIENTTRAVEL_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/脚本运行时行为）。**静态路径存在 ≠ 运行时实际派发已证。**

**CSV 对账（列语义写死）：** `native/21_NATIVE_CLIENTTRAVEL_CALLSITES.csv` 表头 1 行 + 数据行 **26 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**13 有地址全部唯一，0 重复，13 无地址行**（脚本行/汇总行/证伪行无原生地址，已在 scope/note 说明）；scope 列分布：`binary_native_execClientTravel` 5、`binary_native_registration` 2、`script_traveltype` 1、`binary_native_traveltype` 2、`binary_native_oldPC_destroy` 5、`binary_native_carrier` 2、`script_carrier` 1、`script_clienttravel_callsites` 2、`script_sendplayerto` 2、`binary_native_postscriptdestroyed` 2、`binary_native_vtable` 1、`binary_native_anchor_fix` 1；**分项和 5+2+1+2+5+2+1+2+2+2+1+1 = 26 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **任务锚点证伪**：任务给定 `APlayerController::execClientTravel 0x081bde40` **错误**——`addr2line 0x081bde40` = `AController::eventEnemyNotVisible`（`EngineClasses.h:3442`），落在 `AController::CheckEnemyVisible 0x081bdda0`（size `0xe5`）内，与 ClientTravel 无关。真实 `execClientTravel` = **`0x0827e5c0`**（nm T 符号，size `0x1da`），与 T20-10/T20-11 记录一致。本步全程以 `0x0827e5c0` 为准。
2. **execClientTravel 本体**：参数拆箱（P1 URL FString、P2 TravelType byte、P3 bItems int、P4 可选 0x42 tag 跳过）→ `ProcessEvent(PC, ENGINE_PreClientTravel)` → `SetClientTravel(Engine, PC->Player, URL, bItems, TravelType)`。**execClientTravel 不做任何 URL 构造/拼接/补全/地图名处理**——脚本 URL 字符串经拆箱后原样传 SetClientTravel。URL 构造在脚本层（SendPlayerTo/SendPlayerEx/FPSGameInfo）。
3. **SetClientTravel 写入侧对照 T20-10 逐项一致**：`[Viewport+0x118]=TravelType`、`[Viewport+0x11c/0x120]=TravelURL`、`[Viewport+0x128]=bTravelItems`。
4. **TravelType 语义**：`ETravelType`（`Actor.uc:621`）= TRAVEL_Absolute=0 / TRAVEL_Partial=1 / TRAVEL_Relative=2。TravelType 经 Tick S1 传入 `FURL::FURL` ctor（`0x82ee500`）；**FURL 无 TravelType 字段**（DWARF 成员 Protocol/Host/Port/Map/Op/Portal/Valid），TravelType 仅在 ctor 内用于 URL 解析/补全，不存储。各值在 Tick/Browse 侧的处置差异**未逐值反汇编**（FURL ctor 体量大，实扫后部分断链）。
5. **旧 PC 销毁时序（新发现，T20-08 未覆盖）**：LoadMap **Viewports 循环**（`0x81d6fb7`）遍历 `Client->Viewports`，清 `Viewport->Actor`，然后 `DestroyActor(旧 Pawn)`（Pawn 存在）或 `DestroyActor(旧 PC)`（Pawn 空）。此循环在 LoadMap 主 fall-through 路径，**先于** Entr 分支 `SpawnPlayActor`（`0x81db028`，新 PC/Pawn 生成）。Browse 不销毁旧 PC（`+0xac` 调用 0 处），仅 `MatchViewportsToActors` 匹配新关卡。
6. **UE2 vtable 布局坐实**：`vptr = vtable_symbol + 8`（跳过 offset-to-top + typeinfo）。验证：UGameEngine vtable symbol `0x847cca0`，Browse 在 symbol+`0xe0`、LoadMap symbol+`0xe4`、SetClientTravel symbol+`0xb8`；T20-01/T20-10 记录 Browse=vtable+`0xd8`、LoadMap=+`0xdc`、SetClientTravel=+`0xb0`（以 vptr 为基准全部吻合）。**前步 vtable 偏移记录正确，无需修正**（本步曾疑 T20-06/08 DestroyActor=+`0xac` 有误，经坐实记录无误）。
7. **载体存活静态依据**：ExportTravel（Tick）捕获 Pawn+Inventory 链（含 GameState）到 TMap，**先于** LoadMap 旧 PC 销毁；TMap 经 Browse TravelInfo 传入 LoadMap，LoadMap 消费后清空（`0x81dbf62` 迭代 `GLevel+0xe0` 析构 FString）。GameState actor 恢复是脚本层（PostTravel/FindInventoryType），原生层仅传递 TMap。
8. **脚本对照**：ClientTravel 活跃调用 **22 处**（与 T20-01 计数 22 对齐）：LITERAL 3 / CONCAT 8 / VARIABLE 11 = 22；TravelType 实参 TRAVEL_Relative 6 / TRAVEL_Absolute 16 = 22。SendPlayerEx 活跃 5（与 T20-01 对齐）；SendPlayerTo 活跃 **36**（与 T20-01 对齐；2026-12-20 T20-14 附带修正：前版误计 40，多计 4 处块注释 `/* */` 内非活跃行 AWGameSP.uc:62/64 + AWPGameInfo.uc:96/98）。
9. **GUR-023 静态可答**：DestroyActor 内 `PostScriptDestroyed`（vtable+`0xb0`）调用点 `0x81f0b5c`，守卫 = `!bDeleted(&0x28&0x10==0) && Class 有效([ebx+0xc]!=0) && 某位 clear`。

---

## 1. execClientTravel 本体与 URL 构造（任务 1）

### 1.1 任务锚点证伪

| 项 | 值 | 证据 |
|---|---|---|
| 任务给定锚点 | `0x081bde40` | 任务文本 |
| addr2line `0x081bde40` | `AController::eventEnemyNotVisible`（`EngineClasses.h:3442`） | addr2line 实锤 |
| nm 边界 | `AController::CheckEnemyVisible 0x081bdda0` size `0xe5`（结束 `0x081bde85`），`0x081bde40` 在其内 | nm -S 实锤 |
| **真实 execClientTravel** | **`0x0827e5c0`**（nm T 符号，size `0x1da`） | nm 实锤；T20-10/T20-11 记录一致 |

**结论**：任务锚点 `0x081bde40` 与 ClientTravel 无关（落在 CheckEnemyVisible/eventEnemyNotVisible）。本步以 `0x0827e5c0` 为准。

### 1.2 execClientTravel 参数拆箱（`0x0827e5c0`）

```
esi = [esp+0x50] = this (APlayerController*)
ebx = [esp+0x54] = FFrame*

拆箱前导（每参数）：movzx edx,BYTE[eax]（类型 token）→ [edx*8+0x85995c0]（GNatives 表查 handler）→ test al,0x1 / call eax（可选指针解引用）→ 写栈缓冲

P1 URL  → FString @[esp+0x34]（Data@0x34 / Count@0x38；init [esp+0x34]=0,[esp+0x38]=0,[esp+0x3c]=0）；拆箱 call @0x827e61e
P2 TravelType → byte @[esp+0x2f]（init BYTE[esp+0x2f]=0）；拆箱 call @0x827e65d
P3 bItems → int @[esp+0x30]（init DWORD[esp+0x30]=0）；拆箱 call @0x827e69f
P4 可选 → cmp BYTE[eax+1],0x42; je 0x827e748 跳过（0x42=optional/const tag）
```

### 1.3 PreClientTravel 事件派发（`0x827e6b4`–`0x827e6f3`）

```
eax = [esi+0x3ac] = PC->Player (UPlayer*, APlayerController::Player@0x3ac DWARF)
test eax,eax; je 0x827e739        // 无 Player → 跳过，直接析构 FString
ebx = [[esi]+0x14] = PC vtable+0x14 = ProcessEvent
eax = [0x86372a8] = ENGINE_PreClientTravel FName
FindFunctionChecked(PC, FName, 0) @0x827e6d7
ProcessEvent(PC, Func, 0, 0) @0x827e6f3   // PRE 事件派发
```

与 T20-10 `execClientTravel → ProcessEvent(ENGINE_PreClientTravel) → SetClientTravel` 链一致。

### 1.4 SetClientTravel 调用与参数传递（`0x827e6f5`–`0x827e737`）

```
eax = [esi+0x84] = PC->XLevel (ULevel*, AActor::XLevel@0x84 DWARF)
edx = [eax+0x40] = XLevel->Engine (UEngine*)
ecx = [edx_vtable+0xb0] = SetClientTravel 0x081d6320
args: [esp]    = edx (Engine, this)
      [esp+4]  = [esi+0x3ac] (Player = PC->Player, UPlayer*)
      [esp+8]  = URL (cmovne: [esp+0x38]!=0 ? [esp+0x34]=FString.Data : L"" 0x845d680)
      [esp+0xc]= [esp+0x30] (bItems, int)
      [esp+0x10]= movzx BYTE[esp+0x2f] (TravelType, ETravelType)
call ecx @0x827e737
```

**URL 构造判定**：execClientTravel **不做任何 URL 拼接/补全/地图名处理**。脚本传入的 URL 字符串经拆箱（FString）后，以 `wchar_t*`（Count!=0 用 Data，否则空串 L""）**原样**传 SetClientTravel。URL 构造完全在脚本层。

### 1.5 SetClientTravel 写入侧对照 T20-10（逐项一致）

| Viewport 字段 | 偏移 | SetClientTravel 写入指令 | T20-10 记录 | 对照 |
|---|---|---|---|---|
| TravelType | `0x118` | `0x81d63bd mov [ebx+0x118],eax`（eax=arg4 ETravelType） | TravelType@0x118 | ✅ 一致 |
| TravelURL.Data | `0x11c` | `cmp esi,[eax+0x11c]` 同指针跳过；否则 `FArray::Realloc`+`memcpy` | TravelURL@0x11c | ✅ 一致 |
| TravelURL.Count | `0x120` | Realloc 后 Count 更新 | TravelURL.Count@0x120 | ✅ 一致 |
| bTravelItems | `0x128` | `0x81d63c7 mov [ebx+0x128],eax`（eax=arg3 int bItems） | bTravelItems@0x128 | ✅ 一致 |

**参数映射坐实**：execClientTravel 传 `(Engine, Player, URL, bItems, TravelType)`；SetClientTravel 读 `(UPlayer@[esp+0x24], URL@[esp+0x28], int@[esp+0x2c], ETravelType@[esp+0x30])`（帧偏移差异因各自栈帧）。**bItems→bTravelItems@0x128、TravelType→TravelType@0x118 逐项对应。**

### 1.6 TravelType 枚举语义与消费点

**脚本侧声明**（`rebuild/Engine/Classes/Actor.uc:621-625`）：
```
enum ETravelType {
    TRAVEL_Absolute,   // Absolute URL.          = 0
    TRAVEL_Partial,    // Partial (carry name, reset server). = 1
    TRAVEL_Relative,   // Relative URL.          = 2
};
```

**原生消费点**：
- Tick S1 Browse 路径：`0x81dd5c3 mov edx,[edi+0x118]`（Viewport->TravelType）→ `0x81dd5f8 [esp+0xc]=edx` → `0x81dd605 call FURL::FURL(char*, wchar_t*, ETravelType)`。
- **FURL 无 TravelType 字段**（DWARF 完整定义成员：Protocol@0x0 / Host@0xc / Port@0x18 / Map@0x1c / Op@0x28 / Portal@0x34 / Valid@0x40，byte_size=68）。**TravelType 仅在 FURL ctor 内用于 URL 解析/补全，不存储为字段。**
- **各值在 Tick/Browse 侧的处置差异**：TravelType 决定 FURL ctor 如何解释 URL（Absolute 直用 / Relative 相对补全 / Partial 带名重置 server）。**具体分支在 FURL ctor（`0x82ee500`，体量大）内，本步未逐指令展开——实扫后部分断链**（实扫范围：Tick/Browse/LoadMap 内 `[reg+0x118]` 读取点；LoadMap `[eax+0x118]` 为 `UGameEngine::GPendingLevel` 非 Viewport TravelType，不同对象，已区分）。

---

## 2. 旧 PlayerController 销毁时序（任务 2）

### 2.1 LoadMap Viewports 循环（旧 PC/Pawn 销毁，新发现）

**T20-08 未覆盖此循环。本步新发现并坐实。**

```
// LoadMap 0x081d6b60，Viewports 循环 @0x81d6fb7（主 fall-through 路径，0x81d6f6d 落入）
edx = [edi+0x30] = UEngine::Client (UClient*)        // 0x81d6f9f
ecx = [edx+0x30] = Client->Viewports.Count           // 0x81d6faa
eax = [edx+0x2c] = Client->Viewports.Data            // 0x81d6fb7
循环 i (ebx=0..Count-1):
    vp  = [eax+ebx*4] = UViewport*                    // 0x81d6fba
    PC  = [vp+0x30] = Viewport->Actor (UPlayer::Actor@0x30, AActor* 即旧 PC)  // 0x81d6fbd
    [PC+0x3ac] = 0                                    // 0x81d6fc0 清 PC->Player
    edi = [PC+0x84] = PC->XLevel (ULevel*)            // 0x81d6fcc
    [ebp-0x48c0] = PC                                 // 0x81d6fd2 保存
    vp2 = [Client->Viewports.Data + ebx*4]            // 0x81d6fe1
    [vp2+0x30] = 0                                    // 0x81d6fe4 清 Viewport->Actor
    Pawn = [PC+0x268] = PC->Pawn (AController::Pawn@0x268)  // 0x81d6feb
    if (Pawn != 0):
        edx = [edi] = XLevel vptr                     // 0x81d6ff5
        args: [esp]=edi(XLevel), [esp+4]=Pawn, [esp+8]=0
        call [edx+0xac] = DestroyActor(XLevel, PC->Pawn, 0)  // 0x81d7006
    else:
        eax = [edi] = XLevel vptr                     // 0x81d700c
        ecx = [ebp-0x48c0] = PC
        args: [esp]=edi(XLevel), [esp+4]=PC, [esp+8]=0
        call [eax+0xac] = DestroyActor(XLevel, PC, 0)        // 0x81d7023
    loop                                                    // 0x81d7035 jg 0x81d6fb7
```

**关键点**：
- 旧 **Pawn** 存在 → `DestroyActor(旧 Pawn)`；旧 Pawn 空 → `DestroyActor(旧 PC)` 本身。
- `DestroyActor` = ULevel vptr+`0xac` = `0x081f0900`（UE2 vptr=vtable_symbol+8，见 §2.4）。
- 此循环清 `PC->Player`（`[PC+0x3ac]=0`）与 `Viewport->Actor`（`[vp+0x30]=0`），解绑 Viewport↔PC。

### 2.2 LoadMap 旧关卡演员循环（其他旧演员销毁）

```
// LoadMap @0x81dcd7c（旧关卡演员处置，T20-08 §3.2 已述）
test BYTE[actor+0x29],0x10  → jne 0x81dce71（bDeleted 分支：清标志后 DestroyActor）
  0x81dce74 and BYTE[actor+0x28],0xfa
  0x81dce8f call [GLevel_vptr+0xac] = DestroyActor(GLevel, actor, 0)
test BYTE[actor+0x28],0x5   → je 0x81dcea3（bNoDelete|bPending 分支）
  0x81dceb4 call [GLevel_vptr+0xac] = DestroyActor(GLevel, actor, 0)
其余：交换 [actor+0x3d]/[actor+0x3e]（保留标志）
```

与 T20-08 一致：旧关卡演员按标志位销毁/保留，非全量转移。

### 2.3 旧 PC 销毁 vs 新 PC 生成时序（指令级判定）

**控制流顺序判定**（实扫 LoadMap.asm 跳转）：

| 阶段 | 地址 | 路径 | 顺序 |
|---|---|---|---|
| Viewports 循环（旧 PC/Pawn 销毁） | `0x81d6fb7`–`0x81d7035` | 主 fall-through（`0x81d6f6d` 落入） | **① 最先** |
| Entr 分支 → SpawnPlayActor（新 PC/Pawn 生成） | `0x81db005`（appStricmp "Entr"）→ `0x81db028`（call [edx+0xc0]） | URL 选项 "Entr" 匹配分支 | **② 其后** |
| 旧关卡演员循环（其他旧演员销毁） | `0x81dcd7c` | 后续段 | ③ 最后 |

**跳转实扫**：
- `0x81d7035`–`0x81db005` 区域所有跳转均为**前向**（`je 81dc0xx` 等），**无回跳越过 Viewports 循环**。
- Entr 分支（`0x81db005`–`0x81db100`）**无回跳至 `0x81d6fb7` 之前**。

**结论**：**旧 PC/Pawn 在 LoadMap 早期（Viewports 循环）销毁，新 PC/Pawn 在 Entr 分支（SpawnPlayActor）后生成——销毁先于生成。**

**完整旅行时序**（跨 Tick/Browse/LoadMap）：
```
Tick (S1/S2):
  ExportTravel(Pawn + Inventory 含 GameState → TMap)     // T20-10 坐实
  → Browse(TravelInfo=TMap)                              // T20-10 坐实
Browse:
  MatchViewportsToActors (新关卡 Viewport↔Actor 匹配)    // 0x81d3658
  → LoadMap(TravelInfo)
LoadMap:
  ① Viewports 循环: 清 PC->Player/Viewport->Actor, DestroyActor(旧 Pawn 或旧 PC)  // 0x81d6fb7
  ② ResetLoaders / 关卡加载
  ③ Entr 分支: SpawnPlayActor(新 PC/Pawn)                // 0x81db028
  ④ 旧关卡演员循环: DestroyActor(其他旧演员)/保留        // 0x81dcd7c
  ⑤ 消费并清空 TravelInfo TMap                           // 0x81dbf62
```

### 2.4 UE2 vtable 布局坐实（附带修正前步疑问）

**本步曾疑 T20-06/T20-08 的 `DestroyActor=vtable+0xac` 有误**（因从 vtable_symbol 量得 +`0xb4`）。经坐实：**UE2 vptr = vtable_symbol + 8**（跳过 offset-to-top + typeinfo 两个槽）。

验证（UGameEngine，T20-01/T20-10 已知偏移）：

| 函数 | vtable_symbol 内偏移 | vptr 相对偏移（T20-01/10 记录） | vptr=vtable_symbol+8 验证 |
|---|---|---|---|
| Browse `0x081d31a0` | symbol+`0xe0` | vtable+`0xd8` | `0xe0-8=0xd8` ✅ |
| LoadMap `0x081d6b60` | symbol+`0xe4` | vtable+`0xdc` | `0xe4-8=0xdc` ✅ |
| SetClientTravel `0x081d6320` | symbol+`0xb8` | vtable+`0xb0` | `0xb8-8=0xb0` ✅ |

ULevel vptr 相对偏移（本步坐实，与 T20-06/T20-08 一致）：

| 函数 | vptr 相对偏移 |
|---|---|
| DestroyActor `0x081f0900` | vptr+`0xac` |
| CleanupDestroyed `0x081eb610` | vptr+`0xb0` |
| SpawnActor `0x081f20a0` | vptr+`0xb4` |
| SpawnBrush `0x081edaa0` | vptr+`0xb8` |
| SpawnViewActor `0x081edc80` | vptr+`0xbc` |
| SpawnPlayActor `0x081f2c20` | vptr+`0xc0` |

**结论**：**前步 vtable 偏移记录正确（以 vptr 为基准），无需修正。** 本步的"疑问"源于从 vtable_symbol 而非 vptr 量起，坐实后消除。

### 2.5 Browse 不销毁旧 PC

实扫 `Browse.asm`（`0x81d31a0`–`0x81d4165`）：`call [reg+0xac]`（DestroyActor）= **0 处**。Browse 调 `MatchViewportsToActors 0x81d24f0`（`0x81d3658`），其内 `call [eax+0xc0]`（SpawnPlayActor）`0x81d25b7` 为新关卡匹配生成。**旧 PC 销毁仅在 LoadMap（Viewports 循环），Browse 仅做匹配与新关卡生成。**

### 2.6 PC 销毁时 Inventory/GameState 载体的存活保证

**静态依据（导出先于销毁）**：
1. **旅行前**：脚本 `SendPlayerTo` 将 `TheGameState` 经 `player.pawn.AddInventory(TheGameState)`（`P2GameInfoSingle.uc:2457`）放入 Pawn inventory 链。
2. **Tick**：`ExportTravel` 导出 Pawn + Inventory 链（**含 GameState**）到 TMap（T20-10 坐实：导出集 = Pawn 本人 + Inventory 链）。
3. **Browse**：TMap 作为 TravelInfo 参数传 LoadMap。
4. **LoadMap Viewports 循环**：销毁旧 Pawn/PC（此时 GameState 数据已在 TMap 内）。
5. **LoadMap `0x81dbf62`**：迭代 `GLevel+0xe0`（ULevel::TravelInfo，DWARF 实锤）析构 FString、清 Count——**TravelInfo TMap 被消费后清空**。

**结论**：GameState 载体存活静态依据 = **ExportTravel（Tick）捕获 Inventory 链（含 GameState）到 TMap，先于 LoadMap 旧 PC 销毁**。GameState **actor** 的恢复是脚本层（PostTravel/FindInventoryType，T20-04/T20-09/T20-12），原生层仅传递 TMap。**载体传递的具体机制（索引重建 vs 指针直传）未验证**（与 T20-12 GUR-061 降级口径一致）；指针同一性/守恒仍须运行时。

**DestroyActor 不直接销毁 Inventory**：实扫 `DestroyActor 0x081f0900` 本体——遍历演员数组检查 `[esi+0x74]==victim`（Owner==victim）→ `SetOwner(None)`（Owner 清理），**不遍历/销毁 Inventory 链**。Inventory 是独立 actor，除非显式 Destroy 否则存活。但旧关卡整体销毁时 GameState actor 仍会被旧关卡演员循环（`0x81dcd7c`）按标志处理；其**数据**已由 ExportTravel 捕获到 TMap。

---

## 3. 脚本侧对照（任务 3）

### 3.1 ClientTravel 活跃调用 22 处（与 T20-01 对齐）

实扫 `rebuild/` 2331 个 `.uc`，剥离注释/声明/`PreClientTravel`/`execClientTravel` 后，**ClientTravel 活跃调用 = 22**（与 T20-01 计数 22 对齐）。

**URL 实参形态分类**（分项和 = 总数）：

| 形态 | 计数 | file:line |
|---|---|---|
| **LITERAL**（纯字符串字面量） | 3 | `Engine/Classes/Admin.uc:43`（`"?restart"`）、`Engine/Classes/PlayerController.uc:1935`（`"?restart"`）、`Engine/Classes/PlayerController.uc:1974`（`"?load=9"`） |
| **CONCAT**（`$` 字符串拼接） | 8 | `UBrowser/Classes/UBrowserMainWindow.uc:126`（`"postal2://"$URL`）、`UBrowser/Classes/UBrowserServerGrid.uc:299`（`"postal2://"$Server.IP$":"$...`）、`Shell/Classes/MenuConnecting.uc:145`、`Shell/Classes/MenuPassword.uc:139`、`Shell/Classes/MenuUpgrade.uc:124`、`Shell/Classes/ShellRootWindow.uc:558`、`UTBrowser/Classes/UTBrowserServerGrid.uc:336`（`JoinAddress$joinstring`）、`UTBrowser/Classes/UTStartGameCW.uc:149`（`URL$LanPlay`） |
| **VARIABLE**（纯变量/表达式） | 11 | `Engine/Classes/GameInfo.uc:616`、`Engine/Classes/GameInfo.uc:1359`、`Engine/Classes/PlayerController.uc:1941`、`UWindow/Classes/UWindowHTMLTextArea.uc:118`、`UWindow/Classes/UWindowURLTextArea.uc:85`、`FPSGame/Classes/FPSGameInfo.uc:159`、`Shell/Classes/MenuPassword.uc:105`、`Shell/Classes/MenuUpgrade.uc:61`（`UpgradeURL`）、`UBrowser/Classes/UBrowserMainWindow.uc:120`、`UTBrowser/Classes/UMenuBotmatchClientWindow.uc:114`、`UTBrowser/Classes/UMenuStartGameClientWindow.uc:90` |

**3 + 8 + 11 = 22 = 总数。**

**TravelType 实参分布**：TRAVEL_Relative 6（Admin:43、PC:1935、GameInfo:616、GameInfo:1359、PC:1941、FPSGameInfo:159）/ TRAVEL_Absolute 16（其余）/ TRAVEL_Partial 0 = **6 + 16 = 22 = 总数**。

**与原生 URL 构造对账**：execClientTravel **不构造 URL**（§1.4），脚本传入的 URL 字符串原样传 SetClientTravel。故脚本侧 LITERAL/CONCAT/VARIABLE 三形态最终都以 `wchar_t*` 进入原生，原生不再加工。**对账一致：原生无 URL 构造逻辑，构造全在脚本。**

### 3.2 SendPlayerTo / SendPlayerEx 调用链复核

**调用链**（与 T20-01 §脚本入口一致）：
```
P2GameInfoSingle.SendPlayerTo @2345
  → SendPlayerEx @2287（本类覆盖：?load= 时 TravelType=TRAVEL_Absolute、TravelItems=TRAV_WithoutItems；记录 PreTravelTime）
  → Super.SendPlayerEx → P2GameInfo.SendPlayerEx @323（StopSceneManagers）
  → Super.SendPlayerEx → FPSGameInfo.SendPlayerEx @137
       - URL 无 "#" 则补 "#"（InStr(URL,"#")<0 → URL = URL $ "#"）
       - player.Pawn != None → player.ClientTravel(URL, TRAVEL_Relative, bTravelItems)  // 硬编码 TRAVEL_Relative，忽略传入 TravelType
       - player.Pawn == None → ConsoleCommand("OPEN" @ URL)（替代路径，不保库存）
  → execClientTravel 0x0827e5c0
另：SendPlayerTo → BaseMod.SendPlayerTo（P2GameMod.uc:175，PreTravel hook，URL 拆解 mapname#telepad?peer）
```

**关键**：`FPSGameInfo.SendPlayerEx` **硬编码 `TRAVEL_Relative`**，忽略传入的 TravelType（T20-01 已记，本步复核一致）。故无论脚本传 TRAVEL_Absolute 还是 TRAVEL_Partial，经 SendPlayerEx 链最终都以 TRAVEL_Relative 进 execClientTravel——**除 `?load=` 路径**（P2GameInfoSingle.SendPlayerEx 覆盖置 TRAVEL_Absolute，但 FPSGameInfo 又改回 TRAVEL_Relative？需核：P2GameInfoSingle.SendPlayerEx 设 TravelType=TRAVEL_Absolute 后调 Super.SendPlayerEx，Super 链最终 FPSGameInfo 硬编码 TRAVEL_Relative——**TravelType 被覆盖为 TRAVEL_Relative**，T20-01 §382 已记"`?load=` 最终以 TRAVEL_Relative 进入原生"）。

**计数对账**（如实报告差异）：

| 函数 | 本步实扫活跃 | T20-01 记录 | 差异说明 |
|---|---|---|---|
| SendPlayerTo | **36**（2026-12-20 T20-14 更正） | 36（出现 38） | **对齐**。前版（T20-13 首版）误计 40：漏剥块注释 `/* */`，多计 4 处非活跃行（`GameTypes/Classes/AWGameSP.uc:62/64` + `GameTypes/Classes/AWPGameInfo.uc:96/98`，均在 `/* */` 块注释内）；另排除 2 处 Log 字符串（`P2GameInfoSingle.uc:2459/2505`）。块注释感知重数 = 36（Postal2Game 23 / Shell 8 / GameTypes 2 / MoreGame 1 / AWShell 1 / PostalArcade 1，分项和=36），与 T20-01 一致。 |
| SendPlayerEx | 5 | 5（出现 8） | **对齐** |

---

## 4. 附带修正（任务 4，同一推送，真改文件）

### 4.1 T20-12 遗留：19 号 CSV 标题/末行 219/未归类旧文改单一口径 213（本步真改）

**状态实查**：T20-12 已将 19 号 CSV `script_btravel_cpf` 两行（计数对账/分布）与 `NATIVE_EXPORTTRAVEL_REPORT.md` §3.2 更正为单一口径 A=213。**但本步复核发现 19 号 CSV 行 38（`binary_native_fixup` 末行）仍残留旧文**：「var travel 分布和 213 vs 总数 219 差异注明……差异 6 处未归类（struct 内/嵌套声明口径）」——此行为 T20-10 首版遗留，T20-12 漏改。

**本步真改**：行 38 改为「var travel 计数单一口径更正（2026-12-20 T20-13 附带修正）」，note 写明采用口径 A=213、前版口径 B=219 含 6 误报（已逐项归类）、审计口径 223/225 含误报且自身不一致。**改后 19 号 CSV 全文无「未归类」旧文**（grep 实查：仅行 31 历史对账说明中作为口径 B 描述出现，非当前宣称）。19 号 CSV 仍 37 数据行、22 有地址/22 唯一、分项和=37。

### 4.2 T20-08 报告「索引重建机制静态显示」降回证据等级（本步真改）

**状态实查**：T20-12 已将 T20-08 报告（`NATIVE_SPAWNPLAYACTOR_REPORT.md`）行 21/270/277/280 的 GUR-061「按索引重建/非指针直传」降级为「载体传递（机制未验证）」。**但本步复核发现行 342/374/388/400 仍残留旧文**：
- 行 342：「静态路径显示 TravelInv+GameState carrier 为索引重建机制……脚本 `TravelInv`+`GameState` 载体为索引重建机制」
- 行 374：「§3.4（证伪直传，索引重建成立）」
- 行 388：「索引重建机制静态显示」
- 行 400：「静态路径显示索引重建机制」

**本步真改**：行 342/374/388/400 全部降级为「载体传递机制未验证；不宣称按索引重建/非指针直传（2026-12-20 T20-13 附带修正降级）」。**改后 T20-08 报告全文 GUR-061 相关表述与证据等级对齐**（grep 实查：行 21/270/280/374 均为降级后表述，无「索引重建成立/证伪直传/静态显示」残留宣称）。

### 4.3 本步附带修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/21_NATIVE_CLIENTTRAVEL_CALLSITES.csv` | 新增，26 数据行 + 1 表头 | +27 |
| `native/NATIVE_CLIENTTRAVEL_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/19_NATIVE_EXPORTTRAVEL_CALLSITES.csv` | 行 38 `binary_native_fixup` 旧文（219/未归类）改单一口径 A=213 | ±1 行（内容替换，行数不变，仍 37 数据行） |
| `native/NATIVE_SPAWNPLAYACTOR_REPORT.md` | 行 342/374/388/400 GUR-061「索引重建」残留旧文降级 | ±4 行（内容替换，行数不变） |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：19 CSV 仍 37 数据行（行 38 内容替换非增删）；T20-08 报告行数不变（4 行内容替换）；21 CSV 新增 27 行。

---

## 5. 未决收尾（任务 5）

### 5.1 GUR-059 / 017 / 023 / 027 逐条

| GUR | 定义 | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-059** | 服务器签发 ClientTravel 投递到远程客户端的原生机制 | **静态边界明确**：本步坐实 `execClientTravel → SetClientTravel → Tick → Browse → LoadMap` 本地旅行链；**远程客户端投递（网络同步）不在本静态链内**——execClientTravel 是本地 PC 事件入口，远程投递需网络层（UNetConnection/Driver）。**静态可缩小范围，但远程机制本身仍须运行时/网络测试。** | 远程客户端实际投递、网络同步时序。 |
| **GUR-017** | DestroyActor 的 Destroyed 派发（`0x81f0e15`）是否在每个销毁路径运行 | **部分静态可答**：本步坐实 DestroyActor（`0x081f0900`）内 `FindFunctionChecked`+vcall 派发 Destroyed 事件（T20-06 已述 `0x81f0b0f` FindFunctionChecked + `0x81f0b2b` call esi）；**但"每个销毁路径"需穷举所有销毁入口（execDestroy / LoadMap Viewports 循环 / 旧关卡演员循环 / 脚本 Destroy()），本步仅覆盖 LoadMap 两循环 + execDestroy 链，未穷举**。 | 运行时各路径实际派发结果。 |
| **GUR-023** | DestroyActor 内 PostScriptDestroyed 调用的守卫分支 | **静态可答（本步坐实）**：PostScriptDestroyed（vtable+`0xb0`）调用点 `0x81f0b5c`；守卫 = `!bDeleted`（`test BYTE[ebx+0x28],0x10` @`0x81f0b2d`，非零跳 `0x81f0dd0` 跳过）`&& Class 有效`（`test [ebx+0xc]` @`0x81f0b3a`，零跳 `0x81f0de0` 跳过）`&& 某位 clear`（`shrd eax,edx,1; and eax,1; test` @`0x81f0b48-4f`，非零跳 `0x81f0de0` 跳过）。**三条件全过才调 PostScriptDestroyed。** | 运行时实际触发（哪些 actor 满足条件）。 |
| **GUR-027** | PRI/GRI 清理是否无条件且运行时完整 | **本步未直接涉及**：PRI/GRI（PlayerReplicationInfo/GameReplicationInfo）清理不在 ClientTravel/LoadMap 旧 PC 销毁链的本步实扫范围内（本步聚焦 PC/Pawn/Inventory/GameState）。**维持既有 PARTIAL 判定，本步不升级。** | PRI/GRI 清理完整性须运行时/专项分析。 |

**本步能静态关闭的子问题**：GUR-023（PostScriptDestroyed 守卫，完全坐实）。
**本步能静态缩小范围的**：GUR-059（本地链坐实，远程机制划界）、GUR-017（部分销毁路径坐实，未穷举）。
**本步不涉及的**：GUR-027（维持 PARTIAL）。

### 5.2 与 T20-14 / T20-20 的边界

- **T20-14（PostLoad/PostLoadGame 链与运行时时序）**：本步坐实 LoadMap 内旧 PC 销毁（Viewports 循环 `0x81d6fb7`）与新 PC 生成（SpawnPlayActor `0x81db028`）的**相对顺序**，以及 TravelInfo TMap 消费清空（`0x81dbf62`）。**T20-14 的前置**：PostLoad/PostLoadGame 在 LoadMap 内的调用点与本步 Viewports 循环/SpawnPlayActor 的精确交织须 T20-14 展开（本步未深入 PostLoad 链）；`PostTravel/TravelPostAccept`（新关卡恢复 GameState）与 PostLoad 的时序须运行时（T20-08/T20-14 已标）。
- **T20-20（Pawn 死亡掉落/销毁库存链）**：本步坐实 LoadMap Viewports 循环 `DestroyActor(旧 Pawn)` 与 DestroyActor 本体（不直接销毁 Inventory，Owner 清理）。**T20-20 的前置**：Pawn **死亡**（非旅行）时的掉落/库存销毁链（execDestroy / execSetOwner / Inventory 销毁）本步未展开——本步仅覆盖**旅行**销毁路径；死亡掉落是不同触发（Died() → 库存散落），须 T20-20 专项。
- **本步不留的前置**：ClientTravel 本地链（execClientTravel → SetClientTravel → Tick → Browse → LoadMap）与旧 PC 销毁时序已闭合，T20-14/T20-20 可直接复用本步 LoadMap 结构与 vtable 偏移结论。

---

## 6. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 26（分项和 5+2+1+2+5+2+1+2+2+2+1+1） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 13 有地址 / 13 唯一 / 0 重复 / 13 无地址 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 26 = 26 | ✅ |
| 任务锚点 0x081bde40 | 证伪或证实 | **证伪**（addr2line=eventEnemyNotVisible；真实=0x0827e5c0） | ✅ |
| execClientTravel 本体 | 完整反汇编 | §1.2–1.4（拆箱+PreClientTravel+SetClientTravel 调用，逐指令） | ✅ |
| URL 构造逻辑 | 逐条指令 | §1.4（**execClientTravel 不构造 URL**，脚本原样传入；构造在脚本层） | ✅ |
| TravelType 语义 | 脚本声明↔原生对照 | §1.6（枚举 0/1/2；FURL ctor 消费不存储；各值处置差异部分断链已说明） | ✅ |
| 与 T20-10 写入侧对照 | 逐项一致 | §1.5（TravelType/TravelURL/bTravelItems 逐项✅） | ✅ |
| 旧 PC 销毁时序 | 完整时序图+地址倒置交代 | §2.1–2.3（Viewports 循环新发现；销毁先于生成；跳转实扫无回跳） | ✅ |
| DestroyActor vtable 偏移 | 坐实 | §2.4（vptr=vtable_symbol+8；前步记录正确无需修正） | ✅ |
| 载体存活保证 | 静态依据或断点 | §2.6（ExportTravel 先于销毁；GameState actor 恢复是脚本层；机制未验证） | ✅ |
| 脚本 ClientTravel 22 处 | file:line+形态分类 | §3.1（LITERAL 3/CONCAT 8/VARIABLE 11=22，与 T20-01 对齐） | ✅ |
| SendPlayerTo/Ex 链复核 | 与 T20-01 对齐 | §3.2（链一致；SendPlayerEx 5=5；SendPlayerTo 36=36 对齐，2026-12-20 T20-14 更正前版 40 误计） | ✅ |
| 附带修正真改 | diff 含被改文件 | §4（19 CSV 行 38 + T20-08 行 342/374/388/400 真改；2 新增 + 2 修正 = 4 文件） | ✅ |
| GUR-059/017/023/027 | 逐条清单 | §5.1（GUR-023 静态可答；059/017 缩小范围；027 不涉及） | ✅ |
| T20-14/T20-20 边界 | 指出前置 | §5.2 | ✅ |
| 运行时未写成已验证 | 是 | 派发结果/对象身份/`.usa`/脚本运行时均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 7. 运行时边界（必须写明，不得省略）

1. **运行时实际派发结果未验证**：本步坐实静态分发/调用链，**未验证**运行时哪些 handler 被实际调用、调用频次、对象身份。
2. **`.usa` 中 UFunction 实际绑定未验证**：execClientTravel 名字分发要求 `.usa` 中该 UFunction 的 Func index 为 0；未读/写/删 `.usa`。
3. **TravelType 各值在 FURL ctor 内的具体分支未逐指令展开**（ctor 体量大，实扫后部分断链）；TravelType 对 URL 解析的实际影响未运行时验证。
4. **GameState/Inventory 载体传递机制未验证**：ExportTravel 捕获到 TMap 是静态事实；载体恢复（索引重建 vs 指针直传）、跨层指针同一性/守恒仍须运行时（与 T20-12 GUR-061 降级口径一致）。
5. **脚本侧计数为静态实扫**：`rebuild/` 树 `.uc` grep（块注释 `/* */` 感知），SendPlayerTo 36 与 T20-01 对齐（前版 40 误计已更正，2026-12-20 T20-14）；运行时行为未验证。
6. **GUR-059 远程投递、GUR-017 全销毁路径、GUR-027 PRI/GRI** 仍须运行时/专项分析。
7. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 8. 结论

1. **任务锚点证伪**：`0x081bde40` = `AController::eventEnemyNotVisible`（非 execClientTravel）；真实 `execClientTravel` = `0x0827e5c0`。
2. **URL 构造**：execClientTravel **不构造 URL**——脚本 URL 字符串经拆箱原样传 SetClientTravel；构造全在脚本层（SendPlayerTo/SendPlayerEx/FPSGameInfo 补 "#"、硬编码 TRAVEL_Relative）。
3. **TravelType 语义**：枚举 0/1/2；经 Tick S1 入 FURL ctor 用于 URL 解析/补全，**不存储为 FURL 字段**；各值处置差异部分断链（FURL ctor 未逐指令展开）。
4. **旧 PC 销毁时序（新发现）**：LoadMap Viewports 循环（`0x81d6fb7`）销毁旧 Pawn/PC，**先于** Entr 分支 SpawnPlayActor（`0x81db028`）生成新 PC/Pawn；Browse 不销毁旧 PC。
5. **vtable 布局**：UE2 vptr=vtable_symbol+8；前步 T20-06/08 偏移记录正确，无需修正。
6. **载体存活**：ExportTravel（Tick）捕获 Inventory（含 GameState）到 TMap，先于旧 PC 销毁；GameState actor 恢复是脚本层；机制未验证。
7. **脚本对照**：ClientTravel 22 处（LITERAL 3/CONCAT 8/VARIABLE 11，与 T20-01 对齐）；SendPlayerEx 5=5；SendPlayerTo 36=36 与 T20-01 对齐（前版 40 误计已更正，2026-12-20 T20-14）。
8. **GUR**：GUR-023 静态可答（PostScriptDestroyed 守卫坐实）；GUR-059/017 缩小范围；GUR-027 不涉及。

---

**提交信息：** `Add T20-13 ClientTravel and URL construction: execClientTravel body (anchor 0x081bde40 disproven, real 0x0827e5c0), no native URL construction (script-side only), TravelType via FURL ctor (not stored), old PC destroy timing (LoadMap Viewports loop before SpawnPlayActor), UE2 vtable layout confirmed (vptr=symbol+8), GUR-023 answered; native/21_NATIVE_CLIENTTRAVEL_CALLSITES.csv + native/NATIVE_CLIENTTRAVEL_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
