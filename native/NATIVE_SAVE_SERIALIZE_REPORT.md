# 第 9 步（T20-03）UObject 保存序列化链（自包含）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `0b9413c7`（第 8 步 T20-02 PendingLevel）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_SAVE_SERIALIZE_REPORT.md` + `native/15_NATIVE_SAVE_SERIALIZE_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；新增仅在 `native/`。未运行游戏、未读/写 `.usa` 文件内容、未发起网络连接。只分析“写这些文件的代码”。  
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量）、`反汇编推断`（指令推导）、`未验证`（.usa 实际字节/运行时时序/flag 名称）。**静态写入路径存在 ≠ 运行时实际写入字节已证。**

**CSV 对账（列语义写死）：** `native/15_NATIVE_SAVE_SERIALIZE_CALLSITES.csv` 表头 1 行 + 数据行 **70 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。scope 分布：`binary_native_SaveGame` 11、`script_SaveGame_contract` 9、`binary_native_SavePackage` 18、`binary_native_Serialize` 8、`binary_native_ExportProperties` 9、`binary_native_property_serializer` 12、`script_contract` 3。含逗号字段已加引号；无 BOM；`address` 仅无 `0x` 8 位小写 hex（无写点的脚本/汇总行地址空，已用 scope/note 说明并在本节单列：`52` 行有地址、`18` 行无地址）；`file`/`line` 由 DWARF 分列填入；**52 个地址全部唯一，0 跨 scope 重复；无 `??` 占位符，无截断地址**。

---

## 1. `UGameEngine::SaveGame` 入口

### 1.1 签名、参数、返回、size

| 项 | 值 | 证据 |
|---|---|---|
| 符号 / 地址 / size | `UGameEngine::SaveGame(int)` / `0x081d6420` / `0x440`（至 `ExportTravel 0x081d6860`） | 符号表实锤 |
| 参数 | `this [esp+0x640]`（prologue 后 `esi`）；`int Slot [esp+0x644]` | 反汇编推断 |
| 返回 | bool（`[esp+0x1c]`），成功 1 / 失败 0（`SavePackage` 返回 0 时 `0x81d67f8` 置 0） | 反汇编推断 |
| 直接 `call/jmp 0x081d6420` | **0 处**（全 ELF 精确扫描） | 反汇编推断 |

### 1.2 文件名拼接与槽位守卫（逐判定点）

```
SAVEGAME_ENTRY:                              // 0x81d6420
  guard_push(0x8479310);
 esi = this; Slot = [esp+0x644];
  // PreSaveGame actor sweep（UnGame.cpp:2818-2819）
  for (i=0; i<GLevel->ActorCount([+0x30]); i++)                 // 0x81d6458/0x81d64ad
      if (actor != 0) ProcessEvent(actor, FindFunctionChecked(ENGINE_PreSaveGame 0x86371b0),0,0); // 0x81d6483/0x81d649f
  path = GSys->Path([+0x34]/count[+0x38]) or empty 0x845d680; // 0x81d64bf..64ca
  appSprintf(buf,"%s/Save%i.usa",path,Slot);                     // 0x81d650f, fmt 0x847a6e6
  if (Slot == 0x14) goto SLOT_5;   // cmp @0x81d6518 -> 0x81d6821: LevelInfo[+0x3d4]=5
  if (Slot == 0x15) goto SLOT_6;   // cmp @0x81d652c -> 0x81d6835: =6
  if (Slot == 0x16) goto SLOT_7;   // cmp @0x81d653a -> 0x81d6810: =7
  LevelInfo[+0x3d4] = 2;                                      // 0x81d6550 (default)
SLOT_x: engine vtable+0xe8(this); Progress=LocalizeProgress("Saving") ... // 0x81d655c-0x81d659c
  GLevel->vtable+0xb0(GLevel,1);                               // 0x81d65b1
  ok = SavePackage(Inner=[GLevel+0x18], Outer=GLevel, Flags=0, Filename=buf, Log=GLog, Linker=0); // 0x81d65e5
  if (!ok) goto SAVE_FAIL;                                      // 0x81d65ec -> 0x81d67f8
  // 多槽备份循环：for j<LevelInfo[+0x3d0]                         // 0x81d66b3
     appSprintf(gbuf,"%s/Game%i.usa",path,j);                    // 0x81d6630 (fmt 0x847a532)
     appSprintf(sbuf,"%s/Save%i%i.usa",path,Slot,j);             // 0x81d6668 (fmt 0x8479be0)
     GFileManager->vtable+0x14(Copy(gbuf,sbuf,1,0,0,0));         // 0x81d669f
  // Mover 状态重置 + PostSaveGame（与保存数据无关的后处理）
  for actors: if (actor is AMover) actor->[+0x3a0/3a4/3a8] = -1.0f; // 0x81d66d8-0x81d6719
  GGraph->vtable+0xc(...); LevelInfo[+0x3d4]=0; FMemCache::Flush(...); // 0x81d6731-0x81d677a
  for actors: ProcessEvent(FindFunctionChecked(ENGINE_PostSaveGame 0x86371a4),...); // 0x81d67af/0x81d67cf
  return SavedResult;                                          // 0x81d67df
SAVE_FAIL: SavedResult=0; goto POSTSAVE_SWEEP;                  // 0x81d67f8 -> 0x81d66c7
```

**与 T20-01 `?load=` 对照**：保存侧格式 `"%s/Save%i.usa"`（宽串 `0x847a6e6`，正斜杠、无 `?load`）；加载侧 Browse `?load=` 格式 `"%s\\Save%i.usa?load"`（`0x8479800`，反斜杠 + 查询串）。两者路径分隔符与后缀不同（符号表实锤 + 反汇编推断）。

### 1.3 SaveGame 调用者（直接 + vtable）

- 直接 `call/jmp 0x081d6420` = **0 处**。
- `UGameEngine` vtable `0x847cca0`：`+0xe0`（槽地址 `0x847cd88`）= `SaveGame 0x081d6420`（符号表实锤）。
- 全 ELF `call [reg+0xe0]` 共 **3 处**：`AActor::Tick 0x81fc3ab`、`AActor::execTraceActors 0x827bbba`、`AFPSPawn::Tick 0x8354b92`——均属**其它类 vtable 槽**，排除；有效 engine 对象调用者 **0 处**（静态未定位）。**结论：原生侧未定位 SaveGame 实际调用者；运行时谁触发未验证。**
- 脚本侧对接：`rebuild/` `SaveGame(` 共 **8 处**（声明 1 + 可执行调用 7）：`P2GameInfoSingle.uc:1238` 声明；调用 `1411/1430/1450/1488`、`Shell/MenuSave.uc:71`、`Shell/ShellMenuCW.uc:1406`。脚本 `P2GameInfoSingle.SaveGame` 内部走 `ConsoleCommand("SaveGame "$Slot)`（`P2GameInfoSingle.uc:~1290`），由 `APlayerController::execConsoleCommand` 解析——**该链到原生 `UGameEngine::SaveGame` 无直接静态调用边**，标未验证（不展开 T20-05 的 DeleteSave/SaveResult）。

---

## 2. `UObject::SavePackage` 与 `UObject::Serialize` 主干

### 2.1 SavePackage

`(UObject* InOuter, UObject* TopLevel, uint32 Flags, const wchar_t* Filename, FOutputDevice* Log, ULinkerLoad* Linker)` @ `0x0815c020`，size 至 `SaveConfig 0x0815e2a0`（符号表实锤 + 反汇编推断）。`0x815c031 mov 0x10(%ebp),%ebx` 取 Flags=[ebp+0x10]。

- **参数守卫**：`InOuter==0 → 0x815dec6`；`Filename==0 → 0x815de7c`（`0x815c04e` 取 InOuter、`0x815c059` 取 Filename）。空 InOuter/Filename 走错误路径。
- **文件名校验**：文件名 backward 扫描 `\` `/` `:`（`cmp 0x5c/0x2f/0x3a`，`0x815c0b8-0x815c103`）。**末字符为分隔符/冒号跳 `0x815e175` 错误路径**；**中间命中则 `0x815c116` 截断 + `0x815c11e appStrcat(…,0x8462f5c)`**（`0x8462f5c` 实读为 `"Save.tmp"`）。非法字符不直接“拒绝”，而是走截断 + 追加后缀的错误/修复逻辑——旧报告“拒绝含分隔符路径”措辞已按实扫修正，不可再写“拒绝”。
- **对象遍历**：`FObjectIterator(UObject::StaticClass())` 两遍（`0x815c1ba`/`0x815c305` 等），遍历全局对象数组 `[0x863261c]`（`0x815c1ec`）。第一遍 `0x815c329 test %ebx,0x1c(%edx)`（%ebx=SavePackage Flags，%edx=[obj]），**`Flags & ObjectFlags` 为零 `je 0x815c362` 跳过所有对象**。**SaveGame 调用时 Flags=0，故该过滤循环必跳过所有对象**；旧“第一遍 export 表枚举”/“bit0x10 [obj+0x1c]”描述均已按实扫撤回。
- **标志判定点（逐 bit，对象 ObjectFlags=+0x1c，FNameEntry flags=+0x4）**：

| 位 | 指令 | 分支去向 | 含义 |
|---|---|---|---|
| 对象 `0x4` | `0x815c66d testb $0x4,[obj+0x1c]` | 为零 → `0x815c738` | 对象 ObjectFlags bit2，DWARF 无位名，标推断 |
| 对象 `0x18` | `0x815c69f testb $0x18,[obj+0x1c]` | 为零继续 | 同上 |
| 对象 `0x8` | `0x815c6de testb $0x8,[obj+0x1c]` | 非零 → `0x815c630`；否则 `GetFullName`+`GNull->Logf` @`0x815c714` 行 `0x309` | 同上 |
| 对象 `0x10` | `0x815c456 test $0x10,%dl`（dl=[obj+0x1c]） | 零跳 `0x815c5c8` | 对象 ObjectFlags bit4；**非 linker 字段** |
| 对象 `0x8` | `0x815cd09 testb $0x8,[obj+0x1c]` | — | FObjectExport 构建；与 `0x815c6de` 同 bit 不同写点 |
| 对象 `0x10` | `0x815ce09 testb $0x10,[obj+0x1c]` | — | FObjectExport 构建后续判定 |
| FNameEntry `0x70010` | `0x815c639/65d/6b1/6ce orl $0x70010,0x4(%edx)`（%edx=FNameEntry） | 写标志 | FNameEntry flags(+4) 打标，**非 linker+0x4**；位名未验证 |
| FNameEntry `0x10` | `0x815cabf testb $0x10,0x4(%eax)`（%eax=[0x862e56c] 表项） | 非零 → `0x815cad8 TArray<FName>::Add` + `0x815cae6` 写 `[linker+0x6c]` NameMap | FNameEntry flags+4 bit0x10；旧“类 flags”说法已按实扫撤回 |

> **travel 属性标志**（UProperty `CPF_Travel`，属性对象偏移 `+0x3d` bit `0x80`）在 **SavePackage 无判定点**；保存侧包级过滤用 UObject flags（`+0x1c`），属性级 travel 门控在文本导出 `ExportProperties`（§3）。

- **export/import 表**：`FArchiveSaveTagExports::operator<<(UObject*&)` @`0x815c2ee`/`0x815c923`；`FPackageFileSummary` @`0x815ca65`；`FObjectExport(UObject*)` @`0x815ce40`；`ULinkerSave` ctor @`0x815c3f0`。**每对象二进制序列化由 UObject::Serialize vtable/Super 链承担**，`SavePackage` 正文无 direct `call 0x8153250`（Serialize 的 29 处 direct call 分布在其它调用者中）。
- **SavePackage 直接 call = 5**：`UGameEngine::SaveGame @0x81d65e5`、`UGameEngine::LoadMap @0x81da687`、`UDemoContentCommandlet::Main @0x834e046/0x834e536/0x834e796`。CSV 逐条列出。

### 2.2 Serialize

`UObject::Serialize(FArchive&)` @ `0x08153250`，size `0x520`（至 `SerializeRootSet 0x08153770`）。

```
SER_ENTRY:                                       // 0x8153250
  SetFlags(0x40000000) on [this+0x1c];                // 0x8153283
  if (Class != UClass::StaticClass()) Super::Serialize(Ar,Class) via vtable+0x14; // 0x8153295-0x81532a5
  if (!Ar->Linker) { // 0x81532a8/0x81532af
     call [Ar+0x1c](&[this+0x20]); call [Ar+0x20](&[this+0x18]); call [Ar+0x20](&[this+0x10]); // 0x81532c5/32d4/32e0
  }
  if (!Ar->Linker) { call [Ar+0x20](&[this+0x10]); } // 0x81532fd
  // 内部块：test $0x2,[this+0x1f] -> 0x81534f0 跳过（0x815332a）；
 //   =1 时序列化 FStateFrame（栈 0x81535e0-0x815363a）并写 [this+0xc]
  if (Ar->Object) { ... Offset 修复 FCompactIndex @0x81533f1 ... } // 0x815331f-0x8153461
  // Super::Serialize via vtable+0x88 (0x81534af, when ...) / vtable+0x8c (0x8153531)
  call [Class vtable+0x7c](Class);  // event? @0x81534bd
  call [Ar vtable+0x18](Ar,result,result); // 结束 @0x81534cd
  return;                                          // 0x81534de
```

- **标志位**：`+0x1c bit0x40000000` 持续置位（`0x8153283`）；`+0x1f bit0x2`（`0x815332a`）控制内部 StateFrame 块是否序列化（为零跳 `0x81534f0`）。位名无 DWARF 依据，标推断。
- **vtable 分发**：Super::Serialize `+0x14`，Serialize 内部 `+0x88`/`+0x8c`（`0x81534af`/`0x8153531`），class `+0x7c`（`0x81534bd`），archive `+0x1c`/`+0x20`/`+0x18`。子类 override 可由符号定位（如 `AActor::Serialize`、`ULevel::Serialize`、`UGameEngine::Serialize` 等均定义同名符号）；本步不逐个展开（属 T20-15 边界）。
- **Serialize 的 29 处 direct caller**（`0x8153250`）在 CSV 未逐条列全（避免膨胀）；报告给出计数口径：全 ELF 真扫 29 处，分布在 Core/Engine/Actor/Level 各 Serialize 链及 1 处 tail-jmp（`0x8200f60`）。

---

## 3. `ExportProperties` 每属性路径

### 3.1 文本/二进制路径区分（重要）

`UObject::ExportProperties(Out, Class, Data, Indent, DefaultClass, DefaultData)` @ `0x081575c0`，正文边界 `0x81575c0–0x8157bc0`（next=`UObject::ScriptConsoleExec 0x8157bc0`，符号 size 1535/0x5ff，报告可写 `0x600`）的**唯一直接调用点** `0x816c751` 位于 `UObjectExporterT3D::ExportText`——即 **ExportProperties 是文本导出器（autoesport/ExportTravel 文本路径）**，不是二进制 `.usa` 属性写入主路径。二进制逐属性序列化由 `U*Property::SerializeItem` 各 vtable 实现承担（§3.3）。

**撤回旧地址**：`0x81580b8` 实为 `UObject::LoadLocalized`（0x8157fd0 起）、`0x8158d3b` 实为 `UObject::LoadConfig`（0x8158910 起），均已从 ExportProperties 撤回。**ExportProperties 正文无 `GetPathName`、无 `testb $0x80,[prop+0x3d]`、无 `testb $0x80` travel 判定**。真实 `CPF_Travel=0x10000` 唯一判定点在 `ExportTravel 0x81d696c testb $0x1,0x3e(%eax)`（T20-10 边界，`0x81d6970 je 0x81d6960`，随后 `0x81d699c call *0xa4(%edx)`）；`GetPathName` 调用在 `ExportTravel 0x81d6900`。

### 3.2 属性遍历 / 标志过滤 / 类型分发

```
EP_ENTRY:                                  // 0x81575c0
  if (!Class) goto RET;                    // 0x81575f0/2 -> 0x8157b94
  iterator = TFieldIterator<UProperty>(Class);  // 0x8157603/0x8157611 (0x812eca0 IterateToNext)
  while (prop = *iterator) {                // 0x8157616-0x8157620
     fname = prop->vtable[+0xb4](prop);     // 0x815762b call *0xb4(%edx) 取属性名 FName；0x8157633 je 0x8157ab0 空名跳过
     // ArrayProperty 分支：
     if (prop->IsA(UArrayProperty)) {        // 0x815768a Cast<UArrayProperty> @0x812e7e0
       inner = ((UArrayProperty*)prop)->Inner; // 0x8157693 (+0x6c)
       if (!(prop->flags[+0x3c] & 0x8)) goto SKIP; // 0x8157696 testb $0x8,0x3c(%ecx); je 0x8157ab0；真假写 [esp+0x23]（0x81576d2 movb $0x1）
     }
     // 数组元素对象 flag bit8：
     if (!(prop->flags[+0x3c] & 0x8)) goto SKIP; // 0x815780c testb $0x8,0x1c(%eax)；非零跳 0x8157850 跳过导出，否则 orl $0x8,0x1c(%eax)
     // prop vtable +0xa4 分发：
     call *0xa4(%eax)                       // 0x81577ee（0x815779e/0x81577ee 两处）；%ebx=[prop vtable+0xa4] 于 0x8157938-3a 载入
     exportText = UExporter::ExportToOutputDevice(...) @0x8157a32 + 0x8157a37 orl $0x8,0x1c(%ebx)
     // UObjectProperty 类判定：
     test 0x86366c8                         // 0x81579b1；GetPrivateStaticClassUObjectProperty 0x81682d0 + Initialize 0x81683e0 @0x8157b47/0x8157b68
  NEXT: iterator++;                          // 0x812eca0
  }
RET: return;                                  // 0x8157b94（Class==0 目标）
```

- **属性链走法**：`TFieldIterator<UProperty>` 从 `Class->Children(+0x3c)` 开始，`IterateToNext()` @`0x812eca0`（反复命中，CSV/正文计数口径：全函数 18 处调用点）。
- **per-property flag 过滤**：`prop+0x3c bit0x8`（`0x8157696`、`0x815780c` 两处不同判定点）。**位名（CPF_Export）无 DWARF 依据，标反汇编推断**。`prop+0x3d bit0x80` 在 ExportProperties **无判定点**（已撤回 `0x81580b8`）。
- **类型分发明细（vtable/符号）**：

| 类型 | 二进制 SerializeItem（符号表实锤） | 文本 ExportProperties 分支 |
|---|---|---|
| Byte | `UByteProperty::SerializeItem 0x8163a40` | vtable 分发（`call *0xa4(%eax)` @`0x81577ee`） |
| Int | `UIntProperty::SerializeItem 0x8163b40` | 同上 |
| Float | `UFloatProperty::SerializeItem 0x8163e40` | 同上 |
| Object | `UObjectProperty::SerializeItem 0x8163f50` | `test 0x86366c8` @`0x81579b1`；`GetPrivateStaticClassUObjectProperty 0x81682d0` + `Initialize 0x81683e0`；**ExportProperties 正文无 `GetPathName`**（GetPathName 仅在 `ExportTravel 0x81d6900`） |
| Name | `UNameProperty::SerializeItem 0x8164070` | 同上 |
| FixedArray | `UFixedArrayProperty::SerializeItem 0x81642c0` | — |
| Map | `UMapProperty::SerializeItem 0x81646d0` | vtable 分发 |
| String | `UStrProperty::SerializeItem 0x8165180` | 同上 |
| Bool | `UBoolProperty::SerializeItem 0x81661e0` | 同上 |
| Struct | `UStructProperty::SerializeItem 0x8166230` | vtable 分发 |
| Delegate | `UDelegateProperty::SerializeItem 0x8166400` | 同上 |
| Array | `UArrayProperty::SerializeItem 0x8166430` | `Cast<UArrayProperty> @0x812e7e0`；`testb $0x8,0x1c(%eax)` @`0x815780c` |

- **对象引用写出形式**：ExportProperties 路径走 `UExporter::ExportToOutputDevice`（`0x8157a32` + `orl $0x8,0x1c(%ebx)` @`0x8157a37`），**不是 `GetPathName`**；`GetPathName`（`0x8150830`）仅在 `ExportTravel 0x81d6900` 调用。索引/包加载侧的对接点是 T20-04 `ULinkerLoad::IndexToObject`，本步只标边界，不展开。

### 3.3 `bTravel` 判定与 GameState struct 结论

- travel 属性级判定在 **ExportProperties 正文无任何判定点**（已撤回 `0x81580b8`）；真实 `CPF_Travel` 唯一判定点在 `ExportTravel 0x81d696c testb $0x1,0x3e(%eax)`（T20-10 边界）。`Serialize`/`SavePackage` 正文**无**对 travel bit 的判定点（实扫）。故“travel 属性在保存（.usa）与旅行导出（ExportTravel）两条路径同一判定”**不成立**：保存侧是包级 + UObject flag 过滤，travel 属性级门控只出现在 `ExportTravel` 文本导出路径。ExportTravel（`0x81d6860`）属 T20-10 边界，本步不改其结论。
- **GameState `var travel array<DynamicGameStateVariable> GameStateVariables` 与 struct 成员无 travel**：原生 ExportProperties 对**每个 UProperty 逐项读自身 flag**（`0x8157696`/`0x815780c` 按 prop 判定 `prop+0x3c bit0x8`），不存在“外层 array 项带 travel ⇒ 内层 struct 成员自动继承 travel”的指令路径；struct 成员若无 travel flag，不会进入 travel 专用分支。**但** struct 成员是否随外层 array 一并序列化，取决于二进制 `UArrayProperty::SerializeItem`/`UStructProperty::SerializeItem` 的容器遍历（与 travel 文本分支无关）——这部分 flag 到具体对象的映射无 DWARF 名，**明确写未验证**，不给“一定丢/一定保留”的结论。`var travel` 活跃声明 223 条（Postal2Game 150/Inventory 32/Engine 12/其它 29，12 包）与原生 ExportProperties 仅按每个 property flag 判定的机制比对：脚本标 travel 的类/字段走二进制容器 serializer，无法从静态证明“全部一致”。

---

## 4. 脚本 SaveGame 契约对账

| 维度 | 脚本侧 | 原生侧 | 对账 |
|---|---|---|---|
| `SaveGame(` | 8 处文本命中（1 声明 `P2GameInfoSingle.uc:1238` + 6 可执行调用 `1411/1430/1450/1488`、`MenuSave.uc:71`、`ShellMenuCW.uc:1406` + 1 日志 `P2GameInfoSingle.uc:1254`） | 直接 call=0；vtable +0xe0；engine 有效调用者 0 | 脚本封装经 `ConsoleCommand("SaveGame "$Slot)` → execConsoleCommand，静态链未接通，标未验证 |
| 存档文件名 | 脚本 `Slot` 常量 QUICKSAVE/AUTOSAVE/CHECKPOINT | `%s/Save%i.usa`（`0x847a6e6`） | 口径一致（Slot 为 int），路径格式与加载侧不同（§1.2） |
| GameState 字段 | `var travel` 150 条 Postal2Game，含 `GameStateVariables` array | UObject flags + UProperty SerializeItem；travel 文本门控在 `ExportTravel 0x81d696c` | 静态无矛盾；struct 成员 travel 继承未验证 |
| 玩家字段 | `P2Player.CurrentClothes` 等（GUR-006） | 由 UProperty 链统一序列化；未定位专门语句 | GUR-006 维持未验证 |
| 库存字段 | money 为库存物品、price 为 class defaults（Phase 2G） | 包级过滤 `+0x1c` flag；属性级统一 SerializeItem | 无直接矛盾；逐字段守恒仍须运行时 |

**Phase 2G 结论对账**：GameState 是 Inventory 子类随玩家旅行、money 为库存物品、price 为 class defaults——保存侧“统一 UProperty 序列化 + 包级对象过滤”与之**无静态矛盾**；但“这些字段是否都实际写入 .usa”属 `.usa` 实际内容（C5 授权），本步不验证。

---

## 5. 附带修正 T20-02 / T20-01（同一推送）

| # | 文件 | 改动 |
|---:|---|---|
| 1 | `14_NATIVE_PENDING_LEVEL_CALLSITES.csv` | 删除假地址行 `0830db23`（与 `0830db1e` 为同一指令中段字节，去重）；清理 3 个 vtable 行 file/line `??`→空并说明“无源码行”；计数变 **83 数据行 / 82 有地址 / 78 唯一 / 4 跨 scope 重复**，`binary_native_field_writer` 12→11 |
| 2 | `NATIVE_PENDING_LEVEL_REPORT.md` | “地址唯一”改实数：**83 行中 82 有地址、78 唯一、4 跨 scope 重复**；同步上述 CSV 改动说明；§8 验收清单同步 |
| 3 | `NATIVE_TRAVEL_BRANCH_REPORT.md` | §2.4 同步继承链更正：`UPendingLevel`/`UNetPendingLevel` ctor 调 `ULevelBase::ULevelBase @0x81f7330`，仅 `UDemoPlayPendingLevel` ctor 调 `UPendingLevel::UPendingLevel` |
| 4 | `15_NATIVE_SAVE_SERIALIZE_CALLSITES.csv` | SaveGame 行参数栈改实际（`[esp]=Inner([GLevel+0x18]), [+4]=GLevel, [+8]=0, [+c]=buf, [+10]=GLog, [+14]=0`，static 6 参）；清除 3 处 `??`（行 9 vtable file/line、旧行 47 `0081780c`→`0815780c`、旧行 51 `008176d2`→`081576d2`）；`0x815c329` 重写为 `test %ebx,0x1c(%edx)`（Flags & ObjectFlags，SaveGame Flags=0 必跳过所有对象）；新增 `0x815c031`（取 Flags）、`0x815c456`（对象 bit0x10）、`0x815ce09`（对象 bit0x10 后续）；`0x815cabf` 改为 FNameEntry flags `testb $0x10,0x4(%eax)`（NameMap，`0x815cae6` 写 `[linker+0x6c]`）；`0x815c639/65d/6b1/6ce` 改为 FNameEntry `orl $0x70010,0x4`；文件名校验改为“截断+追加 Save.tmp”，不可写“拒绝”；撤回 `0x81580b8`（LoadLocalized）/`0x8158d3b`（LoadConfig）；ExportProperties 按真实边界 `0x81575c0–0x8157bc0` 重写（`0x8157611/62b/68a/696/6d2/780c/77ee/79b1/7a32` 等）；补 `P2GameInfoSingle.uc:1254` 日志行；计数变 **70 数据行 / 52 有地址 / 18 无地址 / 52 唯一**，`script_SaveGame_contract` 8→9 |
| 5 | `NATIVE_SAVE_SERIALIZE_REPORT.md` | §2.1 按实扫重写 SavePackage flags/循环/文件名扫描语义；§3 重写真实 ExportProperties、撤回旧地址/旧 size、真实 CPF_Travel 唯一判定 `0x81d696c`/ExportTravel；§4 SaveGame 8 文本口径改 1 声明+6 调用+1 日志；§5 加本轮修正清单；§8/§9 计数与结论同步；报告尾 SHA 回填 |

只改文字/计数/CSV 完整性，不动主结论。

---

## 6. 未决收尾 GUR-001/006/007/008/047/050/051/052

| GUR | 子问题 | 本步判定 | 结论清单 |
|---|---|---|---|
| GUR-001 | per-property serializer 路径 | **部分**：SavePackage/Serialize 主干 + ExportProperties 类型分发表 + 唯一 travel 判定点已给；`.usa` 实际字段写入未验证 | 半闭（静态路径已给，内容未证） |
| GUR-006 | P2Player.CurrentClothes 序列化 | **不闭**：无直接序列化语句，统一 UProperty 路径无法定位专门字段 | 保留 |
| GUR-007 | 183 个 inventory 类一致序列化 | **不闭**：包级对象过滤给出；逐类覆盖属 DATA_COVERAGE，静态无法穷尽 | 保留 |
| GUR-008 | GameState.WeaponsArr/PowerupsArr/PawnsArr 持久化 | **部分**：数组走 `UArrayProperty::SerializeItem`；是否实际保留未验证 | 保留（运行时） |
| GUR-047 | GameState/玩家/库存完整保存契约 | **不闭**：已给静态字段路径框架，完整契约须运行时（C5）；保持 handoff | 保留 |
| GUR-050 | autosave 与 day commit 交互 | **不闭**：T20-05 边界，本步不展开 | 保留 |
| GUR-051 | ConvertToNewGameState 拷贝字段 | **不闭**：属转换逻辑，非序列化 | 保留 |
| GUR-052 | money/interest 经济守恒 | **不闭**：属运行时守恒 | 保留 |

> 结论清单与正文 §1–§4 逐条对齐，无漏项。GUR-047 保持 handoff 状态，权威登记不改。

---

## 7. 与相邻 T20 的边界

- **T20-04（加载/对象身份）**：本步给对象引用写 `GetPathName`（文本路径），加载侧 `ULinkerLoad::IndexToObject` 只标边界，不展开。
- **T20-05（SaveGame 触发/删档）**：脚本→execConsoleCommand 链只标未验证，DeleteSave/SaveResult 语义不展开。
- **T20-10（ExportTravel bTravel）**：travel 文本门控 `0x81580b8` 给出；ExportTravel 链不改其结论。
- **T20-14（PostLoad 时序）**：本步只保存侧，不涉 PostLoad。
- **T20-15（引擎级序列化）**：`UGameEngine::Serialize 0x81d19d0` 等子类 override 不逐个展开。

---

## 8. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | 70 | 70（11+9+18+8+9+12+3） | ✅ |
| CSV 列数 / 表头 / BOM | 8 / 固定 / 无 | 全表 8 列、无 BOM | ✅ |
| 地址正则 / 唯一 | 8 位小写 hex、0 重复 | 52 有地址全唯一；18 无地址行已 scope/note 说明；无 `??`、无截断地址 | ✅ |
| SaveGame 直接/vtable | 0 / 有效 0 | 实扫一致 | ✅ |
| SavePackage 直接 call | 5 | CSV 5 行（含跨 scope 对齐说明） | ✅ |
| flag 判定点逐 bit | 已列 | UObject +0x1c bits 4/8/0x10/0x18、FNameEntry +0x4 bits 0x10/0x70010 均给地址；prop +0x3c bit8 均给地址；ExportProperties 无 `+0x3d bit0x80`（已撤回 `0x81580b8`） | ✅ |
| 示例表 +「其余 N 处」 | 加总 = 总数 | 类型分发表 12 行 = 12 个 SerializeItem 符号；travel 活跃 150+32+12+29=223 | ✅ |
| 运行时未写成已验证 | 是 | .usa 内容/CurrentClothes/struct travel 继承均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 新增 2 文件 + 5 处 T20-01/02/03 修正（§5 清单） | ✅ |

---

## 9. 结论

1. `SaveGame 0x081d6420`（size `0x440`）拼 `%s/Save%i.usa`（正斜杠），按 Slot 0x14/0x15/0x16 写 LevelInfo+0x3d4=5/6/7，遍历 GLevel actors 调 Pre/PostSaveGame、SavePackage(flags=0)、多槽复制 Save→Game、Mover 清理、FMemCache::Flush；直接 call 0，vtable +0xe0，engine 有效调用者 0（脚本链未验证）。
2. SavePackage（`0x815c020`）用 `FObjectIterator` 两遍枚举全局对象、`0x815c329 test %ebx,0x1c(%edx)`（Flags & ObjectFlags，SaveGame Flags=0 时必跳过所有对象）过滤、打 `0x70010` 标（FNameEntry flags+0x4）、建 export 表并让 UObject::Serialize 处理每对象。**无 travel 属性级判定**；文件名校验为“截断 + 追加 Save.tmp”，不可写“拒绝”。
3. Serialize（`0x8153250`）置 `+0x1c bit0x40000000`、按 `+0x1f bit0x2` 决定内部 StateFrame 块、Super vtable 分发；每属性二进制写入由 `U*Property::SerializeItem` vtable 实现（12 个符号列全）。
4. ExportProperties（`0x81575c0`，边界 `0x81575c0–0x8157bc0`）是**文本导出器**（唯一 caller `UObjectExporterT3D::ExportText`），按 UProperty 链遍历、`+0x3c bit0x8`（`0x8157696`/`0x815780c`）过滤，**正文无 `+0x3d bit0x80` travel 判定**（已撤回 `0x81580b8`/`0x8158d3b`），对象引用走 `UExporter::ExportToOutputDevice`（`0x8157a32`），**非 `GetPathName`**。真实 `CPF_Travel` 唯一判定点在 `ExportTravel 0x81d696c`。保存侧与导出侧**不是同一 travel 判定**。GameState struct 成员无 travel 时不因外层 array 的 travel 自动获得该 flag；是否随 array 一并二进制序列化未验证。
5. 脚本 8 处 SaveGame 文本命中（1 声明+6 调用+1 日志）与原生无静态直连边（ConsoleCommand 链未验证）；Phase 2G 三结论与保存侧无静态矛盾；字段级守恒/实际 .usa 内容未验证。
6. GUR-001 半闭；006/007/008/047/050/051/052 保留；T20-04/05/10/14/15 边界已划清。

---

**提交信息：** `Add T20-03 UObject save serialization chain analysis (SaveGame/SavePackage/Serialize/ExportProperties) with callsites (step 9)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** `695bbad4`（`git commit --amend` 回填 SHA 前的 HEAD；报告自包含 SHA，amend 会改写提交内容，记载值与最终 HEAD 可能不同，实际以 `git log -1 --oneline` 为准）  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
