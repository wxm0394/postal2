# 第 10 步（T20-04）UObject 加载与对象身份解析（自包含）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `b6f64098`（第 9 步 T20-03 保存序列化链）  
**提交 SHA：** `a2b15518`  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_LOAD_IDENTITY_REPORT.md` + `native/16_NATIVE_LOAD_IDENTITY_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；新增仅在 `native/`。未运行游戏、未读/写 `.usa` 文件内容、未发起网络连接。只分析“写这些文件的代码”。  
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量）、`反汇编推断`（指令推导）、`未验证`（.usa 实际字节/运行时时序/flag 名称/对象同一性）。**静态路径存在 ≠ 运行时对象身份已验证。运行时实际对象身份保持未验证。**

**CSV 对账（列语义写死）：** `native/16_NATIVE_LOAD_IDENTITY_CALLSITES.csv` 表头 1 行 + 数据行 **108 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已加引号；无 BOM；`address` 仅无 `0x` 8 位小写 hex（无地址行不硬填、不留 `??`，在 note 说明）；**92 有地址全部唯一，0 重复，16 无地址行**（其中 5 个跨 scope 重复地址已置空并注明“地址已在本表前文列出，不重复计数”，计入无地址行；另 11 行无原生写点/地址，已在 scope/note 说明）；全表实测 **108 数据行 / 92 有地址 / 92 唯一 / 0 重复 / 16 无地址**；`file`/`line` 由 DWARF 分列填入，DWARF 无源码行时 file/line 为空并在 note 说明。scope 列区分 `binary_native_*`（原生）与 `script_*`（脚本）。同一计数全文统一：声称的调用/分支数与逐条清单行数相等；示例表 +「其余 N 处」加总等于总数。

---

## 1. 执行摘要

1. **`UObject::LoadPackage 0x0815b130` 主干**：参数 `(this/InOuter, Filename, Flags)`；`appStrlen(Filename)==0` 返回 0；`BeginLoad()`；`Flags\|8`；Filename 为空取 `[Outer+0x20]` FName 宽串；`GetPackageLinker(Outer, Filename, Flags\|8, 0, 0)` @`0x815b19e`；返回 0 → 返回 0；`Flags & 0x10` 非 0 → 取 `[linker+0x28]` + `EndLoad` 返回；否则 `LoadAllObjects(linker)` @`0x8178f20` 后取 `[linker+0x28]` + `EndLoad` 返回；异常 `__cxa_begin_catch` → `EndLoad` → `LocalizeError("FailedLoadPackage" 0x8462690, "", Core 0x8453c10)` → `SafeLoadError(Flags, Filename, localized, exception)` → `__cxa_end_catch`；失败字符串逐字见 §2。
2. **LoadPackage 调用者**：direct=2，均在 `UDemoContentCommandlet::Main`（`0834d1b9` line 179 Flags=0、`0834d37a` line 198 Flags=1）。无 0x 立即数引用，无有效 vtable 调用者。
3. **`GetPackageLinker 0x815a8a0`**：5 参 `(Outer, Filename, Flags, PackageMap, Guid)`；已有 loader 按 `[loader+0x28] Root==Outer` 复用；Filename 为空用 `Outer->Name` 调 `appFindPackageFile`，否则直接调；路径剥 `..`/`.`/分隔符并截断扩展名；`CreatePackage(0, 路径)`；已有 loader 校验 PackageMap Guid；新建 `ULinkerLoad` 经 `StaticAllocateObject(ULinkerLoad::PrivateStaticClass)` + `ULinkerLoad::ULinkerLoad`。5 个调用者：`LoadPackage`、`StaticLoadObject`、`VerifyImport`、`BuildServerMasterMap`、`LoadMap`。
4. **`StaticLoadObject 0x815b270`**：6 参；`ResolveName`；`Flags & 0x40` 非 0 先 `StaticFindObject`；否则 `GetPackageLinker(Flags=edi\|0x28)`；`FName` + `ULinkerLoad::Create`；11 个调用者（含 `LoadMap` 三路：Pending flags=0x1a、`?load=` flags=1、直载 flags=1）。
5. **`ULinkerLoad::IndexToObject 0x81786f0`**：`index==0` 返回 0；`index>0` 查 ExportMap，越界后 `CreateExport(index-1)`；`index<0` 查 ImportMap，越界后 `CreateImport(~index)`；同一索引二次解析返回缓存 `_Object` 指针；5 个调用者。
6. **`ULinkerLoad::CreateExport 0x8178a60`**：入口先查 `_Object [edi+0x1c]` 缓存（非 0 直接返回，身份复用）；`_Object==0 && ObjectFlags & _ContextFlags` 返回 0；`ObjectName==0 && bit0x4` 断言；`ClassIndex` 经 `IndexToObject` 解析（失败 fallback `UClass::StaticClass()`）；`Preload(Class)`；`PackageIndex` 解析 Outer；再查 `_Object` 已有则返回（重复构造防护）；最后 `StaticConstructObject(...)`；写 `_Object` 缓存、`SetLinker`、全局对象数组追加；`UStruct` 写 `SuperStruct`、`UClass` 调 `Bind`。5 个调用者。
7. **`StaticConstructObject 0x815a6c0`**（7 参，`Error==0` → `appFailAssert`）→ `StaticAllocateObject(arg6=0)` 或 `call *0x4f0(%esi) ClassConstructor`；68 个调用者（本表只列关键的 `CreateExport @8178cea`）。
8. **`StaticAllocateObject 0x81591d0`**（8 参）：arg6 非 0 直接复用 `[ebp+0x20]`（同名同 Outer 复用，先 `Logf("Replacing %s")`，类不匹配仍 `LocalizeError("NoReplace")` 后继续复用同一地址）；arg6==0 经 `GMalloc` vtable slot0 分配。93 个调用者（本表只列关键的 `UObject ctor @8159a78`、`StaticConstructObject @815a727`）。
9. **`VerifyImport/Create/Verify/Preload`**：`VerifyImport` 三层 `StaticFindObject` 解析、`XObject` 缓存写/全局 `0x8636688++`、`Mesh→LodMesh` 重扫、`Broken/FailedImport` 分支；`Create` 经 `FindExportIndex` → `CreateExport`；`Verify` 循环所有 import 验证；`Preload` 间接触发 `obj->Serialize`（`call *0x34(%eax)` @`0x8175880`，`%eax=*(obj)`，参数 `[esp]=obj`、`[esp+4]=&[linker+0xa4]`）；`CreateExport/StaticConstructObject/StaticAllocateObject` 正文无 direct `Serialize`/`PostLoad`。
10. **身份缓存读写**：`FObjectExport._Object [edi+0x1c]`（export 身份，命中复用/未命中创建后写入）；`FObjectImport.XObject [entry+0x10]`（import 身份，缓存命中直返）；`SetLinker` 绑定 linker+索引；全局对象数组 `0x8632624/28` 追加。
11. **旅行/存档身份边界**：本地旅行（LoadMap 直载 flags=1）与 `?load=`（flags=1）两条路，库存/GameState 对象按索引重建/按名复用/指针直传，均仅为静态路径，运行时同一性未验证（GUR-003/046/067 维持未验证）。
12. **脚本对照**：`==` 比较、库存链表遍历、`TravelInv`、`var travel` 只报分布；`P2Pawn.uc:3407` `for(Link=Self; Link!=None; Link=Link.Inventory)` 库存链表遍历；`TravelInv` 8 类；`var travel` 219 处（口径以 223 活跃声明为准）。**运行时对象身份未验证。**

---

## 2. `UObject::LoadPackage` 主干与调用者

### 2.1 签名、参数、返回、size

| 项 | 值 | 证据 |
|---|---|---|
| 符号 / 地址 / size | `UObject::LoadPackage(UObject*, wchar_t const*, unsigned int)` / `0x0815b130` / 至 `0x815b269` 前 | 符号表实锤 + 反汇编推断 |
| 参数 | `this/InOuter=[esp+0x30]=edi`；`Filename=[esp+0x34]=ebx`；`Flags=[esp+0x38]=esi` | 反汇编推断 |
| 返回 | `ULinkerLoad*`（成功）或 `0`（失败） | 反汇编推断 |
| 直接 `call/jmp 0x0815b130` | **2 处**（`UDemoContentCommandlet::Main` `0834d1b9`/`0834d37a`） | 符号表实锤 + 反汇编推断 |
| 有效 vtable 调用者 | **0 处**（LoadPackage 非虚，无地址/函数指针引用，全 ELF 无立即数引用） | 反汇编推断 |

### 2.2 主干逐点（每条分支交代目标）

```
LOADPACKAGE_ENTRY:                          // 0x815b130
  guard_push(0x846183f);
  InOuter = [esp+0x30]; Filename = [esp+0x34]; Flags = [esp+0x38];
  if (appStrlen(Filename) == 0) goto RET_0;  // 0x815b169 -> 0x815b228
  BeginLoad();                                // 0x815b171
  Flags |= 0x8;                               // 0x815b176
  if (Filename == 0) {                        // 0x815b17d
     Filename = FNameEntry+0xc of [Outer+0x20]; // 0x815b238-0x815b247
  }
  linker = GetPackageLinker(InOuter, Filename, Flags|8, 0, 0); // 0x815b19e
  if (linker == 0) goto RET_0;                // 0x815b1a3 -> 0x815b228
  if (Flags & 0x10) {                         // 0x815b1a9
     obj = linker->[0x28];                    // 0x815b1b1
     EndLoad();                               // 0x815b1b4
     return obj;                              // 0x815b1c3
  }
  LoadAllObjects(linker);                     // 0x815b1d0 -> 0x8178f20
  obj = linker->[0x28];                       // 0x815b1b1
  EndLoad();                                  // 0x815b1b4
  return obj;                                 // 0x815b1c3
CATCH:                                        // 0x815b1e2
  __cxa_begin_catch();                        // 0x815b1e2
  EndLoad();                                  // 0x815b1e9
  localized = LocalizeError("FailedLoadPackage" 0x8462690, "", Core 0x8453c10); // 0x815b205
  SafeLoadError(Flags, Filename, localized, exception); // 0x815b219
  __cxa_end_catch();                          // 0x815b21e
RET_0:                                        // 0x815b228
  guard_pop(); xor eax,eax; return 0;         // 0x815b233
```

**失败路径与错误字符串逐字**：
- `LocalizeError("FailedLoadPackage" 0x8462690, "", Core 0x8453c10)` @`0x815b205`
- `SafeLoadError(unsigned int, wchar_t const*, wchar_t const*, ...)` @`0x815b219`
- 守卫断言：`UnGuardBlock` 计数 `0x85a9dc0`，数组 `0x85a1dc0`；guard 值 `0x846183f` @`0x815b156`

### 2.3 调用者实扫（直接 call + 有效 vtable，排除口径写明）

| # | 调用点 | 所在函数 | 行 | 参数口径 | 证据 |
|---|---|---|---|---|---|
| 1 | `0834d1b9` | `UDemoContentCommandlet::Main` | 179 | Outer=0, Filename=cond, Flags=0 | 符号表实锤 + 反汇编推断 |
| 2 | `0834d37a` | `UDemoContentCommandlet::Main` | 198 | Outer=0, Filename=cond, Flags=1 | 符号表实锤 + 反汇编推断 |

**排除口径**：LoadPackage 为非虚函数（符号 `_ZN7UObject11LoadPackageEPS_PKwj`），`.data/.rodata/.text` 无地址/函数指针引用，全 ELF 无立即数 `0x0815b130` 引用（除 2 处 call 外），有效 vtable 调用者 = 0。

---

## 3. `GetPackageLinker` / `StaticLoadObject` / `LoadMap` 三路参数对接

### 3.1 `GetPackageLinker 0x815a8a0`（5 参）

| 项 | 值 | 证据 |
|---|---|---|
| 签名 | `(UObject* Outer, wchar_t const* Filename, unsigned int Flags, UPackageMap* PackageMap, FGuid* Guid)` | 符号表实锤 + 反汇编推断 |
| 参数栈 | `Outer=esi=[0x450]`、`Filename=ebp=[0x454]`、`Flags=[0x458]`、`PackageMap=[0x45c]`、`Guid=[0x460]` | 反汇编推断 |
| 已有 loader 复用 | 遍历 `0x8632600/04`，按 `[loader+0x28] Root==Outer` 匹配，匹配即返回已有 loader | 反汇编推断 |
| Filename==0 路径 | `Outer->Name` 宽串 → `appFindPackageFile @0x815a961`；失败 `test $0x20,Flags` 非 0 走 `UPackage::StaticClass 0x815ae80` 沿 `Outer->Class` SuperStruct 找 UPackage + `GetPathName @0x815afe3`；否则 `LocalizeError("PackageNotFound" 0x8462670)` + `appThrowf @0x815a9a9` | 反汇编推断 |
| Filename!=0 路径 | `appFindPackageFile @0x815aa1b`；失败 `LocalizeError("FileNotFound" 0x8462ec6)` + `appThrowf @0x815aa47` | 反汇编推断 |
| 路径处理 | `appStrncpy 0x100`、`appStrstr` 剥 `..`/`.`（`0x84ab7fe`/`0x8462e74`/`0x8462cda`）、截断扩展名 | 反汇编推断 |
| 新包创建 | `UObject::CreatePackage(0, 路径) @0x815ab2a`；Outer 非空且 !=pkg 时 `GetFullName`+`GLog->Logf(0x8462628)`+`ResetLoaders @0x815ab8f` | 反汇编推断 |
| 已有 loader Guid 校验 | `[loader+0x50..0x5c]` 四字段与 PackageMap Guid 比较，不符 `LocalizeError(0x8462f06)`+`appThrowf @0x815ac4e` | 反汇编推断 |
| PackageMap 校验 | `PackageMap` 非空调 vtable `+0x90`，返回 0 则 `LocalizeError(0x8462ef6 "Sandbox")`+`appThrowf @0x815abf7` | 反汇编推断 |
| 新建 linker | `StaticAllocateObject(ULinkerLoad::PrivateStaticClass 0x86325b8) @815ad0d` → `ULinkerLoad::ULinkerLoad(outer,Filename,Flags) @0x8179260`；ctor 失败 `LocalizeError(0x8462604)`+`appThrowf @0x815af27` | 符号表实锤 + 反汇编推断 |

### 3.2 `StaticLoadObject 0x815b270`（6 参）

| 项 | 值 | 证据 |
|---|---|---|
| 签名 | `(UClass* Class, UObject* Outer, const wchar_t* Name, unsigned int Flags, UPackageMap* PackageMap, ...)` | 符号表实锤 + 反汇编推断 |
| 参数栈 | `Class=[0x70]`、`Name=[0x74]`、`Filename=[0x78]`、`Outer=[0x7c]`、`Flags=[0x84]`、`PackageMap=[0x84]` | 反汇编推断 |
| 守卫 | `Class` 非 0 断言 `0x8461784 line 0x96c`；`Name` 非 0 断言 line 0x96d | 反汇编推断 |
| 主干 | `BeginLoad @0x815b2b5` → `ResolveName(&[0x74],&[0x78],1,1) @0x815b2d9` → 沿 `Outer+0x18` 链到根 → `Flags & 0x40` 非 0 先 `StaticFindObject @0x815b328` → 否则 `GetPackageLinker(Outer, Filename, Flags=edi\|0x28, PackageMap, 0) @0x815b3e7` → `FName([0x78],1) @0x815b409` → `ULinkerLoad::Create(linker, Class, Name, Flags=edi) @0x815b429` → 非 0 返回，否则再 `StaticFindObject` | 反汇编推断 |

### 3.3 `LoadMap` 三路参数对接

| 路径 | 条件 | StaticLoadObject 参数 | flags | 证据 |
|---|---|---|---|---|
| A：Pending 直载 | `Pending!=0` | `Class=ULevel::StaticClass`, `Outer=[ebp-0x48bc]`, `Name="MyLevel"`, `Filename=URL.Map`, `PackageMap=0` | `0x1a` (=0x10\|0x8\|0x2) | `0x81d6e75` GetPackageLinker + `0x81d6eb0` VerifyLinker + `0x81d6f2a` StaticLoadObject |
| B：`?load=` | URL 带 `?load=` | 同上 | `1` | `0x81d7294` StaticLoadObject；`0x81d7266` ULevel::StaticClass |
| C：URL.Map 直载 | 普通 URL | 同上 | `1` | `0x81d732d` StaticLoadObject；`0x81d72ff` ULevel::StaticClass |

**flags 对照**：`0x1a` = `LOAD_NoFail(0x10)` \| `LOAD_?(0x8)` \| `LOAD_?(0x2)` vs `1`。`0x1a` 路径用于 Pending 直载（更宽松的加载守卫），`1` 用于 `?load=` 和直载。两路均走 `ULinkerLoad::Create` → `CreateExport` → `StaticConstructObject` 重建对象身份。**运行时实际选择哪条路径、对象是否同一，未验证。**

**LoadMap 初始化遍历**：`GetPackageLinker([ebx+0x10] Outer, [ebx+0x14] Filename, 0x9a, 0, &[ebx+0x14] Guid) @0x81d6e75` + `VerifyLinker([ebx+0xc]) @0x81d6eb0`。

---

## 4. `ULinkerLoad::IndexToObject` 语义与缓存/复用

### 4.1 完整反汇编语义（`0x081786f0`，size 0x110 至 `0x8178800`）

```
INDEXTOOBJECT_ENTRY:                        // 0x81786f0
  index = [esp+0x24] = edx; this = ebx = [esp+0x20];
  if (index == 0) return 0;                 // 0x817871d -> 0x81787e8 xor eax,eax
  if (index > 0) {                          // 0x8178720 jle 0x8178790 (负索引路径)
     esi = index - 1;
     if (esi >= ExportMap.Num [linker+0x88]) {   // 0x8178722
        LocalizeError("ExportIndex" 0x84672fa, Core 0x8453c10, "");
        GError->Logf(0x8557ff0);              // 0x8178758
        goto CALL_CREATE_EXPORT;             // 0x8178736 call CreateExport(linker, index-1)
     }
     // 正索引：查 export 表，返回缓存 _Object 或新建
     goto CALL_CREATE_EXPORT;               // 0x8178736
  }
  // index < 0：
  esi = ~index;                             // 取补码
  if (esi >= ImportMap.Num [linker+0x7c]) {  // 0x8178790
     LocalizeError("ImportIndex" 0x8467312, Core 0x8453c10, "");
     GError->Logf(0x8557ff0);
     goto CALL_CREATE_IMPORT;               // 0x81787d2 call CreateImport(linker, ~index)
  }
  // 负索引：查 import 表，返回缓存 XObject 或新建
  goto CALL_CREATE_IMPORT;                  // 0x81787d2
```

### 4.2 Export 路径（正索引）

- 查 `ExportMap [linker+0x84]`，`FObjectExport` 36B 布局：`ClassIndex 0`、`SuperIndex 4`、`PackageIndex 8`、`ObjectName 12`、`ObjectFlags 16`、`SerialSize 20`、`SerialOffset 24`、`_Object 28`、`_iHashNext 32`
- 同一索引二次解析：**`_Object [edi+0x1c]` 缓存非 0 直接返回该指针**（身份复用，不重复构造）
- 越界或未命中 → `CreateExport(linker, index-1)` @`0x8178736`

### 4.3 Import 路径（负索引）

- 查 `ImportMap [linker+0x78]`，`FObjectImport` 28B 布局：`ClassPackage 0`、`ClassName 4`、`PackageIndex 8`、`ObjectName 12`、`XObject 16`、`SourceLinker 20`、`SourceIndex 24`
- `XObject [entry+0x10] != 0` → 直接返回（import 同名对象复用，缓存命中）
- `SourceLinker [entry+0x14] != 0`：`SourceIndex [entry+0x18] == -1` 返回已缓存 `XObject`；否则 `SourceLinker->CreateExport(SourceIndex) @0x8178681`，写回 `[entry+0x10] @0x817868c`、递增全局 `0x8636688 @0x817868f`
- `SourceLinker == 0` → `BeginLoad @0x81786b8`、`VerifyImport(this,index) @0x81786c8`、`EndLoad @0x81786cd`，回 SourceIndex 分支

### 4.4 调用者实扫（5 处）

| # | 调用点 | 所在函数 | 参数口径 | 证据 |
|---|---|---|---|---|
| 1 | `81788e2` | `FindExportIndex` | `IndexToObject(ClassIndex)`，需 UClass | 反汇编推断 |
| 2 | `8178c0f` | `CreateExport` | `IndexToObject(ClassIndex)`，Class 解析 | 反汇编推断 |
| 3 | `8178d95` | `CreateExport` | `IndexToObject(SuperIndex)`，UStruct SuperStruct | 反汇编推断 |
| 4 | `8178e47` | `CreateExport` | `IndexToObject(PackageIndex)`，Outer 解析 | 反汇编推断 |
| 5 | `817ae40` | `ULinkerLoad::operator<<` | `IndexToObject`，FArchive << UObject* | 反汇编推断 |

### 4.5 重复名 / 重复键分支依据

| 场景 | 分支依据 | 结果 |
|---|---|---|
| 同包两个同名 export | `FindExportIndex` hash 桶 + `_iHashNext` 链遍历，匹配 `ObjectName` + `OuterIndex`/`PackageIndex` + `GetExportClassPackage`/`GetExportClassName` + `IndexToObject(ClassIndex)` UClass 校验 | 命中返回索引，未命中线性扫描；仍失败比较 `ClassName=="Mesh"` 则 `FName("LodMesh")` 重算 hash 重试，否则 -1 |
| import 名冲突 | `CreateImport` `XObject != 0` 直接返回缓存；`SourceLinker != 0` 且 `SourceIndex != -1` 递归 `CreateExport`；`SourceIndex == -1` 返回已缓存 `XObject` | 按名复用，不重复新建 |
| 同一索引二次解析 | `_Object [edi+0x1c]` 缓存非 0 直接返回 | 同一指针，身份稳定（静态） |

**定不了的写“未解”**：重复名称在运行时是否指向同一实例，取决于 `ObjectFlags & _ContextFlags` 过滤及 `CreateExport` 二次查缓存时机，静态无法确定，标未验证。

---

## 5. `CreateExport` / `StaticConstructObject` / `StaticAllocateObject`

### 5.1 `CreateExport 0x08178a60`（size 1201B，至 `0x8178f20` 前）

```
CREATEEXPORT_ENTRY:                          // 0x8178a60
  index = [esp+0x64]; export = [linker+0x84] + index*36;
  // 第一重复用判定：身份缓存
  if (export->_Object [edi+0x1c] != 0) {     // 0x8178af7
     清临时 FString; return export->_Object;  // 0x8178b70
  }
  // 上下文标志过滤
  if (export->_Object == 0 && export->ObjectFlags & _ContextFlags != 0) return 0; // 0x8178bd0
  // 断言
  if (export->ObjectName == 0 && export->ObjectFlags & bit0x4) assert(0x84674c4, line 0x2b6); // 0x8178bea
  // Class 解析
  Class = IndexToObject(export->ClassIndex);  // 0x8178c0f；失败 GError Logf(0x84671bc) 后 fallback UClass::StaticClass() @0x8178e0b
  if (Class == 0) assert(0x8461889, line 0x2c0);
  if (!Class->IsA(UClass)) assert(0x8467494, line 0x2c1);
  if (Class->FName in {0xa2 Camera, 0xa3 PlayerInput}) return 0; // 0x8178c73
  // Preload 确认类
  call *0x6c(linker vptr) = Preload(Class) @0x8178c8f;  // ULinkerLoad::Preload @0x8175710
  // Outer 解析
  if (export->PackageIndex != 0) Outer = IndexToObject(PackageIndex) @0x8178e47;  // 0x8178e47
  else Outer = linker->[0x28] LinkerRoot;           // 0x8178c9d
  // 第二重复用判定（重复构造防护）
  if (export->_Object [edi+0x1c] != 0) return export->_Object; // 0x8178ca0
  // 对象构造
  obj = StaticConstructObject(Class, Outer, ObjectName, Flags=(ObjectFlags&0x67f00a5)|0x1000200, Template=0, Error=GError 0x8557ff0, arg6=0); // 0x8178cea
  // 身份缓存写入
  export->_Object [edi+0x1c] = obj;           // 0x8178cf3
  UObject::SetLinker(obj, this, index) @0x8178d01;
  全局对象数组 0x8632624/28 追加（满 Realloc @0x8178ebe）；
  GetFullName + GNull->Logf("Created %s" 0x846732a, line 0x308); // 0x8178d39-5a
  // 后处理
  if (obj->IsA(UStruct::StaticClass 0x8179f10) && export->SuperIndex [edi+4] != 0) {
     obj->SuperStruct [obj+0x28] = IndexToObject(SuperIndex) @0x8178d95;
  }
  if (obj->IsA(UClass::StaticClass 0x812d3f0)) call *0x74(vptr) = UClass::Bind @0x8178dcc;
  return obj;
```

**CreateExport 复用顺序**：入口先查 export 缓存 `_Object`（非 0 直接返回，清临时 FString）→ `ObjectFlags & _ContextFlags` 过滤返回 0 → `ObjectName==0 && bit0x4` 断言 → `ClassIndex/IndexToObject`/`fallback UClass::StaticClass()` → Class FName `{0xa2 Camera, 0xa3 PlayerInput}` 返回 0 → `Preload(Class)` → `PackageIndex` 解析 Outer → 再查 `_Object`（重复构造防护）→ 最后 `StaticConstructObject`。**CreateExport 本身无显式 `StaticFindObject`；同名同 Outer 复用发生在 `StaticAllocateObject` 内。**

### 5.2 `StaticConstructObject 0x0815a6c0`（7 参）

```
STATICCONSTRUCT_ENTRY:                        // 0x815a6c0
  Error = [esp+0x44]; arg6 = [esp+0x48];
  if (Error == 0) appFailAssert("Error" 0x84c743b, file 0x8461a74, line 0xda2=3490);
  obj = StaticAllocateObject(Class, Outer, Name, Flags, Template, Error, arg6=0) @0x815a727;
  if (arg6 != 0) call *0x4f0(%esi) = Class->ClassConstructor; // 0x815a735
  return obj;
```

**正文无 direct `Serialize`/`PostLoad`；`PostLoad` 触发点只标位置（`ConditionalPostLoad 0x8150ec0` 调 `*0x2c(%eax)` PostLoad @`0x8150f0e`，T20-14 边界）。**

### 5.3 `StaticAllocateObject 0x08191d0`（8 参）

```
STATICALLOCATE_ENTRY:                         // 0x81591d0
  Class=[ebp+8], Outer=[ebp+0xc], Name=[ebp+0x10], Flags=[ebp+0x14],
  Template=[ebp+0x18], Error=[ebp+0x1c], arg6_UObject*=[ebp+0x20], arg6_int=[ebp+0x24];
  if (arg6 != 0) { esi = arg6; goto 共同初始化; } // 0x8159998-99c0 跳 0x81595b7，不分配
  // arg6 == 0：经 GMalloc 0x8557fe4 vtable slot0 分配
  size = Class->vtable+0x7c; call *%esi (GMalloc, size, Name FNameEntry+0xc) @0x81599f1;
  // 同名同 Outer 复用：
  找到 existing 后 GNull->Logf("Replacing %s" 0x8462e14, line 0x30c);   // 0x8159495 前
  if (existing->Class != 当前 Class) { LocalizeError("NoReplace" 0x8462e2e, 0x8454112, 0); GError->Logf(...); } // 0x8159495-94ef
  // 仍继续复用同一地址初始化（重复构造防护：同名同 Outer 复用地址）
  815965e testb $0x4,0x489(%edi) → LoadConfig 0x8158910 / LoadLocalized 0x8157fd0 后恢复 UClass 字段;
  81596a0 分支 xor ebx,ebx; test eax,eax; cmove esi,ebx; jmp 8159439;
  ret;
```

**关键结论**：`StaticAllocateObject` 同名同 Outer 找到 existing 后**先 `Logf("Replacing %s")`，类不匹配时仍 `LocalizeError("NoReplace")` 但继续复用同一地址初始化**——即“同名同 Outer 复用同一地址”是强保证，类不匹配不阻止复用（仅记错误）。

---

## 6. `VerifyImport` / `Create` / `Verify` / `Preload`

### 6.1 `VerifyImport 0x08177870`

- SourceLinker/SourceIndex 检查；Package/Core 断言
- `GetPackageLinker flags=8 @0x81779be`（解析 import 包）
- hash/export 匹配；`Mesh→LodMesh` 重扫（`FName("LodMesh",1) 0x8482fca`）
- 三层 `StaticFindObject` 解析（`8177c3e`/`8177c7b`/`8177cb1`）
- `XObject` 缓存写 / 全局 `0x8636688++`
- 失败新增 `FObjectImport` 递归 `VerifyImport`
- remap `MultiFind` / `Attempting to remap %s to package %s`
- `Broken import` / `FailedImport` / `FailedImportPrivate` 分支与异常清理

### 6.2 `ULinkerLoad::Create 0x08178f90`

- 4 参 `(this, UClass* Class, FName Name, unsigned Flags)`
- 调用 `FindExportIndex(ClassName=Class.Name, ClassPackage, ObjectName, OuterIndex=-1)`
- 返回 -1 时若 `arg4 flags bit0x10` (`testb $0x10,0x3c(%esp)`) → 返回 -1，否则 `CreateExport(linker, index) @0x817900f`
- `arg4 [esp+0x40]` 非 0 → `LocalizeError("FailedCreate" 0x8467340)` + `appThrowf`，否则返回 0

### 6.3 `ULinkerLoad::Verify 0x08179090`

- `[linker+0xe4] != 0` 直接返回
- 否则 `[linker+0x28]` `Cast<UPackage>` 后 `andl $0xfffffff7,0x30(%eax)`
- 循环 `i=0; i<[linker+0x48]` `call VerifyImport(linker,i) @0x8179127`
- 异常保持全局 loader 数组 `0x8632600/04`

### 6.4 `Preload 0x08175710`（与 Serialize 的关联）

- `this=esi=[esp+0x40]`、`obj=ebx=[esp+0x44]`；`IsValid(this) 0x8150b70` 断言 line `0x27e`；`test ebx` 空断言 line `0x27f`
- `[ebx+0x10](obj->Linker)` 非 0 且 !=this 委托 `call *0x6c(loader) @0x8175766`
- `[ebx+0x10]==esi` 且 `testb $0x2,0x1d(%ebx)` bit0x200 非 0：沿 `UStruct SuperStruct` 链递归 `Preload @0x81757d7`
- 校验 `ExportMap[obj+0x14]._Object==obj` assert line `0x292` @`0x8175808-24`
- 调 Loader `[linker+0x4f4]` vtable `+0x2c/+0x40/+0x4c @0x8175834/0x817584d/0x8175862`
- `obj flags and $0xfd,%ah; or $0x80,%ah`（清 0x200 置 0x8000）@`0x8175865-74`
- **`0x8175880 call *0x34(%eax)` = `obj->Serialize(*(FArchive*)&[linker+0xa4])`**（`%eax=*(obj)`，参数 `[esp]=obj`、`[esp+4]=&[linker+0xa4]`）——**唯一间接触发点**
- `0x8175883 andl $0xffff7fff,0x1c(%ebx)` 清 0x8000
- Loader `vcall+0x7c` 取大小与 `export.SerialSize [edi+0x14]`/`SerialOffset [edi+0x18]` 比较，不等 `GetFullName` + `LocalizeError("SerialSize" 0x8467298)` + `GError Logf @0x81758bd-8f7`
- 最后 `call *0x40(loader vptr)`

**结论**：`CreateExport` 路径的 `Serialize` 触发是间接的（`CreateExport → Preload → Serialize`）；`CreateExport`/`StaticConstructObject`/`StaticAllocateObject` 正文无 direct `Serialize`/`PostLoad`。

---

## 7. 身份缓存读写汇总

| 缓存 | 位置 | 读点（命中复用） | 写点（创建后注册） | 证据 |
|---|---|---|---|---|
| `FObjectExport._Object` | `FObjectExport+0x28`，`[edi+0x1c]` | `CreateExport` 入口 `0x8178af7`；再查 `0x8178ca0` | `0x8178cf3` `mov [edi+0x1c],eax` | 反汇编推断 |
| `FObjectImport.XObject` | `FObjectImport+0x10`，`[entry+0x10]` | `CreateImport` `0x8178652` `XObject!=0` 直返 | `0x817868c` 写回 `XObject`；全局 `0x8636688++` | 反汇编推断 |
| `UObject::SetLinker` | `obj+0x10` Linker，`obj+0x14` 索引 | — | `0x8178d01` `SetLinker(obj, this, index)` | 反汇编推断 |
| 全局对象数组 | `0x8632624/28/2c` | — | `CreateExport` 追加，满 `Realloc @0x8178ebe` | 反汇编推断 |

---

## 8. 旅行/存档身份边界回收（T20-01/02/03）

| 边界 | 本地旅行（LoadMap 直载） | `?load=` 路径 | 库存/GameState 身份 | 证据 |
|---|---|---|---|---|
| 入口 | `StaticLoadObject(flags=1)` @`0x81d732d` | `StaticLoadObject(flags=1)` @`0x81d7294` | — | 反汇编推断 |
| 包解析 | `GetPackageLinker` + `VerifyLinker` @`0x81d6e75`/`0x81d6eb0` | Browse `?load=` 分支后 `Copy` `.usa` → `LoadMe` | — | 反汇编推断 |
| 对象重建 | `ULinkerLoad::Create` → `CreateExport` → `StaticConstructObject` | 同上 | 按索引重建 (`IndexToObject`) / 按名复用 (`FindExportIndex`) / 指针直传 (缓存 `_Object`/`XObject`) | 反汇编推断 |
| 身份缓存 | `_Object` / `XObject` 命中复用 | 同上 | — | 反汇编推断 |
| GUR-061 | — | — | 库存传输维持 `NATIVE_INVENTORY_TRANSFER_NOT_VERIFIABLE` | 只读登记，不改 |
| GUR-062 | — | — | local 名 `NOT_VERIFIABLE` | 只读登记，不改 |
| GUR-071 | — | — | runtime-only `PRESERVED` | 只读登记，不改 |

**GUR-061 可静态判定部分 vs 仍须运行时**：构造点与缓存读写可静态判定；实际对象指针是否在旅行/存档后指向同一实例（`==` 比较是否为真），需运行时，标未验证。

**脚本侧依赖对象同一性写法**（只报分布，不写运行时已证）：
- `==` 比较：`P2Pawn.uc:3409` `Link.Inventory == Item`；`ATMTrigger.uc:80` `GoalList[i] == self`；`AnimalPawn.uc:823` `instigatedBy == self`（分布于多类，代表 file:line 见上）
- 库存链表遍历：`P2Pawn.uc:3407` `for(Link=Self; Link!=None; Link=Link.Inventory)`；`P2Pawn.uc:3420` `Link.Inventory = Item.Inventory`
- `TravelInv`：8 类（`DoorTravelInv`/`PawnTravelInv`/`PickupTravelInv`/`PowerupTravelInv`/`TriggerTravelInv`/`WeaponTravelInv`/`WindowTravelInv`/`RobbedInv` 均 `extends TravelInv`）；`GameState.uc` 34 处 `TravelInv` 引用（局部变量 `1095-1101`、`spawn` `1259-1405`、类型转换判定 `1444-1511`）
- `var travel`：219 处（口径以 223 活跃声明为准：Postal2Game 150 / Inventory 32 / Engine 12 / 其它 29，12 包）

---

## 9. 与 T20-03 对象引用格式对账

T20-03（保存序列化）中对象引用写出形式：
- **保存侧（`.usa`）**：`SavePackage` 用 `FObjectIterator` 枚举包内对象，每对象由 `UObject::Serialize` vtable/Super 链处理；属性级二进制写入由 `U*Property::SerializeItem` 各子类承担。**保存侧对象引用不走 `IndexToObject`**（`IndexToObject` 是加载侧边界）。
- **文本导出侧（`ExportProperties`）**：唯一 caller `UObjectExporterT3D::ExportText`；对象引用走 `UExporter::ExportToOutputDevice`（`0x8157a32`），**非 `GetPathName`**（`GetPathName` 仅在 `ExportTravel 0x81d6900`）。
- **加载侧（本步）**：`ULinkerLoad::IndexToObject` 是包加载/对象身份解析的对接点；`VerifyImport` 三层 `StaticFindObject` 解析 import 对象；`CreateExport` 经 `StaticConstructObject` 重建对象。

**对账结论**：保存侧（`Serialize`）与加载侧（`IndexToObject`/`StaticConstructObject`）是分离边界；对象引用在保存时按 `SerializeItem` 二进制写出，在加载时按 `IndexToObject` 索引重建。**中间格式（索引 vs 全名 vs 路径）是否一致，属 `.usa` 实际内容，未验证。**

---

## 10. 未决收尾：GUR-003/041/046/061/062/067/071

| GUR | 子问题 | 本步可静态判定 | 仍须运行时 | 结论 |
|---|---|---|---|---|
| GUR-003 | 对象引用在加载后是否同一身份 | `IndexToObject` 同一索引返回缓存 `_Object` 指针；`FindExportIndex` 重复名分支 | 实际对象指针是否相等（`==`） | 半闭：静态缓存路径已给，运行时同一性未证 |
| GUR-041 | 重复门/窗/触发器名或 pawn tag 修复 | `FindExportIndex` 同名 export 逐条分支；`Mesh→LodMesh` 重扫 | 运行时碰撞是否触发 `LodMesh` 回退 | 保留（运行时） |
| GUR-046 | 对象身份是否超越存储 key 保留 | `_Object`/`XObject` 缓存读写；`CreateExport` 重复构造防护 | 运行时指针守恒 | 半闭：静态路径已给，运行时未证 |
| GUR-061 | 库存传输 / 指针同一性 / 守恒 | 库存链表遍历 `P2Pawn.uc:3407`；`TravelInv` 8 类 | 库存对象在旅行后是否同一指针 | 维持 `NATIVE_INVENTORY_TRANSFER_NOT_VERIFIABLE` |
| GUR-062 | `LoadMap` PostLoadGame guard local `[ebp-0x48bc]` 语义 | guard 置/清位与 `DetailChange` 对接 | 精确 local 名 | 维持 `NOT_VERIFIABLE` |
| GUR-067 | 对象身份是否超越存储 key/opaque 记录 | 同上 GUR-003/046 | 运行时身份 | 半闭：共享未解决问题 |
| GUR-071 | Browse 内部 per-session LoadMap 分支选择 | 两路 `LoadMap` callsite 已确认（`0x81d7294`/`0x81d732d`） | 实际选择哪条 | 维持 `PRESERVED` |

**结论清单与正文 §1–§9 逐条对齐，无漏项。GUR 权威登记只读，不改。**

---

## 11. 与相邻 T20 的边界与前置

| T20 | 边界 | 前置 |
|---|---|---|
| T20-01 | LoadMap 三路（Pending flags=0x1a、`?load=` flags=1、直载 flags=1）；`GetPackageLinker`/`VerifyLinker` 对接 | 本步 §3 对接 T20-01 路径 A/B/C |
| T20-02 | `UPendingLevel` 构造与 `GPendingLevel` 写点 | 不涉及本步主干；`Pending!=0` 路径仅标边界 |
| T20-03 | 保存序列化链（`SaveGame`/`SavePackage`/`Serialize`/`ExportProperties`） | 本步 §9 对象引用格式对账；保存侧引用不走 `IndexToObject` |
| T20-05 | SaveGame 触发/删档 | 脚本 `ConsoleCommand("SaveGame "$Slot)` 链未验证；不展开 |
| T20-08 | `TravelPreAccept`/`TravelPostAccept` 派发 | 不涉及本步 |
| T20-10 | `ExportTravel` `CPF_Travel` 唯一判定 `0x81d696c` | 本步 §3.3/§4 引用；ExportTravel 链归 T20-10 |
| T20-14 | `PostLoad` 时序 | `StaticConstructObject` 正文无 `PostLoad`；`ConditionalPostLoad 0x8150ec0` 调 `*0x2c(%eax)` @`0x8150f0e`，仅标位置 |
| T20-15 | 引擎级序列化子类 `Serialize` | 不逐个展开 |
| T20-16 | — | 留作前置 |

---

## 12. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | ≥100 | 108（含 LoadPackage 主干/调用者、GetPackageLinker/StaticLoadObject/LoadMap 三路、IndexToObject/CreateExport/CreateImport/StaticConstructObject/StaticAllocateObject/VerifyImport/Create/Verify/Preload 调用、身份缓存读写、脚本对照） | ✅ |
| CSV 列数 / 表头 / BOM | 8 / 固定 / 无 | 全表 8 列、无 BOM | ✅ |
| 地址正则 / 唯一 | 8 位小写 hex、0 重复 | **108 数据行 / 92 有地址 / 92 唯一 / 0 重复 / 16 无地址**（原 5 跨 scope 重复行已置空注明，计入无地址行；其余 11 行已 scope/note 说明） | ✅ |
| 无 `??` 占位符 | 无 | 全表无 `??`、`0081780c`、`008176d2` | ✅ |
| LoadPackage 调用者 | 2 处 | `0834d1b9`/`0834d37a` | ✅ |
| IndexToObject 分支 | export/import 路径 | §4 逐条给分支依据 | ✅ |
| CreateExport 复用防护 | 缓存查/二次查/StaticAllocateObject | §5.1 逐点给出 | ✅ |
| 重复名分支依据 | `FindExportIndex`/`CreateImport` | §4.5 逐条 | ✅ |
| 旅行/存档身份分界 | 三路 vs 库存/GameState | §8 对账表 | ✅ |
| T20-03 对象引用对账 | 保存 vs 加载边界 | §9 对账 | ✅ |
| 脚本同一性分布 | `==`/库存链表/`TravelInv`/`var travel` | §8 只报分布 | ✅ |
| GUR 清单 | GUR-003/041/046/061/062/067/071 | §10 结论表与正文对齐 | ✅ |
| 运行时未写成已验证 | 是 | 对象身份/`.usa` 内容/时序均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 新增 2 文件 | ✅ |

---

## 13. 结论

1. `LoadPackage 0x0815b130` 主干完整：参数/返回/`BeginLoad`/`GetPackageLinker`/`LoadAllObjects`/`EndLoad`/异常路径，错误字符串 `FailedLoadPackage 0x8462690` 逐字；调用者 direct=2（`UDemoContentCommandlet::Main`），无有效 vtable 调用者。
2. `IndexToObject 0x081786f0`：正索引查 `ExportMap`，负索引查 `ImportMap`，越界后分别 `CreateExport`/`CreateImport`；同一索引二次解析返回缓存 `_Object` 指针；重复名/重复键分支依据逐条给出；`Mesh→LodMesh` 重扫。
3. `CreateExport 0x08178a60`：入口先查 `_Object` 缓存（身份复用）→ 过滤 → 断言 → `ClassIndex/IndexToObject` → `Preload` → `PackageIndex` Outer → 二次查 `_Object` 防护 → `StaticConstructObject` → 写 `_Object`/`SetLinker`/全局数组；`UStruct` 写 `SuperStruct`、`UClass` 调 `Bind`；重复构造防护在 `StaticAllocateObject` 内（同名同 Outer 复用地址，类不匹配仍 `LocalizeError("NoReplace")` 后继续复用）。
4. `StaticConstructObject 0x0815a6c0` / `StaticAllocateObject 0x081591d0`：`Error==0` → `appFailAssert`；`arg6 != 0` 复用 `[ebp+0x20]` 不分配；`arg6 == 0` 经 `GMalloc` 分配。
5. `VerifyImport`/`Create`/`Verify`/`Preload`：`VerifyImport` 三层 `StaticFindObject` + `XObject` 缓存 + 全局 `0x8636688++`；`Create` 经 `FindExportIndex` → `CreateExport`；`Preload` 间接触发 `obj->Serialize`（`call *0x34(%eax)` @`0x8175880`），`CreateExport`/`StaticConstructObject`/`StaticAllocateObject` 正文无 direct `Serialize`/`PostLoad`。
6. 身份缓存：`FObjectExport._Object`（export，`0x8178cf3` 写）/`FObjectImport.XObject`（import，`0x817868c` 写）/`SetLinker`（`0x8178d01`）/全局对象数组 `0x8632624` 追加。
7. 旅行/存档身份边界：本地旅行（`flags=1`）与 `?load=`（`flags=1`）两条路，对象按索引重建/按名复用/指针直传；GUR-061/062/071 维持原登记；运行时同一性未验证。
8. 脚本对照：`==`/库存链表遍历/`TravelInv`/`var travel` 只报分布，运行时未验证。
9. 与 T20-03 对象引用格式对账：保存侧 `Serialize` 与加载侧 `IndexToObject`/`StaticConstructObject` 是分离边界；中间格式一致性属 `.usa` 实际内容，未验证。

---

**提交信息：** `Add T20-04 UObject loading and object identity resolution (LoadPackage/IndexToObject/CreateExport/StaticConstructObject/StaticAllocateObject) with callsites (step 10)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** `a2b15518`  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
