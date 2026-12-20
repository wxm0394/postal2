# 第 11 步（T20-05）SaveGame 触发/删档与 SaveResult 语义（自包含，补做章节 2026-12-19）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `9876a8eb`（第 10 步 T20-04 UObject 加载与对象身份解析）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_SAVEGAME_TRIGGER_REPORT.md` + `native/17_NATIVE_SAVEGAME_TRIGGER_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写 `.usa` 文件内容、未发起网络连接，未下载任何工具。只分析“写这些文件的代码”。  
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量）、`反汇编推断`（指令推导）、`未验证`（.usa 实际字节/运行时时序/flag 名称/对象同一性）。**静态路径存在 ≠ 运行时对象身份已验证；运行时未验证不得写成已证。**  
**尾部署名：** amend 前 SHA 见文末，实际 HEAD 以 `git log -1 --format=%H` 为准。

---

## 0. CSV 对账（列语义写死）

`native/17_NATIVE_SAVEGAME_TRIGGER_CALLSITes.csv` 表头 1 行 + 数据行 **132 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex（无地址行不硬填、不留 `??`，在 note 说明）；**98 有地址全部唯一，0 重复，34 无地址行**；`file`/`line` 由 DWARF `addr2line -f -C -e game/POSTAL 2/System/postal2-bin` 实际结果分列填入，DWARF 无源码行（rodata 常量/守卫串、vtable 符号、个别指令）时 file/line 为空并在 note 说明；scope 列区分 `binary_native_*`（原生）与 `script_*`（脚本）。**同一计数全文统一：声称的调用/分支数与逐条清单行数相等；示例表 +「其余 N 处」加总等于总数。**  
程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。

与首版旧表对账：旧表 45 行（1 表头+44 数据）/ 27 有地址 / 24 唯一 / 3 重复（`081d6420`、`081d6483`、`081d67af`）/ 17 无地址，含假地址 `0828a0a0`/`0828a0e7`/`0828a000` 与错误映射/占位符；新表整表重写，不新建 17b；旧假地址均已证伪或替换（见 §2.4、§3.3）。

---

## 1. 执行摘要

1. **SaveGame 触发链（脚本 → 原生）**：脚本侧 `P2GameInfoSingle.SaveGame(slot)`（`rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:1238`）内部裸调用 `ConsoleCommand("SaveGame "$Slot)`（`1296`），this=GameInfo Actor，走 **`AActor::execConsoleCommand 0x08280840` → `XLevel->Engine` vtable+0x80 → `UGameEngine::Exec 0x081d5110`**，**不是 APC 路径**；APC 桩（如 `1255` `GetPlayer().ConsoleCommand("ResetSmoothingOnSave")`）优先 UPlayer::Exec，空回退 Engine Exec；UInteraction 桩（菜单/UI）经 `UInteractionMaster::Exec`→`UViewport::Exec`→`UPlayer::Exec`，返回 int 直接写 Result。`"SAVEGAME"` 常量 `0x847a6d4` 在 `UGameEngine::Exec` 内 `ParseCommand` 匹配，大小写不敏感前缀+边界拒绝字母/数字，仅首字符数字检查后 `appAtoi`，**无范围守卫**；间接调用 `call *%esi @0x81d5b55`（vtable+0xe0 = `SaveGame 0x081d6420`），**无直接 `call 0x081d6420` (0 处)**；`UGameEngine::Exec` SAVEGAME 分支恒返 1，**SaveGame 结果不入 eax，仅以 `"1"/"0"` 经 `Logf` 写 FStringOutputDevice**。链上每一跳地址均已列入 CSV，运行时对象身份/顺序未验证。

2. **SaveGame 本体（`UGameEngine::SaveGame 0x081d6420`）**：size `0x438`，DWARF `Engine/Src/UnGame.cpp:2809`（首版 `2787`、`0x440` 错误）。2 参（`this`, `Slot`），返回 bool（`[esp+0x1c]`，无 byte 截断）。PreSaveGame sweep（`0x81d6483` FindFunctionChecked `ENGINE_PreSaveGame 0x86371b0`；`0x81d649f` `call *%ebp` ProcessEvent，遍历 `GLevel->[+0x30]`，守卫 `actor!=0`）→ 文件名 `GSys->Path() + "%s/Save%i.usa"`（fmt `0x847a6e6` @`0x81d6504`，`appSprintf @0x81d6513`）→ 槽位判定 `0x14/0x15/0x16` 分别写 `LevelInfo+0x3d4=5/6/7`（其余写 2，**不是范围守卫/拒绝保存**）→ `SavePackage(Flags=0)` `@0x81d65e5` 无对象遍历 → 多槽备份循环（`j<LevelInfo+0x3d0`，`GFileManager->Copy` vtable+0x10 `@0x81d669f`，返回值不检查）→ 成功置 `[esp+0x1c]=1` @`0x81d66bf`，失败 `SavePackage` 返0 → `@0x81d67f8` 置0 → 公共尾部 → `mov 0x1c(%esp),%eax @0x81d67df` 返 0/1。PostSaveGame sweep（`ENGINE_PostSaveGame 0x86371a4` @`0x81d67cf`）→ Mover 重置 → `LevelInfo+0x3d4=0 @0x81d674c` → `FMemCache::Flush @0x81d677a`。**直接调用者 0 处**（vtable+0xe0 有符号但无有效 engine 调用者）。

3. **DeleteSave 删档链**：`AGameInfo::execDeleteSave 0x0827d0b0`（size `0x13f`，DWARF `Engine/Src/UnScript.cpp:2904`）**本体即自身内联，无独立委派**。首参 FFrame 解包 int Slot（`call *%eax @0x827d11d` 写 `[esp+0x1c]`），`cmpb $0x42` 第二实参丢弃（`@0x827d128`），**无槽位守卫、无循环、无失败日志**。取 `GSys 0x8598c34` path，`appSprintf` fmt `0x848e72a` `L"%s\Save%i.usa"`（反斜杠）@`0x827d14f`，`call *0x10(%edx)` → `GFileManager->Delete`（vtable+0x10）@`0x827d17d`，写 Result `mov 0x838(%esp),%edx; mov %eax,(%edx) @0x827d187`。**仅删除单个 `%s\Save%i.usa`，不碰 `Game%i.usa`/`Save%i%i.usa`；** `FFileManagerUnix::Delete 0x0811ffa0`（size `0x14c`，DWARF `Core/Inc/FFileManagerUnix.h:524`）→ 唯一 `unlink@plt 0x810af80 @0x8120073`。脚本侧唯一调用 `MenuLoadSave.uc:374` `GetGameSingle().DeleteSave(SlotNo)`。08 注册表 `AGameInfo` 行 slot 0，callsite `0811268a`，ptr `0x0855a604`。

4. **证伪首版**：`0x0828a0a0` **不属** DeleteSave，而是 `USkeletalMeshInstance::GetBoneCoords`（size `0x4e1`，DWARF `Engine/Src/UnSkeletalMesh.cpp:1931` 起，`0x0828a0a0` 在行 1956，`0x0828a000` 行 1952）；`0x0828a0e7` 属 `FMatrix::TransformFPlane` `Core/Inc/UnMath.h:3690`；`0x0828a000` 行 1952。首版“接收命令字符串/参数解析/调用 `0x0828a0a0`/unlink remove/同 SaveGame 格式/槽位守卫”全部错误，已更正。

5. **SaveResult / ConsoleCommand 返回值语义（GUR-010 C1）**：`execConsoleCommand` 返回 bool 写回脚本 `Result`；`SaveGame` 本体返回 bool；**Exec 分发恒返1、SaveGame 结果不入 eax；AActor/APC 正常路径无显式 eax 写回，脚本返回值来自 Result 槽（FString）；UInteraction 直接 `mov %eax,(%edi)` 写 int Result @`0x81e8ba8`，Master==0 不写 Result，Viewport 缺失时 `UInteractionMaster::Exec` 返0，不等价 SaveGame 成败。** 脚本 `P2GameInfoSingle.uc:1296` `SaveResult = bool(ConsoleCommand("Save Game "$Slot))` 经 `execStringToBool 0x0813e000`（`"True"`/GTrue→1，`"False"`/GFalse→0，否则 `appAtoi`）得到与 SaveGame 返回值一致的 bool。**C1 静态闭合前提：ULevel::Exec 5 个 ParseCommand 与 KExecCommand（未知命令返0）、UPlayer::Exec 9 路 ScriptConsoleExec（仅 `0x85941e8`!=0 且找到带 `0x2` 标志 UFunction 才返1）对 `"SaveGame ..."` 全返0 后落入 `UGameEngine::Exec`；运行时未验证。**

6. **PreSaveGame/PostSaveGame 属性交换（GUR-009）**：原生 sweep 派发 `ProcessEvent(actor, FindFunctionChecked(ENGINE_Pre/PostSaveGame))`（`ENGINE_PreSaveGame 0x86371b0`、`ENGINE_PostSaveGame 0x86371a4` 均为 4B B FName 全局符号，非字符串也非 FName 表索引），遍历 `GLevel->[+0x30]`，守卫 `actor!=0`；`FindFunctionChecked` 运行时解析脚本事件（非固定 vtable 槽位），`ProcessEvent` 经 actor vptr+0x14（`AActor::ProcessEvent 0x0818c4b0`）。脚本命中 4 类 Pre：`Actor.uc:1273-1284`（SaveAnim/SaveFrame/SaveRate，声明 561-563）、`PlayerController.uc:405-410`（PlayerInput/CheatManager=None，声明 149-152 transient）、`P2Pawn.uc:3680-3693`（KParams/KParamsTrans，声明 249 transient）、`ElephantController.uc:185-189`（Super+仅 log，无字段交换）；`PropAnimated.uc:50-66` 仅注释块，无有效实现。Post 有效 3 类：`Actor.uc:1288` 空桩、`PlayerController.uc:413-420`（PlayerInput==None→InitInputSystem；NM_Standalone→AddCheats）、`P2Pawn.uc:3696-3704`（KParamsTrans 回写）。**静态属性交换清单闭合，运行时 C5 未验证。**

7. **autosave/day 交互（GUR-050）**：脚本 `AUTOSAVE_SLOT=21`（`QUICKSAVE_SLOT=20`、`CHECKPOINT_SLOT=19`，行 22-24）。触发源实扫：`ReadyForSave` 1477-1498（1486 `bDoAutoSave`→1488 `SaveGame(AutoSaveSlot,true)`）、`PostTravel` 2213-2229（2223 条件→2226 `AutoSaveSlot=21`→2228 `bForcedAutoSave=true`）、`TryQuickSave` 1411 / `TryCheckpointSave` 1430 / `TryAutoSave` 1450、`P2Player.uc` exec QuickSave 1404-1418、`MoreGame/Classes/Checkpoint.uc:17` (`bDoAutoSave=True`; `ReadyForSave`)、`GameTypes/Classes/Checkpoint.uc:43-48` 与 `ACTION_SaveGame.uc:16-30` 分发。`DayTrigger.uc` 37 行 **无 save 触发**（仅 25-32 Event）；`*Errand*.uc` **0 命中**；5 `.upkg` 未解包仅二进制 grep 无命中。**Engine 级无直接 SaveGame 调用者（vtable+0xe0 0 处），autosave 完全由脚本驱动，触发源链路维持未验证。**

8. **附带修正 14/16 报告计数**：14 CSV 实测 83 数据行 / 77 有地址 / 77 唯一 / 0 重复 / 6 无地址；16 CSV 实测 108 数据行 / 92 有地址 / 92 唯一 / 0 重复 / 16 无地址；对应报告行已同步（详见 §7）。

---

## 2. SaveGame 触发链与三个 execConsoleCommand 桩（任务 1）

### 2.1 脚本侧入口全清单（与 CSV `script_SaveGame_*` 对账）

| # | 类型 | 文件:行 | 代码片段 | 说明 |
|---|---|---|---|---|
| 1 | 声明 | `Postal2Game/Classes/P2GameInfoSingle.uc:1238` | `function bool SaveGame(int Slot, bool bShowMessage)` | 封装函数，SaveResult 局部 bool |
| 2 | 调用 | `Postal2Game/Classes/P2GameInfoSingle.uc:1296` | `SaveResult = bool(ConsoleCommand("SaveGame "$Slot));` | **裸调用 this=GameInfo Actor → AActor 桩，非 APC**（C1 唯一 SaveResult_bool_cast） |
| 3 | 调用 | `Postal2Game/Classes/P2GameInfoSingle.uc:1411` | `if(SaveGame(QUICKSAVE_SLOT, true))` | TryQuickSave，QUICKSAVE_SLOT=20（首版误写 Slot=14 已更正） |
| 4 | 调用 | `Postal2Game/Classes/P2GameInfoSingle.uc:1430` | `if(SaveGame(CHECKPOINT_SLOT, true))` | TryCheckpointSave，CHECKPOINT_SLOT=19（首版误写 Slot=15 已更正） |
| 5 | 调用 | `Postal2Game/Classes/P2GameInfoSingle.uc:1450` | `if(SaveGame(AUTOSAVE_SLOT, true))` | TryAutoSave，AUTOSAVE_SLOT=21（首版误写 Slot=16 已更正） |
| 6 | 调用 | `Postal2Game/Classes/P2GameInfoSingle.uc:1488` | `SaveGame(AutoSaveSlot, true);` | ReadyForSave，AutoSaveSlot 外部获取 |
| 7 | 调用 | `Shell/Classes/MenuSave.uc:71` | `if(GetGameSingle().SaveGame(aiSlotOrder[i], false))` | Menu 逐槽保存 |
| 8 | 调用 | `Shell/Classes/ShellMenuCW.uc:1406` | `psg.SaveGame(psg.MostRecentGameSlot, true);` | 最新槽保存 |
| 9 | 独立语句 | `Engine/Classes/PlayerController.uc:1964` | `ConsoleCommand("SaveGame 9");` | PlayerController.QuickSave，忽略返回值 |

常量：`QUICKSAVE_SLOT=20` (行 22) / `AUTOSAVE_SLOT=21` (行 23) / `CHECKPOINT_SLOT=19` (行 24)。原生 SaveGame 仅对 `0x14=20`/`0x15=21`/`0x16=22` 分别写 `LevelInfo+0x3d4=5/6/7`，**脚本 19 不匹配原生 22**（静态观察，运行时未验证）。

### 2.2 三个 execConsoleCommand 桩完整反汇编

| 桩 | 地址 | size | DWARF | 守卫字符串 | 证据等级 |
|---|---|---|---|---|---|
| `AActor::execConsoleCommand` | `0x08280840` | `0x1e1` | `Engine/Src/UnScript.cpp:121` | `0x848dffe="UObject::execConsoleCommand" @0x8280863` | 符号表实锤+反汇编推断 |
| `APlayerController::execConsoleCommand` | `0x081beca0` | `0x1ea` | `Engine/Src/UnController.cpp:180` | `0x847250c="APlayerController::execConsoleCommand" @0x81becc7` | 符号表实锤+反汇编推断 |
| `UInteraction::execConsoleCommand` | `0x081e8b00` | `0x139` | `Engine/Src/UnInteraction.cpp:34` | **无 guard** | 符号表实锤+反汇编推断 |

**栈布局与参数拆箱（三者共性）：** `[esp+0x50]=this`（AActor/APC ebp；UInteraction edi）、`[+0x54]=FFrame(ebx)`、`[+0x58]=Result`（AActor esi、APC edi、UInteraction 直接 int 写回）。首参经 `call *%eax`（`FFrame::Step`，`Core/Inc/UnScript.h:132`）拆箱，`GNatives 0x85995c0`；`cmpb $0x42,0x1(%eax)` 命中时第二实参求值后**丢弃**（`[esp+8]=0` 回主流），非 0x42 路径相同。

**逐指令关键点：**

- **AActor** `0x8280840`：空串 FString ctor `L"" 0x845d680 @0x82808e2`；`FStringOutputDevice` vptr `0x84664b8 @0x82808ef`；`[esp+0x50]` this→`+0x84=XLevel @0x82808f7`→`+0x40=Engine @0x8280903`→`mov (%edx),%eax`→`mov 0x80(%eax),%ecx @0x8280908`（vtable+0x80 = `UGameEngine::Exec`）；`cmovne` 选参串 `@0x8280913`；`call *%ecx @0x8280923`；读输出 `@0x8280925/28/30`、比较 `@0x8280935`；不等时 strlen/清 len/cap/`FArray::Realloc @0x8280956`/`memcpy@plt @0x8280971`；相等跳 `0x8280976`；析构 `@0x8280981/989`、guard-- `@0x828098e`、ret `@0x828099c`。**正常路径不写 eax**，异常 `0x82809f0+`。
- **APlayerController** `0x81beca0`：首参 call `@0x81bed22`；`cmpb $0x42 @0x81bed2d` 命中 `0x81bede0` 第二参 call `@0x81bee14` 回 `0x81bed37`；先 `FString::operator=(Result,L"" 0x845d680) @0x81bed42`（Result 先清空）；`FString` ctor `@0x81bed56`；vptr `0x84664b8 @0x81bed61`；`Player=[this+0x3ac] @0x81bed5b`；非空 `mov (%eax),%edx @0x81bed71`→`mov 0x6c(%edx),%ecx @0x81bed77`（vtable+0x6c = `UPlayer::Exec`）→`call *%ecx @0x81bed95`（this=Player）；为空 `XLevel=[this+0x84] @0x81bee20`→`Engine=[+0x40] @0x81bee2a`→vptr `@0x81bee33`→`+0x80 @0x81bee35`→`call *%ecx @0x81bee50`；统一 `0x81bed97` 取输出串，`FString::operator= Result @0x81bedae`；析构 `@0x81bedbe/c6`、guard-- `@0x81bedcb`、ret `@0x81bedd9`。**正常路径不写 eax。**
- **UInteraction** `0x81e8b00`：**无 guard**；`[esp+0x30]=this(edi)`、`[+34]=FFrame(ebx)`、`[+38]=Result`；局部 `+0x14/+18/+1c` 清零；首参 call `@0x81e8b5e`；`cmpb $0x42 @0x81e8b69` 命中 `0x81e8bc0` 第二参 call `@0x81e8bf0` 回 `0x81e8b6f`；`Master=[this+0x30] @0x81e8b6f`，Master==0→`0x81e8c10` 取 `GWarn 0x8598c48`、`Logf` fmt `0x847f6e8 @0x81e8c20`→跳 `0x81e8baa` **跳过 Result 写回**；Master!=0 取 `ViewportOwner=[this+0x2c] @0x81e8b7a`，非空 `outdev=+0x28 @0x81e8b81`，空则 `Master+0x28 Client @0x81e8c00`→`Client+0x2c Viewports.Data @0x81e8c03`→首 `UViewport*` `@0x81e8c06`→`+0x28 @0x81e8c08`；`call UInteractionMaster::Exec 0x81e9b10 @0x81e8b9f`；`mov 0x38(%esp),%edi @0x81e8ba4; mov %eax,(%edi) @0x81e8ba8` **直接写 int Result**；析构 `@0x81e8bad`、ret `@0x81e8bb8`。

**三者差异：** AActor/APC 的 Result 为 FString，经 outdev 串写回（比较/重分配/memcpy），正常路径不写 eax；UInteraction 的 Result 为 int，直接 `mov %eax,(%edi)` 写 dword，Master==0 时不写 Result；APC 优先 `UPlayer::Exec`（Player vtable+0x6c），空回退 `UGameEngine::Exec`（Engine vtable+0x80）；AActor 直连 `XLevel->Engine` vtable+0x80。

### 2.3 Exec 命令分发逐跳（地址+指令要点）

```
execConsoleCommand (AActor 0x08280840 / APC 0x081beca0 / UInteraction 0x081e8b00)
    ↓ 参数拆箱 Cmd="SaveGame <slot>"；cmpb 0x42 第二参丢弃
    ↓ AActor: XLevel->Engine vtable+0x80 → UGameEngine::Exec 0x081d5110
    ↓ APC:   Player vtable+0x6c → UPlayer::Exec 0x08243960；空回退 Engine vtable+0x80
    ↓ UI:    Master→UInteractionMaster::Exec 0x081e9b10 → UViewport::Exec 0x081ae4a0
```

**`UViewport::Exec 0x081ae4a0`（size `0xe28`，guard `0x8470b6f @0x81ae4c6`）：** `0x81af117` `movl $0x8470eec,L"EXEC",0x4(%esp)` → `ParseCommand(&stream,L"EXEC") @0x81af122`；**命中（jne 0x81af17a）→ `ParseToken 0x8147b10` → `UViewport::ExecMacro 0x81ade80 @0x81af1bb` → 回 `0x81ae4fa` 返1**；**未命中**→ `0x81af12b` 取 `[ebx+0x34]`（对象非空）→ vptr+0x58 `ScriptConsoleExec(this=[ebx+0x34], Cmd=0xc(%ebp), Ar=esi, Executor=[ebx+0x30]+0x268) @0x81af14f`，非0→返1 `@0x81af154`；否则 `0x81af15a` 调 `UPlayer::Exec(this=ebx, Cmd, Ar) @0x81af168`，`test eax; setne; movzbl @0x81af16d-172` 返0/1（返回 epilogue `0x81ae4ff` guard--、`0x81ae50d ret`）。**故 `"SaveGame <n>"` 在 UViewport::Exec 中 `ParseCommand(L"EXEC")` 未命中→`ScriptConsoleExec` 未拦截→落入 `UPlayer::Exec`。**

**`UPlayer::Exec 0x08243960`（size `0x26b`，guard `0x8489e28 @0x8243986`）：** `Actor=[this+0x30] @0x8243991`，0→返0 `@0x8243ba8`；`XLevel=[Actor+0x84] @0x824399c`→调 `ULevel::Exec` vtable+0x90 `@0x82439af`，非0→返1 `@0x82439ee`；随后 9 路 `ScriptConsoleExec`（vptr+0x58）：`[Actor+0x80]+0x410 @0x82439e7`、`Actor+0x490 @0x8243a34`、`+0x614 @0x8243a5f`、`+0x624 @0x8243a8a`、Actor 自身 `@0x8243aaf`、`+0x61c @0x8243ade`、`+0x268 @0x8243b07`、`[+0x268]+0x30c @0x8243b36`、`[+0x268]+0x314 @0x8243b65`，任一非0→返1；全0→`Actor+0x84 → +0x40 Engine → call *0x80(%edx) @0x8243b89`（`UGameEngine::Exec`），`test eax; guard--; setne; movzbl @0x8243b8f-9a` 返回。

**`ULevel::Exec 0x081f75a0`（`Engine/Src/UnLevel.cpp:438`，size `0x9fc`）：** 5 处 `ParseCommand` `0x81f7659`(DEMOREC `0x8481f0e`)/`0x81f78b3`(`0x8481f28`)/`0x81f7abb`(SHOWEXTENTLINECHECK `0x8481c78`)/`0x81f7b3b`(`0x8481f44`)/`0x81f7d51`(SHOWPOINTCHECK `0x8481f60`)，均不匹配 `"SaveGame ..."`；未命中落 `0x81f7e6e` 调 `KExecCommand 0x8188a70`，`test eax; setne al; movzbl @0x81f7e88-8d` 返回 0/1。

**`KExecCommand 0x08188a70`（`Engine/Src/KUtils.cpp:452`，size `0x2c1`）：** 多条 `ParseCommand`；最后一个失败分支 `0x8188c83` = `xor eax,eax; jmp 0x8188ad5` **返0**（`0x8188d1a je 0x8188c83`）；命中命令均 `mov $1,%eax`（如 `0x8188c79`）返1。**故未知命令 `"SaveGame ..."` 在 KExecCommand 返0 → `ULevel::Exec` 返0。**

**`UGameEngine::Exec 0x081d5110`（`Engine/Src/UnGame.cpp:738`，size `0x11fb`，guard `0x84792e1 @0x81d5133`）：** 首命令 `OPEN 0x847a61e @0x81d5147-52`。SAVEGAME 分支 `0x81d5b14-0x81d5ba1`：`movl $0x847a6d4,0x4(%esp) @0x81d5b14`；`ParseCommand @0x81d5b1f`；`test eax; je 0x81d5ba6 @0x81d5b24-26`；取参数流首 wchar `@0x81d5b28-2e`；`lea -0x30(%ecx),%edx; cmp $0x9,%dx; ja 0x81d529c @0x81d5b31-38`（**仅首字符 `'0'..'9'`，失败直接返回1不写日志**）；`mov (%ebx),%edx; mov 0xe0(%edx),%esi @0x81d5b3e-40`；`appAtoi 0x8126c50 @0x81d5b49`；`call *%esi @0x81d5b55`（this=Engine, Slot，**vtable+0xe0 = SaveGame 0x081d6420，无直接 call**）；`test eax; je 0x81d5b8e @0x81d5b57-59`；非0 `Logf(out,L"1" 0x84b75f2) @0x81d5b69`，0 `Logf(out,L"0" 0x84b1808) @0x81d5b9c`；均跳 `0x81d529c`（`mov $1,%eax`→guard--→ret `@0x81d52af`）。**Exec SAVEGAME 分支恒返1，SaveGame 结果不入 eax，仅以 `"1"/"0"` 写 FStringOutputDevice。** `CHECKSAVEGAME` 分支 `0x81d5ba6` 用 `0x847a6ca`、`%s/Save%i.usa`、`appSprintf @0x81d5c09`；fallback `UEngine::Exec @0x81d6176`（DWARF 无行）。

**`ParseCommand 0x08147950`（`Core/Src/UnMisc.cpp:1078`，size `0x129`，guard `0x845d887 @0x8147971`）：** 跳 tab(9)/space `@0x814797c-a2`；`appStrlen 0x8126bd0 @0x81479a7`；`appStrnicmp 0x8126d20 @0x81479b9`（大小写不敏感前缀）；不匹配返0 `@0x81479c0-d2`；推进 `2*len @0x81479e0-e5`；命令名后首字符为字母(`and $0xffffffdf; sub $0x41; cmp $0x19; jbe reject @0x81479ec-f6`)或数字(`lea -0x30; cmp 9; jbe reject @0x81479f8-ff`)拒绝；下一字符须 space/tab `@0x8147a01-07`；跳空白返1 `@0x8147a24-35`；拒绝退回指针 `2*strlen @0x8147a38-52` 返0。

### 2.4 字符串常量与守卫串（逐字复核 UTF-16/ASCII）

| 地址 | 内容 | 用途 |
|---|---|---|
| `0x847a6d4` | `L"SAVEGAME"` | `UGameEngine::Exec` SAVEGAME 匹配目标 |
| `0x847a6ca` | `L"CHECKSAVEGAME"` | CHECKSAVEGAME 匹配目标 |
| `0x847a6e6` | `L"%s/Save%i.usa"` | SaveGame 主存档文件名格式 |
| `0x848e72a` | `L"%s\Save%i.usa"`（反斜杠） | DeleteSave 文件名格式 |
| `0x847a532` | `L"%s/Game%i.usa"` | 多槽备份 primary 格式 |
| `0x8479be0` | `L"%s/Save%i%i.usa"` | 多槽备份 secondary 格式 |
| `0x8470eec` | `L"EXEC"` | `UViewport::Exec` ParseCommand 前缀 |
| `0x845d680` | `L""` | 空串 |
| `0x847f6e8` | `L"Attempt to execute ... without a master"` | `UInteraction` Master==0 日志 |
| `0x848dffe` | `"UObject::execConsoleCommand"` | AActor guard 字符串 |
| `0x847250c` | `"APlayerController::execConsoleCommand"` | APC guard 字符串 |
| `0x8489e28` | `"UPlayer::Exec"` | `UPlayer::Exec` guard 字符串 |
| `0x848dfb0` | `"AGameInfo::execDeleteSave"` | execDeleteSave guard 字符串 |
| `0x8479310` | `"UGameEngine::SaveGame"` | SaveGame guard 字符串 |
| `0x84792e1` | `"UGameEngine::Exec"` | Exec guard 字符串 |
| `0x845314a` | `"FFileManagerUnix::Delete"` | Delete guard 字符串 |
| `0x845d887` | `"ParseCommand"` | ParseCommand guard 字符串 |

全 `.text` 立即数扫描：`0x847a6d4` 仅命中 `0x81d5b14`；`0x847a6ca` 仅 `0x81d5ba6`；`0x847a6e6` 两处 `0x81d5bfe`（CHECKSAVEGAME 路径）与 `0x81d6504`（SaveGame）；`0x848e72a` 仅 `0x827d14f`；`0x8470eec` 仅 `0x81af117`。

### 2.5 vtable 实锤（vptr = `_ZTV+8`；raw binary 读取）

- `_ZTV11UGameEngine 0x847cca0`，vptr `0x847cca8`：+0x58 `ScriptConsoleExec`、`+0x80 → UGameEngine::Exec 0x081d5110`（size `0x11fb`）、**+0xe0 → UGameEngine::SaveGame 0x081d6420**（`0x847cd88`）、+0xb0 `SetClientTravel 0x081d6320`（首版误写 SaveGame，已更正）、+0xe8 `PaintProgress 0x081d12b0`。
- `_ZTV7UPlayer 0x8489ee0`，vptr `0x8489ee8`：+0x14 `ProcessEvent`、`+0x58 ScriptConsoleExec`、`+0x6c → UPlayer::Exec 0x08243960`（size `0x26b`）。
- `_ZTV9UViewport 0x8471420`，vptr `0x8471428`：+0x14 `ProcessEvent`、`+0x58 ScriptConsoleExec`、`+0x6c → UViewport::Exec 0x081ae4a0`（size `0xe28`）。
- `_ZTV6ULevel 0x8482920`，vptr `0x8482928`：+0x14 `ProcessEvent`、`+0x58 ScriptConsoleExec`、`+0x90 → ULevel::Exec 0x081f75a0`（size `0x9fc`）。
- `_ZTV6AActor 0x846fd80`，vptr `0x846fd88`：+0x14 `AActor::ProcessEvent 0x0818c4b0`、`+0x58 ScriptConsoleExec`。
- `_ZTV16FFileManagerUnix 0x8456820`，vptr `0x8456828`：+0x10 `FFileManagerUnix::Delete 0x0811ffa0`（size `0x14c`）、+0x14 `FFileManagerGeneric::Copy 0x0811bfa0`（size `0x214`）、+0x24 `FFileManagerUnix::MakeDirectory 0x081200f0`。
- `_ZTV12UInteraction 0x847f880`。

### 2.6 原生 autosave 触发点复扫（与 T20-03 对账）

全 ELF 精确扫描 `call [reg+0xe0]`（SaveGame vtable 槽）共 3 处（`AActor::Tick`、`execTraceActors`、`AFPSPawn::Tick`），均属其它类 vtable 槽，排除。**SaveGame 直接调用者 0 处；engine 级无直接触发点；autosave 完全由脚本驱动（见 §6）。**

---

## 3. DeleteSave 删档链（任务 2）

### 3.1 `AGameInfo::execDeleteSave 0x0827d0b0` 完整反汇编

| 项 | 值 | 证据 |
|---|---|---|
| 符号/地址 | `AGameInfo::execDeleteSave` / `0x0827d0b0` | 符号表实锤 |
| size / DWARF | `0x13f` / `Engine/Src/UnScript.cpp:2904`（声明 decl_line 1956） | 符号表实锤 |
| 入口 | `push %ebx; sub $0x828,%esp`；`FFrame=[esp+0x834]`；guard `0x848dfb0 @0x827d0d2` | 反汇编推断 |
| 首参 int 解包 | `call *%eax @0x827d11d` 写 `[esp+0x1c]` | 反汇编推断 |
| 第二实参 | `cmpb $0x42,0x1(%eax) @0x827d128`，非 0x42 → `0x827d1a0` 第二参拆箱 `call *%eax @0x827d1d0`（`[esp+8]=0` 丢弃）回 `0x827d12e` | 反汇编推断 |
| **守卫** | **无范围守卫、无循环、无独立委派、无失败日志** | 反汇编推断 |
| 路径取值 | `GSys 0x8598c34 @0x827d12e`；`+0x38` 判空 `@0x827d137/13a`，非空 `+0x34 @0x827d198`，空取 `0x845d680 @0x827d13e` | 反汇编推断 |
| 格式串 | `movl $0x848e72a,L"%s\Save%i.usa" @0x827d14f`；`[esp+0xc]=Slot @0x827d147`；`appSprintf @0x827d15a` | 反汇编推断 |
| 删除调用 | `call *0x10(%edx) @0x827d17d`（`GFileManager 0x8557fe0` vtable+0x10 → `FFileManagerUnix::Delete`） | 反汇编推断 |
| 写 Result | `mov 0x838(%esp),%edx @0x827d180; mov %eax,(%edx) @0x827d187`；guard-- `@0x827d189`；ret `@0x827d197` | 反汇编推断 |

**DeleteSave 本体即 `execDeleteSave` 自身内联，无独立委派。** `0x0828a0a0` 证伪：属 `USkeletalMeshInstance::GetBoneCoords 0x08289de0`（size `0x4e1`，`Engine/Src/UnSkeletalMesh.cpp:1931` 起，`0x0828a0a0` 在行 1956，`0x0828a000` 行 1952）；`0x0828a0e7` 属 `FMatrix::TransformFPlane` `Core/Inc/UnMath.h:3690`；`0x0828a000` 行 1952。

### 3.2 `FFileManagerUnix::Delete 0x0811ffa0`

size `0x14c`（DWARF `Core/Inc/FFileManagerUnix.h:524`）。guard `0x845314a @0x811ffc4`；filename=[esp+0x3024]，null→`0x81200a8` 返0；`appStrlen @0x811ffda`；`this+4` 默认目录 `@0x811ffe1`；总长 `>0xfff`→`0x81200aa` 返0；`appStrcpy @0x8120015`+`appStrcat @0x8120021`；wide→char 循环 `@0x8120040-58`；`appUnixPath 0x8117160 @0x812005e`；第4参 `[esp+0x302c]=0` 分支与 `chmod@plt 0x8109ff0`（mode 0x180 `@0x81200cb`），**唯一 `unlink@plt 0x810af80 @0x8120073`**；成功 `mov $1,%eax @0x812007a`→`0x81200a0` 返1；失败 `__errno_location@plt 0x810a5c0 @0x8120083`→errno==2 时 `sete` 按第3参 `[esp+0x3028]==0` 返1 `@0x8120091-9f`（调用传第3参=1→ENOENT 返0），其余返0；`@0x81200ac` guard-- ret。

### 3.3 多槽备份结论

DeleteSave 仅一次 `%s\Save%i.usa` Delete，**无循环，不碰 `Game%i.usa`/`Save%i%i.usa`**；`FFileManagerUnix::Delete` 单次 unlink；静态不连带删备份（运行时 GFileManager 对象 vtable 未验证）。脚本侧唯一调用 `MenuLoadSave.uc:374` `GetGameSingle().DeleteSave(SlotNo)`（`DeleteSlot` 351-356 确认框/`DeleteSaveSlot` 355 存；`DeleteThisSlot` 372 起；403 循环 `DeleteSlot(i)`）。

### 3.4 08 注册表四行对照（任务 2 续）

| 类 | 地址 | 表 | slot | callsite | ptr |
|---|---|---|---|---|---|
| `AActor::execConsoleCommand` | `08280840` | `GEngineAActorNatives` | 123 | `08112095` | `0x0855a7ec` |
| `APlayerController::execConsoleCommand` | `081beca0` | `GEngineAPlayerControllerNatives` | 10 | `08112383` | `0x0855a6fc` |
| `UInteraction::execConsoleCommand` | `081e8b00` | `GEngineUInteractionNatives` | 2 | `0811223e` | `0x0855a764` |
| `AGameInfo::execDeleteSave` | `0827d0b0` | `GEngineAGameInfoNatives` | 0 | `0811268a` | `0x0855a604` |

**`index=-1` 是 `register_noop` 字段，不能当 Exec 操作码；slot 为 native 函数表槽。** 所有 callsite 均为 `_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE`（`Engine/Inc/EngineClasses.h:6213/6230/6243/6274`，addr2line 实际结果）。

---

## 4. SaveGame 本体与 Pre/PostSaveGame（任务 1 续 / 任务 4）

### 4.1 `UGameEngine::SaveGame 0x081d6420` 完整反汇编要点

size `0x438`，DWARF `Engine/Src/UnGame.cpp:2809`（`nm` 与 `addr2line` 双重实锤；首版 `2787`/`0x440` 错误已更正）。

- 入口 `0x81d6420`：`push ebp/edi/esi/ebx; sub $0x62c,%esp`；`this=esi=[esp+0x640]`，`Slot=[esp+0x644]`；guard push `0x8479310 @0x81d6445`。
- **PreSaveGame sweep `0x81d6450-64ad`**：`GLevel=[esi+0x110] @0x81d6450`；`count=[eax+0x30] @0x81d6458`；`<=0` 跳过 `@0x81d645d`；`data=[+0x2c] @0x81d6460`；`actor @0x81d6463`，null 跳过 `@0x81d6466-68`；`vptr+0x14 @0x81d646a-6c`；`FName 0x86371b0 @0x81d646f`（`ENGINE_PreSaveGame`）；`FindFunctionChecked @0x81d6483`；`ProcessEvent call *%ebp @0x81d649f`；循环 `@0x81d64a1-ad`。
- 路径与槽位：`GSys` path、`@0x81d64bf/c4` 非空 `+0x34 @0x81d6808`，空 `0x845d680 @0x81d64ca`；`@0x81d64de`；再次 `GSys path @0x81d64eb/f0` → `+0x34 @0x81d64f2` / 空 `0x845d680 @0x81d64e6`；`Slot @0x81d64f5`；格式串 `movl $0x847a6e6,0x4(%esp) @0x81d6504`；`Slot` 写 `[esp+0xc] @0x81d650f`；`appSprintf @0x81d6513`；槽位判定 `cmpl $0x14 @0x81d6518` je `0x81d6821`→`GetLevelInfo @0x81d6824`→`movb $5,0x3d4(%eax) @0x81d6829`；`cmpl $0x15 @0x81d652c` je `0x81d6835`→`movb $6 @0x81d683d`；`cmpl $0x16 @0x81d653a` je `0x81d6810`→`movb $7 @0x81d6815`；否则 `GetLevelInfo @0x81d654b`→`movb $2 @0x81d6550`；三命中跳 `0x81d6557`。**槽位判定只影响 `LevelInfo+0x3d4` 标记值（20/21/22→5/6/7，其余→2），不是范围守卫/拒绝保存。**
- `0x81d6557` 后：vptr+0xe8 call `@0x81d655c`；`LocalizeProgress(L"Saving" 0x8462f6e, L"Engine" 0x8454112, 0) @0x81d6583`；`GWarn 0x8598c48` vptr+8 call `@0x81d659c`；`GLevel` vtable+0xb0(arg=1) `@0x81d65b1`。
- `SavePackage 0x815c020 @0x81d65e5` 6 参：`[esp]=[GLevel+0x18]`、`[+4]=GLevel`、`[+8]=0`、`[+c]=buf(Filename)`、`[+10]=GLog 0x8557ff4`、`[+14]=0`；`test eax; je 0x81d67f8 @0x81d65ea-ec`。
- **多槽备份循环 `0x81d65f2-66b9`**：`xor ebx,ebx @0x81d65f2`；`jmp 0x81d66a5 @0x81d6602`；body `0x81d6608`；primary fmt `movl $0x847a532 @0x81d6625`（path, j=ebx）`appSprintf @0x81d6630`；secondary fmt `movl $0x8479be0 @0x81d6659`（path, Slot=[esp+0x644] at `[esp+0xc]`, j at `[esp+0x10]`）`appSprintf @0x81d6668`；`GFileManager` vptr `call *0x14(%edx) @0x81d669f`（this, primary, secondary, 4th=1, 5th/6th/7th=0），**返回值不检查**；`inc ebx @0x81d66a2`；`GetLevelInfo @0x81d66ae`；`cmp 0x3d0(%eax),%ebx; jl 0x81d6608 @0x81d66b3-b9`；循环完 `movl $1,0x1c(%esp) @0x81d66bf`。
- 失败路径 `0x81d67f8`：`movl $0,0x1c(%esp) @0x81d67f8-ff`→`jmp 0x81d66c7 @0x81d6800` 跳过 `0x81d66bf`，仍走公共尾部，最终返0。
- 公共尾部 `0x81d66c7-67dd`：Mover 循环 `xor ebx,ebx @0x81d66cd`；`Cast<AMover> 0x81e1000 @0x81d66e8`；非空再次 `Cast<AMover> @0x81d6700`；`movl $0xbf800000,0x3a0(%eax) @0x81d6705`、`+0x3a4 @0x81d670f`、`+0x3a8 @0x81d6719`；`inc/cmp @0x81d6729/672f`；`GWarn` vptr+0xc call `@0x81d673b`；`GetLevelInfo @0x81d6747`；`movb $0,0x3d4(%eax) @0x81d674c`（旧稿误记 `0x81d673c`）；`FMemCache::Flush 0x844c6e0 @0x81d677a`（`[esp]=0x8741e80,+4=0,+8=0,+c=-1,+10=0`）。
- Post sweep `0x81d677f-67dd`：`GLevel [esi+0x110] @0x81d677f`、`count [+0x30] @0x81d6787`、`data [+0x2c] @0x81d6790`、`actor @0x81d6793`、null 跳 `@0x81d6796-98`、`vptr+0x14 @0x81d679a-9c`、`FName 0x86371a4 @0x81d679f`（`ENGINE_PostSaveGame`）、`FindFunctionChecked @0x81d67b3`、`ProcessEvent` args `@0x81d67b8-cc`、`call *%ebp @0x81d67cf`（旧稿误记 `0x81d67d2`）。
- 出口 `0x81d67df`：`mov 0x1c(%esp),%eax @0x81d67df`→guard-- `@0x81d67e3`→`add $0x62c,%esp @0x81d67ea`→pops→`ret @0x81d67f4`；**eax=0/1，无 byte 截断。**

### 4.2 PreSaveGame/PostSaveGame 原生派发（任务 4）

- **遍历对象集**：`GLevel->ActorCount` 指向的 actor 列表（`GLevel->[+0x30]` 为 Actor 数组指针）。
- **守卫条件**：`actor!=0`（空指针跳过）；无其他守卫（如 `bNetInitial` 等）。
- **事件名/FName 索引**：`ENGINE_PreSaveGame` → `0x86371b0`；`ENGINE_PostSaveGame` → `0x86371a4`（均为 **4B B 全局符号**，非字符串也非 FName 表索引；addr2line 映射到 `Engine/Inc/EngineClasses.h:1006`/`:161` 的 FName 声明行）。
- **vtable 槽位**：由 `FindFunctionChecked` 运行时解析，非固定槽位（脚本可重写）；`ProcessEvent` 经 actor vptr+0x14（`AActor::ProcessEvent 0x0818c4b0`）。
- `FindFunctionChecked 0x081571e0`（size `0x82`，DWARF `Core/Src/UnObj.cpp:794`）；`UObject::ProcessEvent 0x0813d5e0`（size `0x1f9`，DWARF `Core/Src/UnObj.cpp:794`）。

### 4.3 脚本 Pre/PostSaveGame 实现与字段交换清单（任务 4 / GUR-009）

**Pre 有效 4 类：**

| 类 | 文件:行 | 操作（换入/换出） | 字段声明 |
|---|---|---|---|
| `Actor` | `rebuild/Engine/Classes/Actor.uc:1273-1284` | `GetAnimParams(0, SaveAnim, SaveFrame, SaveRate)`；clamp `SaveFrame` 0..1 | `SaveAnim`/`SaveFrame`/`SaveRate` 声明 561-563 |
| `PlayerController` | `rebuild/Engine/Classes/PlayerController.uc:405-410` | `Super.PreSaveGame()`；`PlayerInput=None; CheatManager=None` | `PlayerInput`/`CheatManager` 声明 149-152 transient（DWARF `PlayerInput@1564`/`CheatManager@1556`） |
| `P2Pawn` | `rebuild/Postal2Game/Classes/P2Pawn.uc:3680-3693` | `Super.PreSaveGame()`；`KParamsTrans=KParams; KParams=None` | `KParamsTrans` 声明 249 transient |
| `ElephantController` | `rebuild/AIPack/Classes/ElephantController.uc:185-189` | `Super.PreSaveGame()`；**仅 log，无字段交换** | — |

**Pre 无有效实现：** `PropAnimated.uc:50-66` 仅注释块（`AnimAction` 引用 transient 的旧代码被注释），无 `event PreSaveGame()` 有效实现。

**Post 有效 3 类：**

| 类 | 文件:行 | 操作（换入/换出） |
|---|---|---|
| `Actor` | `rebuild/Engine/Classes/Actor.uc:1288` | 空桩（`PostLoadGame` 1260-1266 恢复 `PlayAnimAt(SaveAnim, SaveRate, , , SaveFrame)`） |
| `PlayerController` | `rebuild/Engine/Classes/PlayerController.uc:413-420` | `Super.PostSaveGame()`；`PlayerInput==None`→`InitInputSystem`；`NM_Standalone`→`AddCheats` |
| `P2Pawn` | `rebuild/Postal2Game/Classes/P2Pawn.uc:3696-3704` | `Super.PostSaveGame()`；`KParamsTrans!=None`→`KParams=KParamsTrans; KParamsTrans=None` |

**无 `ElephantController`/`PropAnimated` `PostSaveGame` 实现。**

**GUR-009 判定：** 原生路径已坐实（遍历集合、FName 索引、调用链、守卫）；具体属性交换清单上表已闭合；**运行时 C5（属性交换实际生效、一/二次性、与 LoadMap 回调一致性）未验证。** GUR-009 **静态属性交换清单闭合，运行时保持未验证。**

---

## 5. SaveResult / ConsoleCommand 返回值语义（任务 3 / GUR-010 C1）

### 5.1 返回值链路

```
SaveGame(slot)                         // 脚本封装 (P2GameInfoSingle.uc:1238)
    → ConsoleCommand("SaveGame "$Slot) // 脚本内部 (1296)
    → execConsoleCommand(cmd)          // 原生桩 (AActor 0x08280840 / APC 0x081beca0 / UInteraction 0x081e8b00)
    → Exec 分发匹配 "SaveGame"         // UGameEngine::Exec SAVEGAME 分支 0x81d5b14
    → UGameEngine::SaveGame(slot)      // 本体 0x081d6420，返回 bool [esp+0x1c]
    → 以 L"1"/L"0" 经 Logf 写 FStringOutputDevice (0x81d5b69/0x81d5b9c)
    → exec 桩写回脚本 Result           // AActor/APC: FString outdev 串；UInteraction: int 直接写 0x81e8ba8
    → 脚本 SaveResult 变量捕获         // 1296 bool(ConsoleCommand(...)) 经 execStringToBool
```

### 5.2 关键判定点

| 问题 | 状态 | 依据 |
|---|---|---|
| `UGameEngine::SaveGame` 返回值来源 | **已确认** | 成功 `0x81d66bf` 置 `[esp+0x1c]=1`；失败 `0x81d67f8` 置0；出口 `0x81d67df` `mov 0x1c(%esp),%eax`，无 byte 截断 |
| `UGameEngine::Exec` 是否透传 SaveGame 结果 | **否** | SAVEGAME 分支恒返1；SaveGame 结果仅以 `"1"/"0"` 写 FStringOutputDevice，不入 eax |
| `execConsoleCommand` 返回值写回 | **已确认** | AActor/APC：Result 为 FString，经 outdev 串写回（比较/重分配/memcpy 指令 @`0x8280935-0x8280971` / `@0x81bedae`）；**正常路径不写 eax**；UInteraction：`mov %eax,(%edi) @0x81e8ba8` 直接写 int Result，Master==0 不写 Result |
| 脚本 `SaveResult` 捕获 | **已确认** | `P2GameInfoSingle.uc:1296` `SaveResult = bool(ConsoleCommand("Save Game "$Slot))`，唯一 `SaveResult_bool_cast`；经 `execStringToBool 0x0813e000`（`"True"`/GTrue→1 @`0x813e128`，`"False"`/GFalse→0 @`0x813e140`，否则 `appAtoi @0x813e107`）得到 bool |
| APC 桩路径（如 `1255` `ResetSmoothingOnSave`） | **同型 FString** | `GetPlayer().ConsoleCommand` this=PlayerController，优先 UPlayer::Exec，空回退 Engine Exec |
| UInteraction 桩路径差异 | **有差异** | Master==0 不写 Result；Viewport 缺失 `UInteractionMaster::Exec` 返0；不等价 SaveGame 成败 |
| GUR-010 C1 能否静态关闭 | **部分闭合** | 链路主干已坐实；剩余前提：ULevel::Exec 5 ParseCommand + KExecCommand 对 `"SaveGame ..."` 返0、UPlayer::Exec 9 路 ScriptConsoleExec 对其返0、`0x85941e8`!=0 且找到带 `0x2` 标志 UFunction；**运行时未验证** |

**C1 静态推理链（按实际调用者）：** 脚本 `P2GameInfoSingle.SaveGame` 1296 裸 `ConsoleCommand("Save Game "$Slot)`（this=GameInfo Actor）→ `AActor::execConsoleCommand 0x08280840` → `XLevel->Engine` vtable+0x80 `UGameEngine::Exec 0x081d5110` → SAVEGAME 分支 `ParseCommand(L"SAVEGAME" 0x847a6d4)` 首字符数字检查→`appAtoi`→间接 `call *%esi @0x81d5b55`（vtable+0xe0 = SaveGame 0x81d6420）→ 以 `L"1"`/`L"0"` 经 `Logf` 写 FStringOutputDevice → AActor 桩读 outdev 串写脚本 FString Result（比较/重分配/memcpy 指令）→ 脚本 `bool(...)` 经 `execStringToBool`（`"True"`/GTrue/`"False"`/GFalse/atoi）得到与 SaveGame 返回值一致的 bool；APC 桩路径（`GetPlayer().ConsoleCommand` 如 1255）优先 UPlayer::Exec，空回退 Engine Exec；APC Result 先清空再写 FString；UInteraction 桩路径经 Master→`UInteractionMaster::Exec`→`UViewport::Exec`→（EXEC 未命中→`ScriptConsoleExec` 对象→）`UPlayer::Exec`，返回 int 写 Result，Master==0 不写 Result，且 Viewport 缺失时 `UInteractionMaster::Exec` 返0，不等价 SaveGame 成败。运行时边界：ULevel::Exec/KExecCommand/9 ScriptConsoleExec 对 `"SaveGame ..."` 返0 前提、对象身份/顺序/save-load 一致性/实际 `.usa` 未验证。

### 5.3 `execStringToBool 0x0813e000`（size `0x166`，DWARF `Core/Src/UnCorSc.cpp:1462`）

`[esp+0x34]=FFrame`、`[esp+0x38]=Result(esi)`；读 string eval `call *%edx @0x813e05e`→局部 FString；`appStricmp 0x8126c20` 对 `"True" 0x8453bf4 @0x813e07b` 与 `GTrue 0x8557e60 @0x813e0a3`→写1 `@0x813e128`；对 `"False" 0x8453bfe @0x813e0c7` 与 `GFalse 0x8557de0 @0x813e0eb`→写0 `@0x813e140`；否则 `appAtoi 0x8126c50 @0x813e107`，`test eax; setne al; movzbl @0x813e10c-111` 写 `[esi] @0x813e114`。`bool("1")=true`、`bool("0")=false`。

---

## 6. autosave 触发链与实扫限制（任务 4 / GUR-050）

### 6.1 脚本侧触发源实扫（全部在 `rebuild/Postal2Game/Classes/P2GameInfoSingle.uc` 除另注）

| 触发场景 | 文件:行 | Slot | 备注 |
|---|---|---|---|
| `bDoAutoSave` 声明 | `P2GameInfoSingle.uc:211` | — | 全命中：211 声明 / 1219 / 1254 / 1486 / 1490 / 1513 / 2220 / 2225；`MoreGame/Classes/Checkpoint.uc:17` `bDoAutoSave=True` |
| `TryQuickSave` | `P2GameInfoSingle.uc:1404-1417` (1411) | QUICKSAVE_SLOT=20 | `IsSaveAllowed && Level.Pauser==None` 守卫；`P2Player.uc` exec QuickSave 1404-1418 → `TryQuickSave(self)` |
| `TryCheckpointSave` | `P2GameInfoSingle.uc:1423-1436` (1430) | CHECKPOINT_SLOT=19 | 同上守卫 |
| `TryAutoSave` | `P2GameInfoSingle.uc:1442-1456` (1450) | AUTOSAVE_SLOT=21 | 并 `&& bUseAutoSave` |
| `ReadyForSave` | `P2GameInfoSingle.uc:1477-1498` | `AutoSaveSlot` | 1482 true; 1483 `IsSaveAllowed`; 1486 `bDoAutoSave`; 1488 `SaveGame(AutoSaveSlot,true)`; 1490/1491 清 flag; 1495 false |
| `ReadyForSaveFix` | `P2GameInfoSingle.uc:1505-1520` | — | 1513 `bDoAutoSave=false`；弹难度选择菜单 |
| `PostTravel` | `P2GameInfoSingle.uc:2213-2229` | — | 2220 `bDoAutoSave=false`; 2221 条件; 2223 `(bUseAutoSave && !IsPreGame()) || bFirstLevelOfDay`; 2225 true; 2226 `AutoSaveSlot=AUTOSAVE_SLOT`; 2227-2228 `bForcedAutoSave=true` |
| 检查点 Actor 分发 | `GameTypes/Classes/Checkpoint.uc:43-48` | — | SAVE_Auto→44 `TryAutoSave`；SAVE_Easy→46 `TryQuickSave`；else→48 `TryCheckpointSave` |
| 检查点 Actor 分发 | `GameTypes/Classes/ACTION_SaveGame.uc:16-30` | — | SAVE_Auto→23 `TryAutoSave`；SAVE_Easy→25 `TryQuickSave`；else→27 `TryCheckpointSave` |
| MoreGame 检查点 | `MoreGame/Classes/Checkpoint.uc:17-18` | — | `bDoAutoSave=True`; `ReadyForSave(P2Player)`; `Disable('Touch')` |

### 6.2 无命中 / 实扫限制

- `DayTrigger.uc` 37 行：**无 save 触发**（仅 25-32 `Event`；`GameInfoIsNowValid` 只设置 `Event`）。
- `*Errand*.uc`：**0 命中** `ConsoleCommand`/`SaveGame`/`DeleteSave`。
- 非 `.uc` 98 文件（63 txt、19 md、5 upkg、5 scc、5 log、1 ini）：除 lint txt/md 外 **0 命中**；5 `.upkg` **未解包**，仅二进制 grep 无命中，**须注明限制**（不下载工具，不解包）。

### 6.3 GUR-050 结论

脚本 autosave 触发入口已确认（`AUTOSAVE_SLOT=21`，`P2GameInfoSingle.uc:1450` 等）；**engine 级无直接触发点（vtable+0xe0 0 处）**，autosave 完全由脚本驱动；触发源链路（Tick/PostTravel/检查点 Actor/errand 完成时序、day commit 互斥）**维持未验证**。

---

## 7. 附带修正清单（T20-04 / T20-08 / 首版 T20-05）

### 7.1 首版 T20-05 错误逐条更正

| 首版错误 | 更正后 | 依据 |
|---|---|---|
| `UGameEngine::SaveGame` `UnGame.cpp:2787`、size `0x440` | `UnGame.cpp:2809`、size `0x438` | `nm` + `addr2line` 双重实锤 |
| 三桩“`Cmd=[esp+4]` 直接传 Exec” | 三桩首参经 `FFrame::Step` 拆箱，`cmpb 0x42` 第二参丢弃，AActor/APC 直连 `UGameEngine::Exec`，UInteraction 经 Master→Viewport | 三桩完整反汇编 |
| “`SaveGame` 命令匹配在 execConsoleCommand 层” | 匹配在 `UGameEngine::Exec` 内 `ParseCommand(L"SAVEGAME")` | `0x81d5b14-0x81d5ba1` |
| “直接 `call 0x081d6420`” | 间接 `call *%esi @0x81d5b55`（vtable+0xe0），**0 处直接 call** | `0x81d5b55` |
| 脚本 `SaveGame` 调用点 `1411` Slot=14 / `1430` Slot=15 / `1450` Slot=16 | `1411` Slot=20 (QUICKSAVE) / `1430` Slot=19 (CHECKPOINT) / `1450` Slot=21 (AUTOSAVE) | 脚本常量行 22-24 |
| “裸调用走 APC 路径” | 裸调用 this=GameInfo Actor 走 **AActor 桩**；`GetPlayer().ConsoleCommand` 如 1255 才走 APC | `P2GameInfoSingle.uc:1296/1255` |
| DeleteSave “接收命令字符串/调用 `0x0828a0a0`/unlink remove/同 SaveGame 格式/槽位守卫” | FFrame 解包 int + 第二实参丢弃，**内联本体、`%s\Save%i.usa`、`GFileManager->Delete` vtable+0x10→`unlink`；无守卫** | `execDeleteSave` 完整反汇编 + 证伪 |
| vtable +0xb0 写成 `0x81d6320` 为 SaveGame | `0x81d6320` 是 `SetClientTravel`；SaveGame 是 vtable+0xe0 `0x847cd88` | vtable 实测 |
| Pre/Post “无 vtable 槽位”误述 | FName 全局 + `FindFunctionChecked` + actor vptr+0x14 `ProcessEvent` | `0x86371b0/0x86371a4`、`0x81d6483/0x81d67cf` |
| autosave 触发源旧推测 Tick/DayTrigger/errand | DayTrigger 无 save 触发；Errand 0 命中；engine 级 0 处；脚本驱动 | §6 实扫 |

### 7.2 T20-04（第 10 步）修正（已改，待提交）

| 文件 | 修正前 | 修正后 |
|---|---|---|
| `native/16_NATIVE_LOAD_IDENTITY_CALLSITES.csv` | 108 行，97 有地址、97 唯一、11 无地址 | 108 行，**92 有地址、92 唯一、5 跨 scope 重复（置空注明）、16 无地址** |
| `native/NATIVE_LOAD_IDENTITY_REPORT.md` §CSV 对账 | 97 个地址全部唯一，0 跨 scope 重复 | **92 个地址全部唯一，5 跨 scope 重复（已置空注明），16 无地址行** |

### 7.3 T20-08（第 8 步）修正（已改，待提交）

| 文件 | 修正前 | 修正后 |
|---|---|---|
| `native/14_NATIVE_PENDING_LEVEL_CALLSITES.csv` | 83 行，82 有地址、78 唯一、4 跨 scope 重复 | 83 行，**82 有地址、77 唯一、5 跨 scope 重复（置空注明）、6 无地址** |
| `native/NATIVE_PENDING_LEVEL_REPORT.md` §CSV 对账 | 82 有地址、78 唯一、4 处跨 scope 重复 | **82 有地址、77 唯一、5 处跨 scope 重复** |

### 7.4 首版 `NATIVE_SAVE_SERIALIZE_REPORT.md:200-201` 历史记录

保留，在本报告 §7 引用说明（与本步 SaveGame/SavePackage 衔接，不改原文）。

---

## 8. GUR 判定

| GUR | 子问题 | 本步能否静态关闭 | 仍须运行时 | 结论 |
|---|---|---|---|---|
| GUR-009 | PreSaveGame/PostSaveGame 属性交换内容 | 派发路径是，属性内容是（上表清单） | C5 属性交换实际生效、一/二次性、与 LoadMap 回调一致性 | **静态清单闭合；C5 运行时未验证** |
| GUR-010 | ConsoleCommand 返回值/SaveResult 语义 | 返回值链路主干已坐实（AActor FString / UInteraction int / execStringToBool） | ULevel/KExecCommand/9 ScriptConsoleExec 前提、对象身份/顺序、save-load 一致性、实际 `.usa` | **主干闭合；运行时前提未验证** |
| GUR-047 | GameState/玩家/库存完整保存契约 | 静态字段路径框架已给 | 完整契约须运行时（C5 边界） | **保留（T20-03 handoff 状态）** |
| GUR-050 | autosave 与 day commit 交互 | 脚本 autosave 入口已确认；engine 触发无 | 触发源链路、day commit 时序、互斥关系 | **维持未验证（大部分）** |

---

## 9. 旧表对账与四数实算

| 对账项 | 旧 17 首版 | 新 17 本表 |
|---|---|---|
| 总行数（含表头） | 45 | 133 |
| 数据行 | 44 | **132** |
| 有地址 | 27 | **98** |
| 唯一地址 | 24 | **98** |
| 重复数 | 3（`081d6420`、`081d6483`、`081d67af`） | **0** |
| 无地址 | 17 | **34**（含脚本行 34 处，无地址不硬填） |

**四数实算并全文统一：** 有地址 98 / 唯一 98 / 重复 0 / 无地址 34。旧假地址 `0828a0a0`/`0828a0e7`/`0828a000`、错误映射 `081d650a`/`081d650f`/`081d653a`/`081d66d8`/`081d673c`/`081d67d2` 及占位符均已移除；无占位符（无 `??`、`TODO`、`TBD`）；无 BOM；地址仅 8 位小写 hex。

---

## 10. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 132 | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 98 有地址 / 98 唯一 / 0 重复 / 34 无地址 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 三桩完整反汇编 | 地址+size+拆箱+Result 写回 | §2.2 三桩 | ✅ |
| Exec 分发逐跳 | UViewport/UPlayer/ULevel/UGameEngine/KExecCommand/ParseCommand | §2.3 | ✅ |
| SaveGame 本体 | `0x081d6420` size `0x438` `UnGame.cpp:2809` | §4.1 | ✅ |
| DeleteSave 本体 | `0x0827d0b0` 内联，证伪 `0x0828a0a0` | §3 | ✅ |
| SaveResult/C1 | 链路+execStringToBool+脚本 1296 | §5 | ✅ |
| Pre/Post 原生+脚本 4/3 类 | 字段交换清单 | §4.3 | ✅ |
| autosave 触发链 | 脚本实扫 + engine 0 处 | §6 | ✅ |
| DayTrigger/errand/upkg 限制 | 无命中/0 命中/未解包 | §6.2 | ✅ |
| 14/16 计数修正 | 83/77/77/0/6；108/92/92/0/16 | §7.2/7.3 | ✅ |
| 运行时未写成已验证 | 是 | 所有对象同一性/触发时序/返回值透传均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/NATIVE_SAVEGAME_TRIGGER_REPORT.md` + `17_*.csv` | ✅ |
| 替换首版过期提交 SHA | 是 | 首版报告中引用的过期提交 SHA 已废弃；本报告不引用任何陈旧提交 SHA | ✅ |

---

## 11. 运行时边界（必须写明，不得省略）

1. `GFileManager 0x8557fe0` 运行时实际对象 vtable **未验证**（静态全局指针 + `_ZTV16FFileManagerUnix`）。
2. C1 闭合前提：`ULevel::Exec` 5 个 `ParseCommand` 与 `KExecCommand` 对 `"Save Game ..."` 返0、`UPlayer::Exec` 9 路 `ScriptConsoleExec`（仅 `0x85941e8`!=0 且找到带 `0x2` 标志 `UFunction` 才返1）对其返0；**运行时未验证**。
3. 对象身份/调用顺序/save-load 一致性/实际 `.usa` 字节 **未验证**（未运行游戏，未读/写 `.usa`）。
4. 5 个 `.upkg` 未解包，仅二进制 grep，**未覆盖**。
5. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## C1 附录：270 条 `ConsoleCommand` 返回值使用点

数据源：`/tmp/opencode/step11b/concmd_used_list.txt`（`rebuild/` 树 grep，精确 token；2331 `.uc` 文件，子串 885 行/885 次；精确 token 794 = 4 声明 + **270 返回值使用点** + 520 standalone + 注释 90 + 内嵌 1 `FPSGame/Classes/ACTION_ConsoleCommand.uc:5`；270 分类：bool_cast 99 / SaveResult_bool_cast 1 / int_cast 48 / assign 45 / condition_compare 35 / float_cast 35 / compare 3 / concat 2 / other 2；49 文件。）

全表如下（file:line | cat | 代码片段）：

```
# file:line | cat | code
rebuild/Engine/Classes/Console.uc:38: bAltDown = bool(Master.BaseMenu.ViewportOwner.Actor.ConsoleCommand("ISKEYDOWN 18"));	// 18 == IK_Alt
rebuild/Engine/Classes/Console.uc:92: if (!bool(Master.BaseMenu.ViewportOwner.Actor.ConsoleCommand("ISKEYDOWN 18")))	// IK_Alt == 18
rebuild/Engine/Classes/Console.uc:111: ConsoleKey = int(Master.BaseMenu.ViewportOwner.Actor.ConsoleCommand("BINDING2KEYVAL \"ConsoleToggle\" 0"));
rebuild/Engine/Classes/Console.uc:112: TypingKey = int(Master.BaseMenu.ViewportOwner.Actor.ConsoleCommand("BINDING2KEYVAL \"Type\" 0"));
rebuild/Engine/Classes/Console.uc:225: if( !ConsoleCommand( Temp ) )
rebuild/Engine/Classes/HUD.uc:202: ws = bool(ConsoleCommand("get Postal2Game.P2GameInfo bWidescreenStretch"));
rebuild/Engine/Classes/PlayerController.uc:847: if("" == (ConsoleCommand("GetCurrentRes")))
rebuild/Engine/Classes/PlayerController.uc:850: IsFullScreen = bool(ConsoleCommand("get ini:Engine.Engine.ViewportManager StartupFullscreen"));
rebuild/Engine/Classes/PlayerController.uc:858: IsFullScreen = bool(ConsoleCommand("GetFullScreen"));
rebuild/Engine/Classes/PlayerController.uc:865: Res.X = float(ConsoleCommand("get ini:Engine.Engine.ViewportManager FullscreenViewportX"));
rebuild/Engine/Classes/PlayerController.uc:866: Res.Y = float(ConsoleCommand("get ini:Engine.Engine.ViewportManager FullscreenViewportY"));
rebuild/Engine/Classes/PlayerController.uc:870: Res.X = float(ConsoleCommand("get ini:Engine.Engine.ViewportManager WindowedViewportX"));
rebuild/Engine/Classes/PlayerController.uc:871: Res.Y = float(ConsoleCommand("get ini:Engine.Engine.ViewportManager WindowedViewportY"));
rebuild/Engine/Classes/PlayerController.uc:4396: Result = ConsoleCommand( CommandLine );
rebuild/Engine/Classes/PlayerReplicationInfo.uc:233: Ping = int(C.ConsoleCommand("GETPING"));
rebuild/FPSGame/Classes/FPSConsoleExt.uc:204: if( !ConsoleCommand( Temp ) )
rebuild/FPSGame/Classes/FPSConsoleExt.uc:437: && !ConsoleCommand( Temp ) )
rebuild/FPSGame/Classes/FontInfo.uc:160: TestKey = Canvas.Viewport.Actor.ConsoleCommand("MOVEBIND"@iIter);
rebuild/FPSGame/Classes/FontInfo.uc:171: UseTex = MyHUD.MyButtons.GetIcon(Int(Canvas.Viewport.Actor.ConsoleCommand("KEYNO"@TestKey)));
rebuild/FPSGame/Classes/FontInfo.uc:204: TestKey = Canvas.Viewport.Actor.ConsoleCommand("MOVEBIND"@iIter);
rebuild/FPSGame/Classes/FontInfo.uc:212: TestKey = Canvas.Viewport.Actor.ConsoleCommand("LOOKBIND"@iIter);
rebuild/FPSGame/Classes/FontInfo.uc:223: UseTex = MyHUD.MyButtons.GetIcon(Int(Canvas.Viewport.Actor.ConsoleCommand("KEYNO"@TestKey)));
rebuild/FPSGame/Classes/FontInfo.uc:256: TestKey = Canvas.Viewport.Actor.ConsoleCommand("LOOKBIND"@iIter);
rebuild/FPSGame/Classes/FontInfo.uc:285: TestKey = Canvas.Viewport.Actor.ConsoleCommand("BINDING2KEYSTR \""$Macro$"\""@iIter);
rebuild/FPSGame/Classes/FontInfo.uc:302: ButtonTex[0] = MyHUD.MyButtons.GetIcon(Int(Canvas.Viewport.Actor.ConsoleCommand("KEYNO"@TestKey)));
rebuild/FPSGame/Classes/FontInfo.uc:316: TestKey = Canvas.Viewport.Actor.ConsoleCommand("BINDING2KEYSTR \""$Macro$"\""@iIter);
rebuild/GameTypes/Classes/P2InventorySelector.uc:811: else if (Action == IST_Press && PlayerOwner.ConsoleCommand("ISKEYBIND"@Key@"InventoryMenu") == "1" && Key < IK_Joy1)
rebuild/IpDrv/Classes/UdpServerQuery.uc:382: ResultSet = ResultSet$"\\ping_"$PlayerNum$"\\"$P.ConsoleCommand("GETPING");
rebuild/Postal2Extras/Classes/P2EInteraction.uc:374: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EInteraction.uc:376: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@CONFIRM_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EInteraction.uc:378: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@BACK_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EInteraction.uc:380: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_UP_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EInteraction.uc:382: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_DOWN_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EInteraction.uc:384: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_LEFT_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EInteraction.uc:386: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_RIGHT_BUTTON) == "1")
rebuild/Postal2Extras/Classes/P2EUtils.uc:170: S = PC.ConsoleCommand("GETCURRENTRES");
rebuild/Postal2Game/Classes/MapScreen.uc:426: key = int(ViewportOwner.Actor.ConsoleCommand("BINDING2KEYVAL \"QuickUseMap\"" @ i));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:658: oldval = int(ConsoleCommand("get "@MultCastPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:679: oldval = int(ConsoleCommand("get "@MultCastPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:693: oldval = int(ConsoleCommand("get "@FinStopPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:714: oldval = int(ConsoleCommand("get "@FinStopPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:728: oldval = int(ConsoleCommand("get "@TunnelingPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:746: oldval = int(ConsoleCommand("get "@TunnelingPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:888: GameRefVal = int(ConsoleCommand("get "@RefPath));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:1296: SaveResult = bool(ConsoleCommand("SaveGame "$Slot));
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:1319: int(ConsoleCommand("GETGMTIME")),
rebuild/Postal2Game/Classes/P2GameInfoSingle.uc:1607: InfoSeqTime = int(ConsoleCommand("get "@InfoSeqPath));
rebuild/Postal2Game/Classes/P2Player.uc:4462: ConsoleState = bool(ConsoleCommand("GetFullScreen"));
rebuild/Postal2Game/Classes/P2Player.uc:4463: INIState     = bool(ConsoleCommand("get ini:Engine.Engine.ViewportManager StartupFullscreen"));
rebuild/Postal2Game/Classes/P2Screen.uc:702: CurrentRes = ViewportOwner.Actor.ConsoleCommand("GetCurrentRes");
rebuild/Shell/Classes/MenuAchievementList.uc:67: CurrentRes = GetPlayerOwner().ConsoleCommand("GETCURRENTRES");
rebuild/Shell/Classes/MenuAchievementList.uc:406: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_UP_BUTTON) == "1")
rebuild/Shell/Classes/MenuAchievementList.uc:411: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_DOWN_BUTTON) == "1")
rebuild/Shell/Classes/MenuControlsEdit.uc:348: strInputs = GetPlayerOwner().ConsoleCommand("KEYBINDING"@StrKey);
rebuild/Shell/Classes/MenuControlsEdit.uc:446: iKey = int(GetPlayerOwner().ConsoleCommand("FINDAXIS"@ctrl.strAlias@iIter));
rebuild/Shell/Classes/MenuControlsEdit.uc:456: iKey = int(GetPlayerOwner().ConsoleCommand("BINDING2KEYVAL \""$ctrl.strAlias$"\""@iIter) );
rebuild/Shell/Classes/MenuControlsEdit.uc:488: aBaselines[iIter] = GetPlayerOwner().ConsoleCommand("KEYBINDING"@GetKeyName(iIter) );
rebuild/Shell/Classes/MenuControlsEdit.uc:731: strAliases = GetPlayerOwner().ConsoleCommand("KEYBINDING"@bind.aStrKeys[iIter]);
rebuild/Shell/Classes/MenuControlsEdit.uc:1029: bHolding = bool(GetPlayerOwner().ConsoleCommand("ISKEYDOWN"@HoldingButton));
rebuild/Shell/Classes/MenuControlsEdit.uc:1045: strKey = GetPlayerOwner().ConsoleCommand("KEYNAME"@Key);
rebuild/Shell/Classes/MenuControlsEditGamepad.uc:156: SpeedX = Float(GetPlayerOwner().ConsoleCommand("GET"@MOUSE_X_SPEED_PATH));
rebuild/Shell/Classes/MenuControlsEditGamepad.uc:157: SpeedY = Float(GetPlayerOwner().ConsoleCommand("GET"@MOUSE_Y_SPEED_PATH));
rebuild/Shell/Classes/MenuControlsEditGamepad.uc:158: XDeadZone = Float(GetPlayerOwner().ConsoleCommand("GET"@MOUSE_X_DEADZONE_PATH));
rebuild/Shell/Classes/MenuControlsEditGamepad.uc:159: YDeadZone = Float(GetPlayerOwner().ConsoleCommand("GET"@MOUSE_Y_DEADZONE_PATH));
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:179: Sensitivity = Float(GetPlayerOwner().ConsoleCommand("GET"@SensitivityPath));
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:183: ResponsivenessX = Float(GetPlayerOwner().ConsoleCommand("GET"@ResponsivenessPathX));
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:185: ResponsivenessY = Float(GetPlayerOwner().ConsoleCommand("GET"@ResponsivenessPathY));
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:191: useBinding = GetPlayerOwner().ConsoleCommand("KEYBINDING"@useKey);
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:199: useBinding = GetPlayerOwner().ConsoleCommand("KEYBINDING"@useKey);
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:207: useBinding = GetPlayerOwner().ConsoleCommand("KEYBINDING"@useKey);
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:215: useBinding = GetPlayerOwner().ConsoleCommand("KEYBINDING"@useKey);
rebuild/Shell/Classes/MenuControlsEditGamepad2.uc:242: strAliases = GetPlayerOwner().ConsoleCommand("KEYBINDING"@bind.aStrKeys[iIter]);
rebuild/Shell/Classes/MenuGame.uc:140: bWarnedCheater = bool(GetPlayerOwner().ConsoleCommand("get"@WarnedCheaterPath));
rebuild/Shell/Classes/MenuGameMode.uc:149: bShowEnhanced = bool(GetPlayerOwner().ConsoleCommand("get"@EnhancedPath));
rebuild/Shell/Classes/MenuGameMode.uc:150: diffnum = int(GetPlayerOwner().ConsoleCommand("get "@c_strDifficultyNumberPath));
rebuild/Shell/Classes/MenuGameSettings.uc:294: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strDrawPath));
rebuild/Shell/Classes/MenuGameSettings.uc:296: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strStrictPath));
rebuild/Shell/Classes/MenuGameSettings.uc:298: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strAchPath));
rebuild/Shell/Classes/MenuGameSettings.uc:302: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strAutoSavePath));
rebuild/Shell/Classes/MenuGameSettings.uc:306: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strGorePath));
rebuild/Shell/Classes/MenuGameSettings.uc:310: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strInvHintsPath));
rebuild/Shell/Classes/MenuGameSettings.uc:314: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strGameHintsPath));
rebuild/Shell/Classes/MenuGameSettings.uc:318: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strMpHintsPath));
rebuild/Shell/Classes/MenuGameSettings.uc:322: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strWeaponBobPath));
rebuild/Shell/Classes/MenuGameSettings.uc:326: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strWeaponSwitch));
rebuild/Shell/Classes/MenuGameSettings.uc:330: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strItemSwitch));
rebuild/Shell/Classes/MenuGameSettings.uc:335: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strWeaponEmpty));
rebuild/Shell/Classes/MenuGameSettings.uc:339: val = float(GetPlayerOwner().ConsoleCommand("get"@c_strDamageFlashPath));
rebuild/Shell/Classes/MenuGameSettings.uc:343: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strTracersPath));
rebuild/Shell/Classes/MenuGameSettings.uc:347: val = float(GetPlayerOwner().ConsoleCommand("get"@c_strAutoAimPath));
rebuild/Shell/Classes/MenuGameSettings.uc:358: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strCrouchTogglePath));
rebuild/Shell/Classes/MenuGameSettings.uc:360: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strDualWieldSwapPath));
rebuild/Shell/Classes/MenuGameSettings.uc:364: flag = bool(GetPlayerOwner().ConsoleCommand("get"@FoodPath));
rebuild/Shell/Classes/MenuGameSettings.uc:366: flag = bool(GetPlayerOwner().ConsoleCommand("get"@CatnipPath));
rebuild/Shell/Classes/MenuGameSettings.uc:368: flag = bool(GetPlayerOwner().ConsoleCommand("get"@BloodPath));
rebuild/Shell/Classes/MenuGameSettings.uc:370: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicBackgroundPath));
rebuild/Shell/Classes/MenuImageBusted.uc:34: CurrentRes = GetPlayerOwner().ConsoleCommand("GETCURRENTRES");
rebuild/Shell/Classes/MenuInput.uc:181: val = Sense2Slider(float(GetPlayerOwner().ConsoleCommand("get"@c_strInGameSensePath) ) );
rebuild/Shell/Classes/MenuInput.uc:189: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strSnapToLevelPath));
rebuild/Shell/Classes/MenuInput.uc:193: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strInvertMousePath) );
rebuild/Shell/Classes/MenuInput.uc:201: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strUseJoyStickPath));
rebuild/Shell/Classes/MenuInput.uc:205: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strUseXJoyStickPath));
rebuild/Shell/Classes/MenuInput.uc:209: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strUseXJoyStickPathLinux));
rebuild/Shell/Classes/MenuLoadSave.uc:142: strTime = GetPlayerOwner().ConsoleCommand("GETFILETIMESTR" @ GetSlotFileName(aiSlotOrder[iSlot]) );
rebuild/Shell/Classes/MenuLoadSave.uc:176: if (int(GetPlayerOwner().ConsoleCommand("CHECKSAVEGAME " $ aiSlotOrder[iSlot] ) ) == 0)
rebuild/Shell/Classes/MenuLoadSave.uc:189: return bool(GetPlayerOwner().ConsoleCommand("get" @ c_strAutoSaveEnabledPath) );
rebuild/Shell/Classes/MenuLoadSave.uc:254: CurrentRes = GetPlayerOwner().ConsoleCommand("GETCURRENTRES");
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:404: val = float(GetPlayerOwner().ConsoleCommand("get" @ GenFogEndPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:410: val = float(GetPlayerOwner().ConsoleCommand("get" @ FireSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:414: val = float(GetPlayerOwner().ConsoleCommand("get" @ SmokeSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:418: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ BloodSpoutCheckboxPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:422: val = float(GetPlayerOwner().ConsoleCommand("get" @ DecalSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:426: val = float(GetPlayerOwner().ConsoleCommand("get" @ FluidSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:430: val = float(GetPlayerOwner().ConsoleCommand("get" @ PawnSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:434: val = float(GetPlayerOwner().ConsoleCommand("get" @ BodiesSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:438: val = float(GetPlayerOwner().ConsoleCommand("get" @ RagdollSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:447: AnisotropyCombo.SetValue(GetPlayerOwner().ConsoleCommand("get" @ AnisotropyComboPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:450: val = float(GetPlayerOwner().ConsoleCommand("get" @ FOVSliderPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:454: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ DetailTextureCheckBoxPath) );
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:458: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ DismembermentCheckBoxPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:462: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ DismembermentPCheckBoxPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:466: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ BoltonCheckBoxPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:472: detail = GetPlayerOwner().ConsoleCommand("get" @ TextureDetailWorldSliderPath);
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:477: detail = GetPlayerOwner().ConsoleCommand("get" @ TextureDetailSkinSliderPath);
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:482: detail = GetPlayerOwner().ConsoleCommand("get" @ TextureDetailLightmapSliderPath);
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:487: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ ProjectorsCheckboxPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:491: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ SimpleShadowsCheckboxPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:496: val = float(GetPlayerOwner().ConsoleCommand("get" @ BodiesLifetimePath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:500: val = float(GetPlayerOwner().ConsoleCommand("get" @ LimbsLifetimePath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:504: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ ExplosionDismembermentPath));
rebuild/Shell/Classes/MenuPerformanceAdvanced.uc:889: SameRes = GetPlayerOwner().ConsoleCommand("GetCurrentRes");
rebuild/Shell/Classes/MenuPlayer.uc:149: DefaultClassName =	P.ConsoleCommand("get" @ MultiPlayerClassPath);
rebuild/Shell/Classes/MenuPlayer.uc:213: InitialClass = GetPlayerOwner().ConsoleCommand("get" @ MultiPlayerClassPath);
rebuild/Shell/Classes/MenuPlayer.uc:342: if(InitClass != P.ConsoleCommand("get" @ MultiPlayerClassPath))
rebuild/Shell/Classes/MenuReticle.uc:90: GroupVal = int(GetPlayerOwner().ConsoleCommand("get" @ c_strReticleGroupPath));
rebuild/Shell/Classes/MenuReticle.uc:257: iVal = int(GetPlayerOwner().ConsoleCommand("get"@c_strReticleTypePath) );
rebuild/Shell/Classes/MenuReticle.uc:260: iVal = int(GetPlayerOwner().ConsoleCommand("get"@c_strReticleAlphaPath) );
rebuild/Shell/Classes/MenuReticle.uc:264: bVal = bool(GetPlayerOwner().ConsoleCommand("get"@c_strReticleEnabledPath) );
rebuild/Shell/Classes/MenuReticle.uc:268: bVal = bool(GetPlayerOwner().ConsoleCommand("get"@c_strHUDRender) );
rebuild/Shell/Classes/MenuReticle.uc:271: bVal = bool(GetPlayerOwner().ConsoleCommand("get"@c_strNoCustomReticles) );
rebuild/Shell/Classes/MenuReticle.uc:280: iVal = int(GetPlayerOwner().ConsoleCommand("get"@c_strReticleRedPath) );
rebuild/Shell/Classes/MenuReticle.uc:284: iVal = int(GetPlayerOwner().ConsoleCommand("get"@c_strReticleGreenPath) );
rebuild/Shell/Classes/MenuReticle.uc:288: iVal = int(GetPlayerOwner().ConsoleCommand("get"@c_strReticleBluePath) );
rebuild/Shell/Classes/MenuReticle.uc:292: fVal = float(GetPlayerOwner().ConsoleCommand("get"@c_strReticleSizePath) );
rebuild/Shell/Classes/MenuReticle.uc:495: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ c_strReticleGroupPath));
rebuild/Shell/Classes/MenuReticle.uc:513: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ c_strReticleGroupPath));
rebuild/Shell/Classes/MenuReticle.uc:531: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ c_strReticleGroupPath));
rebuild/Shell/Classes/MenuSelectors.uc:153: CurrentSelector = GetPlayerOwner().ConsoleCommand("get" @ SelectorPath);
rebuild/Shell/Classes/MenuSelectors.uc:154: CustomSelector = GetPlayerOwner().ConsoleCommand("get" @ CusSelectorPath);
rebuild/Shell/Classes/MenuSelectors.uc:156: CurrentInvSelector = GetPlayerOwner().ConsoleCommand("get" @ InvSelectorPath);
rebuild/Shell/Classes/MenuSelectors.uc:157: CustomInvSelector = GetPlayerOwner().ConsoleCommand("get" @ CusInvSelectorPath);
rebuild/Shell/Classes/MenuSelectors.uc:166: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strSelectorPath));
rebuild/Shell/Classes/MenuSelectors.uc:168: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strSelectorFullPath));
rebuild/Shell/Classes/MenuSelectors.uc:170: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strSelectorSwitchPath));
rebuild/Shell/Classes/MenuSelectors.uc:172: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strInvSelectorPath));
rebuild/Shell/Classes/MenuStart.uc:171: val = int(GetPlayerOwner().ConsoleCommand("get"@c_strDifficultyNumberPath));
rebuild/Shell/Classes/MenuStart.uc:192: diffnum = int(GetPlayerOwner().ConsoleCommand("get "@c_strDifficultyNumberPath));
rebuild/Shell/Classes/MenuStart.uc:442: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@KeyIn@MENU_UP_BUTTON) == "1")
rebuild/Shell/Classes/MenuStart.uc:447: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@KeyIn@MENU_DOWN_BUTTON) == "1")
rebuild/Shell/Classes/MenuStart.uc:452: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@KeyIn@MENU_LEFT_BUTTON) == "1")
rebuild/Shell/Classes/MenuStart.uc:457: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@KeyIn@MENU_RIGHT_BUTTON) == "1")
rebuild/Shell/Classes/MenuStart_AWP.uc:95: diffnum = int(GetPlayerOwner().ConsoleCommand("get "@c_strDifficultyNumberPath));
rebuild/Shell/Classes/MenuVideo.uc:233: strDefaultRes = GetPlayerOwner().ConsoleCommand("GetCurrentRes");
rebuild/Shell/Classes/MenuVideo.uc:289: flag = bool(GetPlayerOwner().ConsoleCommand("GetFullScreen"));
rebuild/Shell/Classes/MenuVideo.uc:298: else if (bool(GetPlayerOwner().ConsoleCommand("get" @ BorderlessWindowPath)))
rebuild/Shell/Classes/MenuVideo.uc:312: intval = Max(0, int(GetPlayerOwner().ConsoleCommand("GetDisplayCount")) - 1);
rebuild/Shell/Classes/MenuVideo.uc:335: TripleBufferCheckbox.SetValue(bool(GetPlayerOwner().ConsoleCommand("get" @ TripleBufferPath) ) );
rebuild/Shell/Classes/MenuVideo.uc:337: OpenGLCheckbox.SetValue(bool(GetPlayerOwner().ConsoleCommand("GETRENDERDEVICEOGL")));
rebuild/Shell/Classes/MenuVideo.uc:341: WidescreenStretchCheckbox.SetValue(bool(GetPlayerOwner().ConsoleCommand("get" @ WidescreenStretchPath) ) );
rebuild/Shell/Classes/MenuVideo.uc:351: str = GetPlayerOwner().ConsoleCommand("GetCurrentRes");
rebuild/Shell/Classes/MenuVideo.uc:355: val = int(float(GetPlayerOwner().ConsoleCommand("get"@BrightnessPath)) * 10);
rebuild/Shell/Classes/MenuVideo.uc:359: val = int(float(GetPlayerOwner().ConsoleCommand("get"@ContrastPath)) * 10);
rebuild/Shell/Classes/MenuVideo.uc:363: val = int(float(GetPlayerOwner().ConsoleCommand("get"@GammaPath)) * 10);
rebuild/Shell/Classes/MenuVideo.uc:611: SafeRes = GetPlayerOwner().ConsoleCommand("GetCurrentRes");
rebuild/Shell/Classes/MenuVideo.uc:614: bCurrentlyIsFullScreen = bool(GetPlayerOwner().ConsoleCommand("GetFullScreen"));
rebuild/Shell/Classes/MenuVideo.uc:620: bDesiredFullScreen = bool(GetPlayerOwner().ConsoleCommand("get ini:Engine.Engine.ViewportManager StartupFullscreen"));
rebuild/Shell/Classes/MenuVideo.uc:627: CurrentDisplayNumber = int(GetPlayerOwner().ConsoleCommand("GETCURRENTDISPLAYNUMBER"));
rebuild/Shell/Classes/MenuVideo.uc:641: FOV = float(GetPlayerOwner().ConsoleCommand("get" @ FOVPath));
rebuild/Shell/Classes/MenuVideo.uc:656: bCurrentlyIsFullScreen = bool(GetPlayerOwner().ConsoleCommand("GetFullScreen"));
rebuild/Shell/Classes/MenuVideo.uc:682: SafeDepth = GetPlayerOwner().ConsoleCommand("GetCurrentColorDepth");
rebuild/Shell/Classes/MenuVideo.uc:708: bIsFullScreen = bool(GetPlayerOwner().ConsoleCommand("GetFullScreen"));
rebuild/Shell/Classes/MenuVideo.uc:957: if (GetPlayerOwner().ConsoleCommand("GetCurrentColorDepth") == NewDepth)
rebuild/Shell/Classes/MenuVideo.uc:961: if (bool(GetPlayerOwner().ConsoleCommand("GetFullScreen")))
rebuild/Shell/Classes/MenuVideo.uc:1105: NextRes = GetPlayerOwner().ConsoleCommand("GETSUPPORTEDRESOLUTION INDEX=0");
rebuild/Shell/Classes/MenuVideo.uc:1133: NextRes = GetPlayerOwner().ConsoleCommand("GETSUPPORTEDRESOLUTION INDEX="$Index);
rebuild/Shell/Classes/ShellRootWindow.uc:1151: CurRes = ViewportOwner.Actor.ConsoleCommand("GetCurrentRes");
rebuild/Shell/Classes/WorkshopGameModsPage.uc:18: KeepCheck.bChecked = bool(GetPlayerOwner().ConsoleCommand("get"@KeepModPath));
rebuild/Shell/Classes/WorkshopGameModsPage.uc:80: MutatorList = GetPlayerOwner().ConsoleCommand("get"@ModListPath);
rebuild/Shell/Classes/WorkshopStartMatchCW.uc:103: val = int(GetPlayerOwner().ConsoleCommand("get"@c_strDifficultyNumberPath));
rebuild/Shell/Classes/WorkshopStartMatchCW.uc:279: val = int(GetPlayerOwner().ConsoleCommand("get"@c_strDifficultyNumberPath));
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:148: flag = bool(GetPlayerOwner().ConsoleCommand("get"@OverwritePath));
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:152: fVal = float(GetPlayerOwner().ConsoleCommand("get"@BobPath));
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:157: fVal = float(GetPlayerOwner().ConsoleCommand("get"@GlowPath) );
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:162: fVal = float(GetPlayerOwner().ConsoleCommand("get"@WFOVPath) );
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:167: fVal = float(GetPlayerOwner().ConsoleCommand("get"@XOffsetPath) );
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:172: fVal = float(GetPlayerOwner().ConsoleCommand("get"@YOffsetPath) );
rebuild/Shell/Classes/xPatchMenuViewmodels.uc:177: fVal = float(GetPlayerOwner().ConsoleCommand("get"@ZOffsetPath) );
rebuild/Shell/Classes/xPatchMenuWeapons.uc:241: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ MuzzleFlashPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:245: flag = bool(GetPlayerOwner().ConsoleCommand("get"@DynamicLightsPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:253: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ GlockPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:261: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ RevolverPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:265: flag = bool(GetPlayerOwner().ConsoleCommand("get"@GrenadePath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:269: flag = bool(GetPlayerOwner().ConsoleCommand("get"@SuperRiflePath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:273: flag = bool(GetPlayerOwner().ConsoleCommand("get"@BaseballPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:276: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ShellsPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:279: fVal = float(GetPlayerOwner().ConsoleCommand("get" @ ShellsLifetimePath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:282: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ KeepBloodPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:285: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ RandomGunsPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:288: flag = bool(GetPlayerOwner().ConsoleCommand("get"@DualSFXPath));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:293: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strWeaponSwitch));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:298: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strWeaponEmpty));
rebuild/Shell/Classes/xPatchMenuWeapons.uc:301: flag = bool(GetPlayerOwner().ConsoleCommand("get"@c_strDualWieldSwapPath));
rebuild/Shell/Classes/xPatchPageClassic.uc:472: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicLoadPath));
rebuild/Shell/Classes/xPatchPageClassic.uc:480: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicHandsPath));
rebuild/Shell/Classes/xPatchPageClassic.uc:484: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ ClassicAnimsPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:488: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ ClassicIconsPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:492: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicZombiesPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:496: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicCarsPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:500: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicDudePath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:504: flag = bool(GetPlayerOwner().ConsoleCommand("get"@MeleeBloodPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:508: flag = bool(GetPlayerOwner().ConsoleCommand("get"@NoAWWeaponsPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:512: flag = bool(GetPlayerOwner().ConsoleCommand("get"@AllowExceptionsPath$RGStr));
rebuild/Shell/Classes/xPatchPageClassic.uc:542: ClassicLoadCheckbox.bChecked = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicLoadPath));
rebuild/Shell/Classes/xPatchPageMain.uc:234: flag = bool(GetPlayerOwner().ConsoleCommand("get" @ RandomGunsPath));
rebuild/Shell/Classes/xPatchPageMain.uc:240: flag = bool(GetPlayerOwner().ConsoleCommand("get"@BloodPath));
rebuild/Shell/Classes/xPatchPageMain.uc:244: flag = bool(GetPlayerOwner().ConsoleCommand("get"@FoodPath));
rebuild/Shell/Classes/xPatchPageMain.uc:248: flag = bool(GetPlayerOwner().ConsoleCommand("get"@CatnipPath));
rebuild/Shell/Classes/xPatchPageMain.uc:252: flag = bool(GetPlayerOwner().ConsoleCommand("get"@DualSFXPath));
rebuild/Shell/Classes/xPatchPageMain.uc:262: flag = bool(GetPlayerOwner().ConsoleCommand("get"@MultiPath));
rebuild/Shell/Classes/xPatchPageMain.uc:274: flag = bool(GetPlayerOwner().ConsoleCommand("get"@MoveAchievementsPath));
rebuild/Shell/Classes/xPatchPageMain.uc:282: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ClassicBackgroundPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:191: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ MuzzleFlashPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:195: flag = bool(GetPlayerOwner().ConsoleCommand("get"@DynamicLightsPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:203: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ GlockPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:211: iVal = int(GetPlayerOwner().ConsoleCommand("get" @ RevolverPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:215: flag = bool(GetPlayerOwner().ConsoleCommand("get"@GrenadePath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:219: flag = bool(GetPlayerOwner().ConsoleCommand("get"@SuperRiflePath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:223: flag = bool(GetPlayerOwner().ConsoleCommand("get"@BaseballPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:226: flag = bool(GetPlayerOwner().ConsoleCommand("get"@ShellsPath));
rebuild/Shell/Classes/xPatchPageWeapons.uc:229: fVal = float(GetPlayerOwner().ConsoleCommand("get" @ ShellsLifetimePath));
rebuild/UDebugMenu/Classes/UDebugRootWindow.uc:53: if (bool(Master.BaseMenu.ViewportOwner.Actor.ConsoleCommand("ISKEYDOWN 17")))	// IK_Ctrl == 17
rebuild/UDebugMenu/Classes/UDebugVideoClient.uc:103: ResolutionCombo.SetValue(GetPlayerOwner().ConsoleCommand("GetCurrentRes"));
rebuild/UDebugMenu/Classes/UDebugVideoClient.uc:106: Brightness = int(float(GetPlayerOwner().ConsoleCommand("get ini:Engine.Engine.ViewportManager Brightness")) * 10);
rebuild/UDebugMenu/Classes/UDebugVideoClient.uc:115: if(GetPlayerOwner().ConsoleCommand("GetCurrentRes") != ResolutionCombo.GetValue())
rebuild/UDebugMenu/Classes/UDebugVideoClient.uc:168: OldSettings = GetPlayerOwner().ConsoleCommand("GetCurrentRes");
rebuild/UTBrowser/Classes/UMenuServerSetupPage.uc:88: DoUplinkCheck.bChecked = GetPlayerOwner().ConsoleCommand("get IpDrv.UdpServerUplink DoUplink") ~= "True";
rebuild/UTBrowser/Classes/UTBrowserServerGrid.uc:59: SortTypeSave = int(GetPlayerOwner().ConsoleCommand("get" @ SortTypePath));
rebuild/UTBrowser/Classes/UTBrowserServerGrid.uc:60: SortDescendSave = int(GetPlayerOwner().ConsoleCommand("get" @ SortDescendPath));
rebuild/UTBrowser/Classes/UTServerSetupPage.uc:44: GamePasswordEdit.SetValue(GetPlayerOwner().ConsoleCommand("get" @ GAME_PASSWORD_LOCATION @ "GamePassword"));
rebuild/UTServerAdmin/Classes/UTServerAdmin.uc:898: OutStr = Level.ConsoleCommand(SendStr);
rebuild/UTServerAdmin/Classes/UTServerAdmin.uc:1650: GamePassword = Level.ConsoleCommand("get" @ GAME_PASSWORD_LOCATION @ "GamePassword");
rebuild/UWindow/Classes/JoyMouseInteraction.uc:38: if (PlayerLocal.ConsoleCommand("ISKEYBIND"@Key@MOUSE_X_AXIS) == "1")
rebuild/UWindow/Classes/JoyMouseInteraction.uc:65: if (PlayerLocal.ConsoleCommand("ISKEYBIND"@Key@MOUSE_Y_AXIS) == "1")
rebuild/UWindow/Classes/UWindowConsoleClientWindow.uc:35: if( !Root.ConsoleCommand( s ) )
rebuild/UWindow/Classes/UWindowRootWindow.uc:642: FullScreen = bool(GetPlayerOwner().ConsoleCommand("GETFULLSCREEN"));
rebuild/UWindow/Classes/UWindowWindow.uc:1975: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:1980: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@CONFIRM_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:1989: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@BACK_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:1998: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_UP_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2004: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_DOWN_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2010: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_LEFT_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2016: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_RIGHT_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2095: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_UP_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2097: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_DOWN_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2099: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_LEFT_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2101: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_RIGHT_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2113: if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_UP_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2119: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_DOWN_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2125: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_LEFT_BUTTON) == "1")
rebuild/UWindow/Classes/UWindowWindow.uc:2131: else if (Root.GetPlayerOwner().ConsoleCommand("ISKEYBIND"@Key@MENU_RIGHT_BUTTON) == "1")
```

---
尾部署名：amend 前 SHA 见 `git log -1 --format=%H` 第一条（本次 commit 前的 HEAD），实际 HEAD 以 `git log -1 --format=%H` 执行结果为准。

提交信息：Add T20-05 SaveGame trigger, DeleteSave, SaveResult semantics, PreSaveGame property exchange with callsites (step 11); rewrite native/17_NATIVE_SAVEGAME_TRIGGER_CALLSITES.csv and native/NATIVE_SAVEGAME_TRIGGER_REPORT.md with instruction-level evidence; fix 14/16 report counts.
分支：rebuild/stp-ucc-trial
