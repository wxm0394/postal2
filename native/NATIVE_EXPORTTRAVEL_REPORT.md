# 第 13 步（T20-10）ExportTravel 与 bTravel 边界（自包含，再补做章节 2026-12-20）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `3e7625c0`（第 13 步 T20-10 ExportTravel 补做）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_EXPORTTRAVEL_REPORT.md` + `native/19_NATIVE_EXPORTTRAVEL_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。  
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项）、`反汇编推断`（指令推导）、`未验证`（运行时实际导出集/派发时序/对象身份/`.usa` 字节）。**静态路径存在 ≠ 运行时实际导出集已证。**

**CSV 对账（列语义写死）：** `native/19_NATIVE_EXPORTTRAVEL_CALLSITES.csv` 表头 1 行 + 数据行 **37 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex（无地址行不硬填、不留 `??`，在 note 说明）；**22 有地址全部唯一，0 重复，15 无地址行**（脚本行/汇总行/修正项无原生地址，已在 scope/note 说明）；`file`/`line` 由 DWARF `addr2line -f -C -e game/POSTAL 2/System/postal2-bin` 实际结果分列填入，DWARF 无源码行时 file/line 为空并在 note 说明；scope 列分布：`binary_native_exporttravel` 4、`binary_native_trigger_chain` 12、`binary_native_tick_section2` 8、`binary_native_periodic_rejudge` 2、`binary_native_btravel_cpf` 3、`script_btravel_cpf` 3、`binary_native_gur` 2、`binary_native_fixup` 3；**分项和 4+12+8+2+3+3+2+3 = 37 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一：声称的调用/分支数与逐条清单行数相等；示例表 +「其余 N 处」加总等于总数。**

---

## 0. 执行摘要（再补做章节 2026-12-20，触发链鉴定）

1. **触发链鉴定（题眼）——前版"断链/不同对象"结论撤回**：
   - **写入侧** `SetClientTravel 0x081d6320`：`CastChecked<UViewport>(UPlayer*)` 后写 **UViewport 字段** `TravelType@0x118`、`TravelURL@0x11c`（FString 12B：Data@0x11c/Count@0x120）、`bTravelItems@0x128`（`0x81d63c7` 等指令实锤；UViewport DWARF 完整定义实扫：TravelType@280/TravelURL@284/bTravelItems@296）。
   - **读取侧** `Tick 0x081dd270`：**PRE-CHECK `0x81dd471-0x81dd4a8`** `GetLevelInfo(GLevel)` + `appStricmp([LevelInfo+0x420]=NextURL or L"", L"")`：NextURL 非空 → **Section 2**（LevelInfo-driven，`0x81dd988`）；NextURL 空 → **Section 1**（Viewport-driven，`0x81dd4c5`）。**两 Section 互斥**。
   - **Section 1**：`Client=[engine+0x30]=UEngine::Client`（DWARF 实锤）→ `Client->Viewports`（TArray<UViewport*> @0x2c，DWARF 实锤）→ `first_viewport=Viewports.Data[0]` → 读 **同一 Viewport** 的 `TravelURL.Count@0x120`/`TravelURL.Data@0x11c`/`bTravelItems@0x128` → `appStricmp(TravelURL, "?RESTART")` 匹配 → RESTART 路径（复制 `GLevel->TravelInfo`，无 ExportTravel）；不匹配且 `bTravelItems != 0` → **ExportTravel 路径**（`0x81dd586-0x81dd58e`）；`bTravelItems == 0` → Browse 路径（无 ExportTravel）。
   - **结论：同一对象（UViewport）、同一字段（TravelURL/TravelType/bTravelItems）。SetClientTravel 写，Tick 读。触发链完全闭合，前版"不同对象/断链"结论撤回。**
2. **「周期性导出」措辞重判**：ExportTravel 是**条件触发**（旅行待处理标志），**非每 Tick 周期触发**。证据：Section 1 条件 `Viewport.TravelURL != "" 且 != "?RESTART" 且 bTravelItems != 0`；Section 2 条件 `LevelInfo.NextURL != "" 且 != "?RESTART" 且 LevelInfo+0x42c bit0 != 0`；**处理后 TravelURL/NextURL 被清空**（`0x81dd641`/`0x81ddb43`），下次 Tick 不再触发除非重新 `SetClientTravel`。
3. **与 Browse vcall 的相对顺序最终判定**：**同一分支内 ExportTravel 先于 Browse**。Section 1：ExportTravel（`0x81dde0b`/`0x81dde30`）→ Browse（`0x81dd631`）；Section 2：ExportTravel（`0x81ddfca`/`0x81ddfe8`）→ Browse（`0x81ddb25`）。**不是互斥，是先后执行**。
4. **Tick 第二对 callsite（`0x81ddfca`/`0x81ddfe8`）**：在 **Section 2 Path B**（LevelInfo.NextURL != "?RESTART" 且 LevelInfo+0x42c bit0 != 0）。守卫：`test BYTE [LevelInfo+0x42c],0x1 @0x81ddee3`。对象集：遍历 `GLevel->Actors`（ULevelBase::Actors @0x2c，DWARF 实锤），沿 Class Super 链找 `APlayerController`（vs `0x86367a4` = APlayerController::PrivateStaticClass，nm 实锤）。导出目标：`[PC+0x268]`（AActor 派生类字段）+ Inventory 链（`[X+0x98]`，AActor::Inventory @0x98 DWARF 实锤）。与第一对差异：第一对在 Section 1（Viewport-driven，导出 `[Viewport->Actor+0x268]` + Inventory）；第二对在 Section 2（LevelInfo-driven，导出每个 APlayerController 的 `[PC+0x268]` + Inventory）。
5. **UPlayer::Actor @ 0x30**：DWARF 完整定义实扫（line 6628050，byte_size=100）：`Actor@48(0x30)`、`Console@52(0x34)`、`InteractionMaster@84(0x54)`。UViewport 继承 UPlayer@0，故 `Viewport+0x30 = Viewport->Actor`（AActor* 指针）。Section 1 ExportTravel 目标 `[Viewport->Actor + 0x268]`（AActor byte_size=0x268，故 +0x268 是派生类首字段，具体名称未验证）。
6. **GUR-043 更新：闭合**。触发链完全坐实（写入侧 SetClientTravel → Viewport 字段；读取侧 Tick PRE-CHECK + Section 1/2 读同一字段；条件触发 + 处理后清空）。前版"部分闭合/断链"结论**撤回**，改为**闭合**。
7. **GUR-061 更新：措辞与证据对齐**。ExportTravel 产物 → TMap → Browse TravelInfo 静态闭合；TravelInv 8 类 + GameState carrier 为库存跨旅行载体；**不宣称"按索引重建/非指针直传"**，仅陈述静态路径显示；指针同一性/守恒仍须运行时。
8. **计数修正**：19 号 CSV scope 算术修正（btravel_cpf 实数 3，前版误写 6；分项和=总数 37）；**var travel 计数更正为单一口径 A=213**（`^\s*var\s+travel\b`，真实声明，分项和=总数；前版 219 口径含 6 条误报，2026-12-20 T20-12 附带修正逐项归类）；address 列 0812eca0 混填行修正（改用 081d693a 主体指令地址）。

---

## 1. 触发链鉴定（任务 1，题眼）

### 1.1 写入侧：SetClientTravel（0x081d6320）

| 项 | 值 | 证据 |
|---|---|---|
| 符号 / 地址 / size | `UGameEngine::SetClientTravel(UPlayer*, wchar_t const*, int, ETravelType)` / `0x081d6320` / `0xf8` | 符号表实锤（nm） |
| DWARF | `Engine/Src/UnGame.cpp:2554` | addr2line 实锤 |
| guard | `0x84792f3 "UGameEngine::SetClientTravel"` `0x81d6341` | 反汇编推断 |
| CastChecked | `CastChecked<UViewport>(UPlayer*) @0x81d6357` → ebx=Viewport | 反汇编推断 |
| 写入字段 | `[Viewport+0x118]=TravelType`（4th param）；`[Viewport+0x11c]=TravelURL`（2nd param FString Data）；`[Viewport+0x120]=0`（TravelURL.Count reset）；`[Viewport+0x128]=bTravelItems`（3rd param）`@0x81d63c7` | 反汇编推断 |

**UViewport 字段 DWARF 实锤**（完整定义 line 2181900，byte_size=392）：
- `TravelType @ 280 (0x118)`
- `TravelURL @ 284 (0x11c)`（FString，byte_size=12：Data@0x11c/Count@0x120/...@0x124）
- `bTravelItems @ 296 (0x128)`
- `CurrentTime @ 300 (0x12c)`

**UPlayer::Actor @ 0x30**（DWARF 完整定义 line 6628050，byte_size=100）：`Actor@48(0x30)`、`Console@52(0x34)`、`InteractionMaster@84(0x54)`。UViewport 继承 UPlayer@0，故 `Viewport+0x30 = Viewport->Actor`（AActor*）。

### 1.2 读取侧：Tick PRE-CHECK 与两 Section

**PRE-CHECK（`0x81dd471-0x81dd4a8`）**：
```
edx = [ebx+0x110] = GLevel (ULevel*)
GetLevelInfo(GLevel) -> LevelInfo
edi = [LevelInfo+0x424] = NextURL.Count
if Count != 0: edx = [LevelInfo+0x420] = NextURL.Data
else: edx = L""
appStricmp(NextURL.Data or L"", L"")
if NextURL != "" -> jne 0x81dd988 (Section 2, LevelInfo-driven)
if NextURL == "" -> fall through 0x81dd4c5 (Section 1, Viewport-driven)
```
**两 Section 互斥**，由 `LevelInfo.NextURL` 空/非空决定。

### 1.3 Section 1（Viewport-driven，`0x81dd4c5`）

```
edx = [ebx+0x30] = UEngine::Client (UClient*)          // 0x81dd4c5
if (!edx) skip
esi = [edx+0x30] = Client->Viewports.Count             // 0x81dd4d0
if (esi <= 0) skip
eax = [edx+0x2c] = Client->Viewports.Data              // 0x81dd4db
edx = [eax] = first UViewport*                         // 0x81dd4de
ecx = [edx+0x120] = Viewport->TravelURL.Count          // 0x81dd4e5
if (ecx != 0) eax = [edx+0x11c] = TravelURL.Data       // 0x81ddd98
else eax = L""
appStricmp(TravelURL.Data or L"", L"")                 // 0x81dd4f3
if (TravelURL == "") -> je 0x81dd720 (skip, no travel) // 0x81dd505
// TravelURL non-empty: travel pending
edi = first UViewport*                                 // 0x81dd511 (re-read)
// init local TMap [ebp-0xa0], [ebp-0xe0] = TMap addr
edx = [edi+0x120] = TravelURL.Count                    // 0x81dd559
if (edx != 0) eax = [edi+0x11c] = TravelURL.Data
else eax = L""
appStricmp(TravelURL.Data or L"", "?RESTART" 0x847ac58) // 0x81dd579
if (TravelURL == "?RESTART") -> je 0x81dde98 (RESTART path: copy GLevel->TravelInfo, no ExportTravel)
esi = [edi+0x128] = Viewport->bTravelItems             // 0x81dd586
if (bTravelItems != 0) -> jne 0x81ddda8 (ExportTravel path)
// else fall through 0x81dd594 (Browse path, no ExportTravel)
```

**ExportTravel 路径（`0x81ddda8`）**：
```
Logf(GLog, "Export travel for: %s", ...)               // 0x81dddda fmt 0x847a380
FStringOutputDevice outdev([ebp-0x5c], vptr 0x84664b8) // 0x81dddf2
eax = [edi+0x30] = Viewport->Actor (UPlayer::Actor)    // 0x81dddf9
edx = [eax+0x268] = [Actor+0x268] (派生类字段)         // 0x81dddfc
ExportTravel(outdev, [Actor+0x268])                    // 0x81dde0b call 0x81d6860
// Inventory 链循环
esi = [[Actor+0x268]+0x98] (Inventory 头)              // 0x81dde19
while (esi) {
    ExportTravel(outdev, esi)                          // 0x81dde30
    esi = [esi+0x98] (NextInventory)                   // 0x81dde35
}
// 产物存入 TMap
TMap.Set(key=Viewport 0x284/0x288, value=outdev 输出)  // 0x81dde7c
// 跳回 Browse 路径
goto 0x81dd59d                                         // 0x81dde93
```

**Browse 路径（`0x81dd594`）**：
```
// 构造 FURL, TMap=[ebp-0xe0], FString&
esi = [eax+0xd8] = Browse vtable+0xd8                  // 0x81dd5c9
call esi                                               // 0x81dd631 Browse(this, FURL, TMap, FString&)
// 清理
[Viewport+0x11c] = L"" (TravelURL 清空)                // 0x81dd641
```

### 1.4 Section 2（LevelInfo-driven，`0x81dd988`）

**Path A（NextURL == "?RESTART"，fall through `0x81dda20`）**：
```
// 复制 GLevel->TravelInfo 到局部 TMap
eax = [GLevel+0xe0] = ULevel::TravelInfo               // 0x81dda2c
TArray<TMap<...>::TPair>::operator=(local TMap, TravelInfo) // 0x81dda39
// -> common path 0x81dda4f
```

**Path B（NextURL != "?RESTART"，`jne 0x81dded5`）**：
```
GetLevelInfo(GLevel)                                   // 0x81dded5
test BYTE [LevelInfo+0x42c],0x1                       // 0x81ddee3
if (bit0 == 0) -> je 0x81dda4f (common path, no ExportTravel)
// bit0 != 0:
// 复制 GLevel->TravelInfo 到局部 TMap               // 0x81ddef0-0x81ddf1a
// 遍历 GLevel->Actors (ULevelBase::Actors @ 0x2c)
for (i=0; i<Actors.Count; i++) {                      // 0x81ddf1f-0x81ddf40
    actor = Actors.Data[i]                            // 0x81ddf49
    // 沿 [actor+0x24] (Class) Super 链找 APlayerController (vs 0x86367a4)
    if (actor is APlayerController) {                 // 0x81ddf7b-0x81ddf82
        if ([actor+0x3ac] != 0 && [actor+0x268] != 0) { // 0x81ddf82-0x81ddf98
            FStringOutputDevice outdev([ebp-0xa0])    // 0x81ddf9e
            ExportTravel(outdev, [PC+0x268])          // 0x81ddfca
            // Inventory 链循环
            esi = [[PC+0x268]+0x98]                   // 0x81ddfd5
            while (esi) {
                ExportTravel(outdev, esi)             // 0x81ddfe8
                esi = [esi+0x98]
            }
            TMap.Set(...)                             // 0x81de037
            // 清 [PC+0x3ac]->Viewport->TravelURL = L""
            Cast<UViewport>([PC+0x3ac])+0x11c = L""   // 0x81de05c
        }
    }
}
// -> common path 0x81dda55
```

**Common path（`0x81dda4f`/`0x81dda55`）**：
```
GetLevelInfo(GLevel)                                   // 0x81dda4f
Logf(GLog, "Server switch level: %s", ...)             // 0x81dda86 fmt 0x847a350
edi = [eax+0xd8] = Browse vtable+0xd8                  // 0x81ddab1
// 构造 FURL, TMap, FString&
call edi                                               // 0x81ddb25 Browse
[LevelInfo+0x420] = L"" (NextURL 清空)                 // 0x81ddb43
exit                                                   // 0x81ddb6e
```

### 1.5 触发链鉴定结论

| 项 | 写入侧 | 读取侧 | 判定 |
|---|---|---|---|
| 对象 | `CastChecked<UViewport>(UPlayer*)` → UViewport | `UEngine::Client->Viewports.Data[0]` → UViewport | **同一对象（UViewport）** |
| 字段 | `TravelType@0x118`/`TravelURL@0x11c`/`bTravelItems@0x128` | `TravelURL.Count@0x120`/`TravelURL.Data@0x11c`/`bTravelItems@0x128` | **同一字段** |
| 基址来源 | `this`（UGameEngine）→ 1st param UPlayer → CastChecked | `this`（UGameEngine）→ `[this+0x30]`=UEngine::Client → `Client->Viewports[0]` | **同一 UGameEngine this** |
| 元素类型 | UViewport（CastChecked 目标） | UViewport*（TArray<UViewport*> 元素） | **同一类型** |

**结论：同一对象、同一字段、同一基址来源、同一元素类型。触发链完全闭合。前版"不同对象/断链"结论撤回。**

### 1.6 「周期性导出」措辞重判

**条件触发，非周期性**。证据：
- Section 1 触发条件：`Viewport.TravelURL != "" 且 != "?RESTART" 且 Viewport.bTravelItems != 0`
- Section 2 触发条件：`LevelInfo.NextURL != "" 且 != "?RESTART" 且 LevelInfo+0x42c bit0 != 0`
- **处理后清空**：Section 1 `0x81dd641` 清 `Viewport.TravelURL`；Section 2 `0x81ddb43` 清 `LevelInfo.NextURL`
- 下次 Tick 不再触发，除非重新 `SetClientTravel`（Section 1）或脚本设置 `LevelInfo.NextURL`（Section 2）

### 1.7 与 Browse vcall 的相对顺序最终判定

**同一分支内 ExportTravel 先于 Browse**：
- Section 1：ExportTravel（`0x81dde0b`/`0x81dde30`）→ Browse（`0x81dd631`）
- Section 2：ExportTravel（`0x81ddfca`/`0x81ddfe8`）→ Browse（`0x81ddb25`）

**不是互斥，是先后执行**。ExportTravel 产物经 TMap 传给 Browse 作为 TravelInfo 参数。

**跳转路径交代（2026-12-20 补，T20-12 附带修正）**：上表地址数值上 ExportTravel 块位于 Browse 之后（如 Section 1 ExportTravel `0x81dde0b` > Browse `0x81dd631`），易被误读为"先后倒置"。实际为**跨块跳转**，控制流顺序仍是 ExportTravel 先于 Browse：
- **Section 1**：`0x81dd58e jne 0x81ddda8`（bTravelItems≠0 → 进入 ExportTravel 块）；块内 `0x81dde0b`/`0x81dde30` call ExportTravel、TMap Set 后 `0x81dde93 jmp 0x81dd59d`（**跳回** Browse 路径入口，继续到 `0x81dd631` call Browse）。
- **Section 2**：`0x81ddee3 test [LevelInfo+0x42c],0x1`（bit0≠0 → Path B）；Path B 内 `0x81ddfca`/`0x81ddfe8` call ExportTravel、TMap Set、清 TravelURL 后，演员循环出口 `0x81de0a7 jmp 0x81dda55`（**跳回** common path，继续到 `0x81ddb25` call Browse）。

即「`0x81dde0b`→`0x81dd631`」「`0x81ddfca`→`0x81ddb25`」是**跨块跳转非顺序相邻**；前版写法未交代跳转路径，本步补齐。**顺序判定（ExportTravel 先于 Browse）维持不变。**

---

## 2. Tick 第二对 callsite（任务 2）

### 2.1 第二对 callsite 上下文

| 项 | 值 |
|---|---|
| callsite | `0x81ddfca`（ExportTravel 调用 3/4）/ `0x81ddfe8`（ExportTravel 调用 4/4） |
| 所在分支 | **Section 2 Path B**（LevelInfo.NextURL != "?RESTART" 且 LevelInfo+0x42c bit0 != 0） |
| 守卫 | `test BYTE [LevelInfo+0x42c],0x1 @0x81ddee3`（bit0 != 0 才进入） |
| 对象集 | 遍历 `GLevel->Actors`（ULevelBase::Actors @0x2c，DWARF 实锤），沿 Class Super 链找 `APlayerController`（vs `0x86367a4` = APlayerController::PrivateStaticClass，nm 实锤） |
| 导出目标 | `[PC+0x268]`（AActor 派生类字段，AActor byte_size=0x268 故 +0x268 是派生类首字段）+ Inventory 链（`[X+0x98]`，AActor::Inventory @0x98 DWARF 实锤） |
| 设备 | FStringOutputDevice（vptr `0x84664b8`）局部栈缓冲 `[ebp-0xa0]` |
| 场景 | LevelInfo 驱动的旅行切换（"Server switch level"） |

### 2.2 与第一对的差异

| 项 | 第一对（Section 1） | 第二对（Section 2） |
|---|---|---|
| 分支 | Viewport-driven（PRE-CHECK NextURL == ""） | LevelInfo-driven（PRE-CHECK NextURL != ""） |
| 触发条件 | `Viewport.bTravelItems != 0` | `LevelInfo+0x42c bit0 != 0` |
| 对象集 | 单个 first_viewport 的 `[Viewport->Actor+0x268]` + Inventory | **每个 APlayerController** 的 `[PC+0x268]` + Inventory |
| 导出目标基址 | `[Viewport->Actor + 0x268]`（UPlayer::Actor @0x30） | `[PC + 0x268]`（APlayerController，Class Super 链匹配） |
| 设备 | `[ebp-0x5c]` FStringOutputDevice | `[ebp-0xa0]` FStringOutputDevice |
| 场景 | Viewport 旅行（ClientTravel 直接触发） | LevelInfo 旅行切换（NextURL/Server switch） |
| Browse 调用 | `0x81dd631` | `0x81ddb25` |
| 清理 | `[Viewport+0x11c]=L""`（`0x81dd641`） | `[LevelInfo+0x420]=L""`（`0x81ddb43`）+ `[PC+0x3ac]->Viewport->TravelURL=L""`（`0x81de05c`） |

### 2.3 LevelInfo+0x42c bit0 含义

`LevelInfo+0x42c` 是 `NextURL`（FString @0x420，12B，ends @0x42c）之后的**未命名标志字段**（DWARF 无命名成员；ALevelInfo byte_size=1088，NextSwitchCountdown@0x430）。**setter 未在原生代码定位**（实扫范围：全 ELF `mov/or/and BYTE PTR [reg+0x42c]` 无命中；`0x81a1470` 是 APawn::PostNetReceive 非 ALevelInfo）。**含义未验证**（可能是旅行待处理标志或类似）。

---

## 3. 计数与修正收尾（任务 3）

### 3.1 19 号 CSV scope 算术修正

- **btravel_cpf 实数 3**（前版误写 6）：`binary_native_btravel_cpf` 3 行（CPF_Travel 全扫 16 处 / SpawnPlayActor 0x81f3431 / test DWORD+bt 0 处）+ `script_btravel_cpf` 3 行（var travel 计数 / 分布 / bTravel 脚本点）。
- **分项和=总数**：4+12+8+2+3+3+2+3 = 37 = 总数据行。

### 3.2 var travel 计数（2026-12-20 更正为单一口径）

**前版**用 219（`^\s*var\s+.*\btravel\b`）为总数、213 为分布和，差异 6 处标"未归类"。**本步（T20-12 附带修正）更正为单一口径**：

- **采用口径 A**：`^\s*var\s+travel\b`（`var travel` 后紧跟类型）= **213**，为真实 `var travel <type>` 声明，无误报。
- 分布（按包，口径 A）：Postal2Game 145 / Inventory 31 / Engine 11 / Postal2Holidays 6 / BasePeople 5 / AWPStuff 5 / GameTypes 3 / AWInventory 3 / EDStuff 2 / Postal2Extras 1 / P2R 1 = **213**（**分项和 = 总数**）。
- **前版 219 口径 B**（`^\s*var\s+.*\btravel\b`）= 213 + **6 条误报**，逐项归类（均非真实 travel 标记）：
  1. `FPSGame/Classes/FPSGameState.uc:28` — travel 在行尾注释（`// ... as I travel`）
  2. `FPSGame/Classes/FPSGameState.uc:56` — travel 在行尾注释
  3. `Inventory/Classes/DonutInv.uc:21` — `var /*travel*/ array<...>`（travel 被块注释掉）
  4. `Postal2Game/Classes/P2GameInfoSingle.uc:182` — travel 在行尾注释
  5. `Postal2Game/Classes/P2Pawn.uc:52` — `var (PawnAttributes) travel float Armor;`（travel 在类别括号内，非 travel 标记）
  6. `Postal2Game/Classes/P2Screen.uc:41` — `var bool bTraveling;`（bTraveling 含 "travel" 子串，非标记）
- **与静态审计 223 的差异**：审计口径为 `var ... travel ...`（任意位置，含注释/标识符误报），且审计自身报告 223 而明细文件 `rebuild/travel_native_detail.md` 实数 225（审计内部不一致）。本步口径 A=213 与审计 223 差 10，差异来源 = 审计含注释/标识符误报 + 审计 223/225 自身不一致。**本步采用 213 为单一权威计数。**

### 3.3 address 列 0812eca0 混填行修正

前版 19 CSV 行 address=0812eca0（TFieldIterator::IterateToNext）是被调函数地址非主体指令地址；**已修正为 081d693a**（call 指令地址，`Engine/Src/UnGame.cpp:2530`）。

### 3.4 18 号 CSV 附带修正剩余行

前版已修 1 行（行 5 address 08126c00→081f2d06）。本步确认其余修正项（拒收日志 fmt 互换、SpawnActor 直接 call 计数、TravelPostAccept 类数、TravelInv 8 类、第二处 SpawnPlayActor 时序）已在 T20-08 报告落地（见第 13 步首版 §6）；18 CSV 无需额外改动。

---

## 4. GUR 收尾更新（任务 4）

### 4.1 GUR-043：闭合

**触发链完全坐实**：
- 写入侧：`SetClientTravel 0x081d6320` 写 UViewport `TravelType@0x118`/`TravelURL@0x11c`/`bTravelItems@0x128`
- 读取侧：Tick PRE-CHECK `0x81dd4a8` 决定 Section 1/2 互斥；Section 1 读同一 Viewport 字段（`bTravelItems` 触发 ExportTravel）；Section 2 读 `LevelInfo.NextURL`+`0x42c bit0` 触发
- **同一对象（UViewport）、同一字段、同一基址来源（UGameEngine this）、同一元素类型（UViewport*）**
- 条件触发 + 处理后清空（非周期性）

**前版"部分闭合/断链"结论撤回，改为闭合。**

### 4.2 GUR-061：措辞与证据对齐

- ExportTravel 产物 → TMap → Browse TravelInfo **静态闭合**
- TravelInv 8 类 + GameState carrier 为库存跨旅行载体
- **不宣称"按索引重建/非指针直传"**，仅陈述静态路径显示
- 指针同一性/守恒**仍须运行时**
- `LevelInfo+0x42c bit0` 含义未验证（setter 未定位）

### 4.3 GUR-009/010/047/050

沿用第 11 步结论（静态清单闭合/主干闭合/保留/未验证）。

---

## 5. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 37（4+12+8+2+3+3+2+3） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 22 有地址 / 22 唯一 / 0 重复 / 15 无地址 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 4+12+8+2+3+3+2+3 = 37 = 37 | ✅ |
| 触发链鉴定 | 同对象/不同对象+依据 | §1.5（**同一对象同一字段**，DWARF+指令级依据） | ✅ |
| 前版"断链"结论 | 撤回或证实 | **撤回**（触发链完全闭合） | ✅ |
| 「周期性」重判 | 据守卫重判 | §1.6（**条件触发，非周期性**） | ✅ |
| 与 Browse 顺序 | 最终判定 | §1.7（**同一分支内 ExportTravel 先于 Browse**） | ✅ |
| Tick 第二对 callsite | 完整上下文 | §2（Section 2 Path B，APlayerController 迭代） | ✅ |
| 两 Section 关系 | 互斥/顺序 | §1.2（**互斥**，PRE-CHECK NextURL 空/非空决定） | ✅ |
| scope 算术 | 分项和=总数 | §3.1（37=37） | ✅ |
| var travel 计数 | 单一口径，分项和=总数 | §3.2（口径 A=213，分项和=总数；前版 219 含 6 误报已归类，2026-12-20 更正） | ✅ |
| address 列 0812eca0 | 修正 | §3.3（改用 081d693a） | ✅ |
| GUR-043 | 更新判定 | §4.1（**闭合**） | ✅ |
| GUR-061 | 措辞对齐 | §4.2（不宣称"按索引重建/非指针直传"） | ✅ |
| 运行时未写成已验证 | 是 | 所有导出集/触发时序/对象身份/` .usa` 均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/NATIVE_EXPORTTRAVEL_REPORT.md` + `19_*.csv` | ✅ |

---

## 6. 运行时边界（必须写明，不得省略）

1. `ExportTravel` 运行时实际导出集（哪些属性被导出）**未验证**；静态判定（bTravel `0x81d68c1` + CPF_Travel `0x81d696c`）已给指令级证据。
2. `LevelInfo+0x42c bit0` 含义**未验证**（setter 未在原生代码定位；实扫范围：全 ELF `mov/or/and BYTE PTR [reg+0x42c]` 无命中）。
3. `[Actor+0x268]` / `[PC+0x268]` 派生类字段具体名称**未验证**（AActor byte_size=0x268，+0x268 是派生类首字段；APawn/APlayerController 完整定义未在 DWARF 中找到）。
4. `GUR-061` 跨层指针同一性/守恒、`bLoadedSavedGame` 实际取值**未验证**；ExportTravel 产物 → Browse TravelInfo 静态闭合。
5. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 7. 结论

1. **触发链鉴定（题眼）**：**同一对象（UViewport）、同一字段（TravelURL/TravelType/bTravelItems）、同一基址来源（UGameEngine this）、同一元素类型（UViewport*）**。SetClientTravel 写，Tick 读。**触发链完全闭合。前版"不同对象/断链"结论撤回。**
2. **「周期性」重判**：**条件触发，非周期性**。Section 1 条件 `bTravelItems != 0`；Section 2 条件 `LevelInfo+0x42c bit0 != 0`；处理后 TravelURL/NextURL 清空。
3. **与 Browse 顺序**：**同一分支内 ExportTravel 先于 Browse**（Section 1 `0x81dde0b`→`0x81dd631`；Section 2 `0x81ddfca`→`0x81ddb25`）。**跳转路径交代（2026-12-20 补）**：此二箭头为跨块跳转——Section 1 ExportTravel 块尾 `0x81dde93 jmp 0x81dd59d` 跳回 Browse 路径；Section 2 Path B 演员循环出口 `0x81de0a7 jmp 0x81dda55` 跳回 common path。地址数值上 ExportTravel 块在 Browse 之后，但控制流先 ExportTravel 后 Browse，顺序判定不变。
4. **Tick 第二对 callsite**：Section 2 Path B（LevelInfo-driven），遍历 GLevel->Actors 找 APlayerController，导出 `[PC+0x268]` + Inventory。
5. **GUR-043**：**闭合**（触发链完全坐实）。**GUR-061**：措辞与证据对齐（不宣称"按索引重建/非指针直传"）。
6. **计数修正**：scope 分项和=37=总数；**var travel 计数更正为单一口径 A=213**（分项和=总数；前版 219 含 6 误报，2026-12-20 T20-12 附带修正逐项归类）；address 列 0812eca0 修正为 081d693a。

---

**提交信息：** `Add T20-10 trigger chain identification with SetClientTravel-Tick same-object-same-field confirmation (step 13 re-do); native/19_NATIVE_EXPORTTRAVEL_CALLSITES.csv + native/NATIVE_EXPORTTRAVEL_REPORT.md; withdraw previous broken-link claim`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
