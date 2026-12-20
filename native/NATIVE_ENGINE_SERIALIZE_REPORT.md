# 第 17 步（T20-15）引擎级序列化（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `23d9d10a`（第 16 步 T20-14 PostLoad 时序）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_ENGINE_SERIALIZE_REPORT.md` + `native/23_NATIVE_ENGINE_SERIALIZE_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/脚本运行时行为）。**静态路径存在 ≠ 运行时实际序列化已证。**

**CSV 对账（列语义写死）：** `native/23_NATIVE_ENGINE_SERIALIZE_CALLSITES.csv` 表头 1 行 + 数据行 **18 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**12 有地址全部唯一，0 重复，6 无地址行**（汇总行/判定行无原生地址，已在 scope/note 说明）；`file`/`line` 列**12 个有地址行全部以 DWARF `addr2line -f -C -e` 填实**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对，如 `Core/Src/UnLinker.cpp:722`），**6 个无地址行 file/line 留空并在 note 说明原因**（汇总/判定行无单一主体指令地址）；scope 列分布：`binary_native_bit24_setpoint` 5、`binary_native_farchive` 7、`binary_native_save_side` 4、`binary_native_load_chain` 2；**分项和 5+7+4+2 = 18 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **bit24 守卫位设置点（题眼，回收 T20-14 断链）——坐实**：`ULinkerLoad::CreateExport 0x08178a60` 内 `0x8178cc8 and edx,0x067f00a5`（=RF_LoadContextFlags 掩码）+ `0x8178cce or edx,0x1000200`（置 **bit24=0x1000000** + bit9=0x200 RF_Final）→ flags 参数 → `StaticConstructObject` → `StaticAllocateObject`（flags=[ebp+0x14] 第 4 参数）→ `0x81595fa mov [esi+0x1c],eax` 写 ObjectFlags。**T20-14 断链原因明确**：bit24 经 **flags 参数间接置位**，非 `or [reg+0x1c],0x1000000` 直接指令（全 ELF 该直接指令 = 0 处）。**唯一性**：全 ELF `or 0x1000200`（bit24+bit9）仅 `0x8178cce` 1 处。
2. **DWARF EObjectFlags 跨 CU 不一致判定**：主枚举（DWARF line 9422）bit24=`RF_Destroyed`、bit25=`RF_NeedPostLoad`；**移位枚举**（line 9504，另一编译单元）bit24=`RF_NeedPostLoad`、bit23=`RF_Destroyed`。运行时 bit24 用作 PostLoad 守卫（ConditionalPostLoad `test 0x1000000`）→ **移位枚举命名与运行时一致，主枚举命名不一致**；判定为**枚举版本不一致（头文件差异/陈旧），非位复用**，运行时语义以反汇编为准（bit24=PostLoad-need）。「位值整体移位 1」系值关系观察描述非移位机制证明（2026-12-20 T20-16 降级）。T20-14「RF_Destroyed 语义不符」根因即此。
3. **FArchive 读写分发**：vtable `vptr=symbol+8`；`Serialize(void*,int)` 在 **vptr+0x08**（base stub `repz ret`，实现在子类）；`operator<<` 经 `[vptr+0x08]` 分发（`operator<<(FNameEntry&)` `call [eax+0x8]`）。**IsLoading/IsSaving 字段偏移（DWARF）：ArIsLoading@0x10、ArIsSaving@0x14**（另 ArIsTrans@0x18、ArIsPersistent@0x1c、ArVer@0x4，byte_size=60）。FileReader/Writer/CountMem 差异：Serialize 各子类自实现；vptr+0x18=CountBytes（stub，唯 FArchiveCountMem 覆盖 0x081600f0 用于 size 计算）。
4. **ULinkerLoad::Serialize 链（2026-12-20 T20-17 更正残留互换）**：`ULinkerLoad::Serialize(FArchive&) 0x081755d0` → `ULinker::Serialize 0x08175320`（`UObject::Serialize 0x08153250` 读包 header → **import 表 [ebp+0x7c]=ImportMap.Count×0x1c → export 表 [ebp+0x88]=ExportMap.Count×36**）→ 再对 LazyLoaders 做 **CountBytes 字节计数**（非表读取）；`ULinkerLoad::Serialize(void*,int) 0x08174fc0` 委托 `[this+0x4f4](Loader)->vtable[0x8]`。属性序列化衔接：12 个 `U*Property::SerializeItem`（T20-03），入口 `UObject::Serialize`。
5. **保存侧对照**：`SavePackage 0x0815c020` flags 过滤 = `test [edx+0x1c],ebx`（对象 ObjectFlags & 传入掩码）；`0x815c1d1 and 0xfff8ffe7` 清 bit3/4/16/17/18（RF_Public/RF_TagImp/RF_LoadForClient/Server/Edit），**不触碰 bit24/bit25/bit29**；SavePackage 全函数**无 bit24/bit29 写点**（实扫）——保存侧不重置 PostLoad-need/done 位（加载侧 transient 状态）。**GameState struct travel 风险**：维持 T20-03 未验证判定（struct 成员 travel 继承无静态证明；保存侧无新增 travel 判定点）。
6. **加载链对照（T20-04）**：`Preload 0x08175710` 临时 set bit15（RF_Transient）+ clear bit9（RF_Final）包裹 `obj->Serialize`（`call vtable[0x34]` @`0x8175880`），Serialize 后 clear bit15——与 CreateExport bit24（持久 PostLoad-need）不同位不同时机。
7. **附带修正（真改文件）**：22 号 CSV file/line 列原生行补实（DWARF addr2line），报告「DWARF 填充」说法与实际对齐（见 §4）。
8. **GUR-001/047/051**：GUR-001 半闭→本步补 bit24 设置点+FArchive 分发+保存侧对照（静态路径更完整，`.usa` 实际写入仍运行时）；GUR-047 保存契约静态缩小；GUR-051（ConvertToNewGameState 字段拷贝）本步不涉及（脚本/数据层）。

---

## 1. bit24 守卫位设置点（任务 1，题眼，回收 T20-14 断链）

### 1.1 全 ELF ObjectFlags 写点实扫（口径写明）

**扫描方法**：`objdump -d -M intel` 全 ELF 反汇编（`/tmp/opencode/step17/full.asm`，999691 行）；grep `[reg+0x1c]` 的 `or/and/xor/mov` 写指令。

**命中总数（`[reg+0x1c]` 写，含其他结构体同偏移字段）**：

| 指令形式 | 命中数 | 说明 |
|---|---|---|
| `or DWORD PTR [reg+0x1c], imm` | 24 | 逐条枚举（见下） |
| `and DWORD PTR [reg+0x1c], imm` | 9 | 逐条枚举（见下） |
| `xor DWORD PTR [reg+0x1c], imm` | 0 | — |
| `mov DWORD PTR [reg+0x1c], imm` | 947 | 多为其他结构体字段/浮点常量（0x3f800000=1.0f 等），非 ObjectFlags |
| `mov DWORD PTR [reg+0x1c], reg` | 1795 | 寄存器-寄存器写，含 ObjectFlags 整字写入 |
| **合计** | **2779** | `[reg+0x1c]` 是跨结构体常见偏移 |

**24 个 `or` 立即数枚举**（bit24=0x1000000 高亮；2026-12-20 T20-16 对齐：首版列 20 漏 4×`0x1`，实扫 24）：`0x1`×6、`0x10`、`0x1000`、`0x400`、`0x42`×3、`0x8`×2、`0x300000`、`0x300001`×2、`0x80004`、`0x800000`、`0x8000000`、`0x2000000`(bit25)、`0x20000000`(bit29,PostLoad)、`0x40000000`、`0x80000000`。**无一个直接置 bit24（0x1000000）**。分项和 6+1+1+1+3+2+1+2+1+1+1+1+1+1+1 = 24 = 声称数。

**9 个 `and` 立即数枚举**（2026-12-20 T20-16 对齐：首版列 8 漏 1×`0xfffffffe`，实扫 9；三处 and 位标注更正）：`0xffffefff`(bit12)、`0xffffffbf`(**bit6**，首版误标 bit21)、`0xfff8ffe7`(bit3/4/16/17/18)、`0xffffffef`(**bit4**，首版误标 bit20)、`0xffff7fff`(bit15)、`0xfffffbff`(**bit10**，首版误标 bit21)、`0xfffffffe`×2(bit0)、`0xff7fffff`(bit23)。**无一个清 bit24**。分项和 1+1+1+1+1+1+2+1 = 9 = 声称数。

**关键阴性发现**：`or [reg+0x1c], 0x1000000` 直接指令 = **0 处**（T20-14 断链原因）；`or 0x1000200`（bit24+bit9）全 ELF = **1 处**（`0x8178cce` CreateExport）。

### 1.2 bit24 间接置位路径（逐条追溯）

**设置点：`ULinkerLoad::CreateExport 0x08178a60`（`Core/Src/UnLinker.cpp:722`）**：

```
0x8178cc5: edx = [edi+0x10]            // export entry flags（包文件 export map 项）
0x8178cc8: and edx, 0x067f00a5         // 掩码 = RF_LoadContextFlags（DWARF 实锤 108986533）
0x8178cce: or  edx, 0x1000200          // 置 bit24(0x1000000) + bit9(0x200 RF_Final)
0x8178cd4: [esp+0xc] = edx             // flags 参数
0x8178cea: call StaticConstructObject  // (class, outer, name, flags=edx, ...)
```

**掩码分析**：`0x067f00a5` 保留位 = {0,2,5,7,16,17,18,19,20,21,22,25,26}；**bit24 不在掩码内** → bit24 **仅来自 `or 0x1000200`**。

**传递链（flags 参数 → ObjectFlags）**：
```
CreateExport flags(edx, 含 bit24)
  → StaticConstructObject 0x0815a6c0: flags 参数 [esp+0x3c]
      → 0x815a713 [esp+0xc]=[esp+0x3c]（flags 转交 StaticAllocateObject 第 4 参数）
      → 0x815a727 call StaticAllocateObject
  → StaticAllocateObject 0x081591d0: flags 参数 [ebp+0x14]（第 4 参数）
      → 0x81594fc or [ebp+0x14], ([esi+0x1c] & 0xc000000)  // 累加既有 RF_HasStack/RF_Native
      → 0x81595ba or ah, 0x40                              // 置 bit14
      → 0x81595fa mov [esi+0x1c], eax (eax=[ebp+0x14]=flags)  // 写 ObjectFlags [obj+0x1c]
```

**判定**：**bit24 在 `ULinkerLoad::CreateExport` 经 flags 参数（`or 0x1000200`）置位，经 `StaticConstructObject → StaticAllocateObject → [obj+0x1c]` 写入 ObjectFlags**。条件：对象是包文件 **export**（新构造）；`IndexToObject`（既有对象，`0x081786f0`）**无 +0x1c 写点** → 不置 bit24。

**闭环（对照 T20-14）**：CreateExport 置 bit24 → StaticAllocateObject 写 `[obj+0x1c]` → ConditionalPostLoad（`0x8150eea test 0x1000000`）读 bit24 → virtual PostLoad。**导出对象触发 PostLoad，非导出对象不触发。**

### 1.3 DWARF EObjectFlags 跨 CU 不一致判定

| 枚举 | DWARF 位置 | bit23 | bit24 | bit25 | 与运行时一致？ |
|---|---|---|---|---|---|
| 主枚举 | line 9422（decl_file 4 line 156） | RF_NotForEdit | **RF_Destroyed** | RF_NeedPostLoad | ✗（运行时 bit24=PostLoad-need） |
| 移位枚举 | line 9504（另一 CU） | RF_Destroyed | **RF_NeedPostLoad** | RF_HasStack | ✓ |

**判定（2026-12-20 T20-16 措辞降级）**：DWARF 存在**两套 EObjectFlags 枚举**（不同编译单元，头文件版本差异/枚举陈旧），**两套枚举位值命名不一致（差 1）——「位值整体移位 1」系对值关系的观察描述，非证明存在移位机制/编译选项，本步降级**。**运行时 bit24 用作 PostLoad 守卫**（ConditionalPostLoad `test 0x1000000` + CreateExport `or 0x1000200`）→ **移位枚举命名（bit24=RF_NeedPostLoad）与运行时一致，主枚举命名（bit24=RF_Destroyed）不一致**。**结论：枚举版本不一致，非位复用；运行时语义以反汇编为准（bit24=PostLoad-need）。** T20-14「RF_Destroyed 语义不符」根因即此（本步回收）。

**RF_LoadContextFlags=0x067f00a5**（主枚举）与 CreateExport 掩码精确匹配——佐证主枚举的**组合掩码常量**可靠，但**单枚举名**（RF_Destroyed/RF_NeedPostLoad）跨 CU 不一致。

---

## 2. FArchive 读写分发（任务 2）

### 2.1 FArchive vtable 结构与关键槽位

**vtable 布局**（FArchive vtable symbol `0x08456600`，`vptr=symbol+8=0x08456608`）：

| vptr 偏移 | symbol 偏移 | 函数 | 地址 | 备注 |
|---|---|---|---|---|
| +0x00 | +0x08 | ~FArchive（deleting） | `0x0811bce0` | stub |
| +0x04 | +0x0c | ~FArchive（complete） | `0x0811bcf0` | stub |
| **+0x08** | +0x10 | **Serialize(void*,int)** | `0x0811bd20` | **base stub `repz ret`；实现在子类** |
| +0x0c | +0x14 | SerializeBits(void*,int) | `0x0811d5b0` | |
| +0x10 | +0x18 | SerializeInt(uint&,uint) | `0x0811bd30` | |
| +0x14 | +0x1c | Preload(UObject*) | `0x0811bd50` | |
| +0x18 | +0x20 | CountBytes(uint,uint) | `0x0811bd60` | stub（唯 FArchiveCountMem 覆盖 `0x081600f0`） |
| +0x1c | +0x24 | operator<<(FName&) | `0x0811bd70` | stub |
| +0x20 | +0x28 | operator<<(UObject*&) | `0x0811bd80` | stub |

**分发机制**：`operator<<` 经 `[vptr+0x08]` 调用 Serialize——实锤：`operator<<(FArchive&, FNameEntry&) 0x0814fa60` 内 `0x814fabc/0x814faeb call [eax+0x8]`（eax=vptr）。base FArchive 的 Serialize/CountBytes/operator<< 均 stub（`repz ret`），实现在具体子类。

### 2.2 IsLoading/IsSaving 判定字段偏移（DWARF 实锤）

FArchive DWARF 完整定义（byte_size=60）：

| 字段 | 偏移 | 说明 |
|---|---|---|
| _vptr.FArchive | 0x0 | vptr |
| ArVer | 0x4 | archive 版本 |
| ArNetVer | 0x8 | 网络版本 |
| ArLicenseeVer | 0xc | 授权版本 |
| **ArIsLoading** | **0x10** | **加载判定字段** |
| **ArIsSaving** | **0x14** | **保存判定字段** |
| ArIsTrans | 0x18 | 事务 |
| ArIsPersistent | 0x1c | 持久 |

**任务要求的 IsLoading/IsSaving 偏移坐实：ArIsLoading@0x10、ArIsSaving@0x14。**

### 2.3 FArchiveFileReader/Writer 与内存 archive 差异

| archive | Serialize 实现 | vptr+0x18（CountBytes） | 用途 |
|---|---|---|---|
| FArchiveFileReader | `0x0811cb80`（读文件） | stub `0x0811bd60` | 从 `.usa`/包文件读 |
| FArchiveFileWriter / FArchiveWriter | `0x082cbb50`（写） | stub `0x0811bd60` | 向文件写 |
| FArchiveCountMem | （size 计算） | **`0x081600f0`（唯一覆盖 CountBytes）** | 计算序列化字节数（size pass） |

**差异点**：Serialize 虚函数各子类自实现（FileReader 读、Writer 写、CountMem 计数）；CountBytes 仅 FArchiveCountMem 覆盖（用于 `ULinker::Serialize` 的 size 计算 pass，`[vptr+0x18]` 调用）。

### 2.4 ULinkerLoad::Serialize 本体与读取顺序

**`ULinkerLoad::Serialize(FArchive&) 0x081755d0`（`Core/Src/UnLinker.cpp:803`）**：
```
0x8175603: call ULinker::Serialize 0x08175320     // 基类序列化（header/export/import）
0x8175608: ecx = [esi+0x4f0]                      // ULinkerLoad LazyLoaders 区域字段
0x817561b: edx = [esi+0x4ec]
0x817562b: call [eax+0x18]                        // CountBytes(LazyLoaders.Count×4, LazyLoaders.ArrayDim×4)——字节计数非表读取（2026-12-20 T20-17 更正）
```

**`ULinker::Serialize 0x08175320`（`Core/Src/UnLinker.cpp:99`）读取顺序（2026-12-20 T20-16 更正两表归属与 CountBytes 改判）**：
```
0x8175355: call UObject::Serialize 0x08153250     // ① 包 header（T20-03 Serialize，size 0x42b）
0x8175367: imul edx, [ebp+0x7c], 0x1c             // ② IMPORT 表字节数 = ImportMap.Count × 0x1c（FObjectImport stride 28）
0x8175372: call [eax+0x18]                        //    CountBytes(ImportMap.Count×0x1c, ImportMap.ArrayDim×0x1c)——字节计数非表读取（2026-12-20 T20-16 更正）
0x8175387: imul [ebp+0x88] × 36                   // ③ EXPORT 表字节数 = ExportMap.Count × 36（FObjectExport stride 0x24）
0x817539a: call [edx+0x18]                        //    CountBytes(ExportMap.Count×36, ExportMap.ArrayDim×36)——字节计数非表读取（2026-12-20 T20-16 更正）
```
ULinker 字段（DWARF）：ImportMap@0x78（TArray<FObjectImport>：Data@0x78/**Count@0x7c**/ArrayDim@0x80）、ExportMap@0x84（TArray<FObjectExport>：Data@0x84/**Count@0x88**/ArrayDim@0x8c）；FObjectImport byte_size=28=0x1c、FObjectExport byte_size=36=0x24。**[ebp+0x7c]=ImportMap.Count（IMPORT 非 export）、[ebp+0x88]=ExportMap.Count（EXPORT 非 import）——T20-15 首版两表归属互换，T20-16 更正。**

**`ULinkerLoad::Serialize(void*,int) 0x08174fc0`（`Core/Src/UnLinker.cpp:899`）**：委托 `[this+0x4f4](Loader)->vtable[0x8]=Serialize`——ULinkerLoad 持 archive 于 **+0x4f4（Loader）**（DWARF：LazyLoaders@0x4e8、Loader@0x4f4）。与保存侧 `ULinkerSave::Serialize 0x08175100` 委托 `[this+0xe0]` 对称。

### 2.5 与 CreateExport/Preload 的衔接 + 属性序列化

**加载链（T20-04 衔接）**：
```
LoadPackage 0x0815b130
  → IndexToObject 0x081786f0（既有对象，无 +0x1c 写，不置 bit24）
  → CreateExport 0x08178a60（新构造，置 bit24 via flags or 0x1000200）
  → Preload 0x08175710:
       0x8175871 or ah,0x80（set bit15 RF_Transient）
       0x8175880 call [eax+0x34] = obj->Serialize(FArchive&)   // T20-04 唯一间接触发点
       0x8175883 and [ebx+0x1c],0xffff7fff（clear bit15）
  → EndLoad 0x08151b70 → ConditionalPostLoad 0x08151dec（读 bit24 → virtual PostLoad）  // T20-14
```

**属性序列化衔接（12 个 SerializeItem，T20-03）**：`UObject::Serialize 0x08153250` 内按 UProperty 类型分发到 12 个 `U*Property::SerializeItem`（nm 实锤）：UArrayProperty / UBoolProperty / UByteProperty / UDelegateProperty / UFixedArrayProperty / UFloatProperty / UIntProperty / UMapProperty / UNameProperty / UObjectProperty / UStrProperty / UStructProperty。**计数 12 确认。**

---

## 3. 保存侧对照（任务 3）

### 3.1 SavePackage flags 过滤与 export 表

**`UObject::SavePackage 0x0815c020`（size `0x2275`，`Core/Src/UnObj.cpp:2863` 区域）**：
```
0x815c320: edx = [0x8632618]              // 对象数组
0x815c326: edx = [edx+eax*4]              // 对象
0x815c329: test [edx+0x1c], ebx           // 对象 ObjectFlags & flags 参数（保存掩码）
0x815c32c: je skip                        // (flags & objflags)==0 -> 跳过（不保存）
0x815c32e: eax = [edx+0x18]               // Outer（非零继续）
```
**保存侧包级过滤 = UObject flags（+0x1c）& 传入掩码 ebx**；与加载侧 CreateExport 的 RF_LoadContextFlags 掩码（`and 0x067f00a5`）**对称**（加载掩码保留位 vs 保存过滤掩码）。

### 3.2 bit24/bit29 在保存侧的处置

**`0x815c1d1 and [eax+0x1c], 0xfff8ffe7`**（`UObject::ClearFlags`，`Core/Inc/UnObjBas.h:747`，SavePackage 内联调用）：清除位 = bit3(RF_Public) / bit4(RF_TagImp) / bit16(RF_LoadForClient) / bit17(RF_LoadForServer) / bit18(RF_LoadForEdit)。**不触碰 bit24/bit25/bit29。**

**SavePackage 全函数（`0x0815c020`–`0x0815e295`）实扫**：`or/and/mov` 与 `0x1000000`/`0x2000000`/`0x20000000` on `+0x1c` 命中 = **仅 `0x815c1d1`（清 bit3/4/16/17/18）**，**无 bit24/bit25/bit29 写点**。

**判定**：**保存侧不重置 bit24（PostLoad-need）/ bit29（PostLoad-done）**——这些位是**加载侧 transient 状态**（CreateExport 置 bit24、PostLoad 置 bit29），保存只清 load-context flags（Public/TagImp/LoadFor*）。**保存/加载对 bit24/bit29 处置不对称**（保存不清，加载置）。

### 3.3 GameState struct travel 风险点（T20-03 未定死，本步判定）

**引用 T20-03 §3.3 结论**（本步未新增改变判定的证据）：
- travel 属性级门控**只在 ExportTravel 文本导出路径**（CPF_Travel 唯一判定点 `0x81d696c testb $0x1,0x3e`）；`Serialize`/`SavePackage` 正文**无** travel bit 判定点（T20-03 实扫）。
- GameState `var travel array<DynamicGameStateVariable> GameStateVariables` 与 struct 成员：二进制走 `UArrayProperty`/`UStructProperty::SerializeItem` 容器遍历，**struct 成员是否随外层 array 序列化取决于容器 serializer，无 DWARF 名映射，明确未验证**，不给"一定丢/一定保留"结论。
- **本步（T20-15）保存侧对照**：SavePackage flags 过滤（`test [edx+0x1c],ebx`）+ `UObject::Serialize` 分发与 T20-03 一致，**未新增 travel 判定点**。**GameState struct travel 风险维持 T20-03 未验证判定。**

### 3.4 保存侧与加载侧对称性总结

| 维度 | 加载侧（CreateExport/ULinkerLoad） | 保存侧（SavePackage/ULinkerSave） | 对称性 |
|---|---|---|---|
| 对象过滤 | RF_LoadContextFlags 掩码 `and 0x067f00a5` | UObject flags & 传入掩码 `test [edx+0x1c],ebx` | 对称（掩码过滤） |
| import 表 | 读（`[ebp+0x7c]=ImportMap.Count×0x1c`，CountBytes 计数） | 写（import 表构建） | 对称（读 vs 写） |
| export 表 | 读（`[ebp+0x88]=ExportMap.Count×36`，CountBytes 计数） | 写（export 表构建） | 对称（读 vs 写） |
| bit24（PostLoad-need） | CreateExport `or 0x1000200` 置位 | **不触碰** | **不对称**（加载置、保存不清） |
| bit29（PostLoad-done） | PostLoad 置位 | **不触碰** | **不对称**（同上） |
| load-context flags | （加载时置） | ClearFlags 清 bit3/4/16/17/18 | 对称（保存清加载置） |
| archive 委托 | `[this+0x4f4](Loader)` | `[this+0xe0]` | 结构对称（不同偏移） |

---

## 4. 附带修正（任务 4，同一推送，真改文件）

### 4.1 T20-14 遗留：22 号 CSV file/line 列原生行补实

**T20-14 §0/CSV 对账声称** 22 号 CSV「`file`/`line` 原生行依 DWARF `addr2line` 填充」。**实查**：22 号 CSV（`native/22_NATIVE_POSTLOAD_CALLSITES.csv`）原生行 file/line 列**实际全空**（T20-14 生成时未填），与报告声称不符。

**本步真改**：以 DWARF `addr2line -f -C -e` 补实 22 号 CSV 全部有地址行的 file/line（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对）。补实映射（addr2line 权威值）：

**22 号 CSV 实有 13 有地址行**（2026-12-20 T20-16 区分：首版表混入 T20-14 散文地址，本步更正并补实值）：

| address（22 CSV 行） | 函数 | file | line（addr2line 实值） |
|---|---|---|---|
| `08150ec0` | ConditionalPostLoad 入口 | Core/Src/UnObj.cpp | 392 |
| `08150eea` | ConditionalPostLoad 守卫 | Core/Src/UnObj.cpp | 394 |
| `08150f0e` | ConditionalPostLoad call PostLoad | Core/Src/UnObj.cpp | 397 |
| `08150f11` | ConditionalPostLoad bit29 检查 | Core/Src/UnObj.cpp | 398 |
| `0814fff0` | UObject::PostLoad | **Core/Inc/UnFile.h** | 203 |
| `08127b53` | UClass::PostLoad call | Core/Src/UnClass.cpp | 929 |
| `08151dec` | UObject::EndLoad call | Core/Src/UnObj.cpp | 2620 |
| `081dca88` | PostLoadGame 派发 | Engine/Src/UnGame.cpp | 2328 |
| `081dcb27` | DetailChange call | Engine/Src/UnGame.cpp | 2353 |
| `081dc365` | PreBeginPlay 循环 | Engine/Src/UnGame.cpp | 2102 |
| `081dc3e4` | BeginPlay 循环 | Engine/Inc/EngineClasses.h | 1036 |
| `081dbf62` | TravelInfo 消费 | Engine/Src/UnGame.cpp | 1744 |
| `081d7023` | DestroyActor(旧 PC) | Engine/Src/UnGame.cpp | 1530 |

**非 22 CSV 地址（T20-14 报告散文，不在 CSV 映射表内）**：`081dc530`/`081dc5d5`/`081d6fb7`/`081d7006`/`081dcd7c`/`081dcf3a`——这些是 T20-14 报告正文引用的地址，**非 22 号 CSV 数据行**，首版误混入本表，本步移除。

**报告「DWARF 填充」说法对齐**：T20-14 报告 §0 声称 file/line 已填——本步实查为全空，**本步真填补实**，使报告声称与实际对齐（不再声称填了实际全空）。22 号 CSV 仍 24 数据行、13 有地址/13 唯一、分项和=24（行数不变，file/line 列填充）。

### 4.2 修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/23_NATIVE_ENGINE_SERIALIZE_CALLSITES.csv` | 新增，18 数据行 + 1 表头 | +19 |
| `native/NATIVE_ENGINE_SERIALIZE_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/22_NATIVE_POSTLOAD_CALLSITES.csv` | file/line 列原生行补实（13 有地址行，DWARF addr2line） | ±13 行内容填充（行数不变，仍 24 数据行） |
| `native/NATIVE_POSTLOAD_REPORT.md` | §0/CSV 对账「DWARF 填充」说法对齐（注明 T20-14 声称、T20-15 实查补实） | ±2 行内容替换（行数不变） |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：22 CSV 仍 24 数据行（file/line 填充非增删）；T20-14 报告行数不变（说法对齐内容替换）；23 CSV 新增 19 行。

---

## 5. 未决收尾（任务 5）

### 5.1 GUR-001 / 047 / 051 逐条

| GUR | 定义 | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-001** | 哪个 per-property serializer 路径写玩家状态字段 | **静态进一步缩小**：本步坐实 bit24 设置点（CreateExport flags）+ FArchive 分发（vptr+0x08 Serialize）+ ULinker::Serialize 读取顺序（header→export→import）+ 保存侧 flags 过滤 + 12 SerializeItem 计数。**但**：具体哪个 SerializeItem 写哪个玩家状态字段、`.usa` 实际字段写入仍须运行时/数据。 | `.usa` 实际字段写入；per-property 到玩家状态字段的精确映射。 |
| **GUR-047** | GameState/player/inventory 完整保存序列化契约 | **静态缩小**：保存侧契约静态骨架坐实（SavePackage flags 过滤 `test [edx+0x1c],ebx` + ClearFlags 清 load-context + UObject::Serialize 分发 + ULinkerSave 委托 `[this+0xe0]`）；bit24/bit29 保存侧不触碰。**但**：契约完整内容（哪些字段实际序列化）须运行时/数据；GameState struct travel 继承维持 T20-03 未验证。 | 完整序列化契约内容；GameState struct travel 继承。 |
| **GUR-051** | ConvertToNewGameState 是否拷贝新 GameState 类所需全部字段 | **本步不涉及**：ConvertToNewGameState 是脚本/数据层（GameState 类转换），本步聚焦引擎级序列化（FArchive/ULinkerLoad/SavePackage）。**维持既有判定（OPEN_BLOCKED_BY_DATA）**，本步不提供新证据。 | 全部（脚本/数据层 + 运行时）。 |

**本步能静态关闭的子问题**：bit24 设置点（T20-14 断链回收）、DWARF 枚举不一致根因、FArchive vtable/IsLoading/IsSaving 偏移、ULinker::Serialize 读取顺序、保存侧 flags 过滤、bit24/bit29 保存侧处置、12 SerializeItem 计数。
**本步缩小范围但仍未闭的**：GUR-001（`.usa` 实际写入）、GUR-047（契约完整内容 + GameState struct travel）。
**本步不涉及的**：GUR-051（脚本/数据层）。

### 5.2 与 T20-16 / T20-17 的边界

- **T20-16（FName 表与 index 0x13d 恢复）**：本步用到的 FName（`ENGINE_PostLoadGame` 等事件名、`intUObjectexec...` 注册名）依赖 FName 表解析（`FindFunctionChecked` 内 FName→UFunction）。**T20-16 的前置**：FName 表布局（`FName::Names 0x0862e56c`、`FName::NameHash 0x0862e580`）、`FName::StaticInit 0x0814c4b0`、index 0x13d 对应名称须 T20-16 展开。本步留的前置：**`UPackageMap::SerializeName 0x08170cc0` / `FNameEntry operator<< 0x0814fa60` 内 FName 序列化/解析**是 T20-16 切入点（本步仅述其存在，未展开 FName 表机制）。
- **T20-17（NPC/AI native bodies 抽样）**：本步聚焦序列化（FArchive/ULinkerLoad/SavePackage），**未涉及 AI/Controller exec 方法**。T20-17 的 `AAIController::execWaitToSeeEnemy` 等是普通 native function（经 `UFunction::Bind` 分发，T20-12 已坐实机制），其**方法语义**与序列化无关。本步留的前置：无（T20-17 不依赖本步序列化结论；二者正交）。
- **本步不留的前置**：bit24 设置点/FArchive 分发/ULinker::Serialize 链/保存侧对照已闭合，T20-16/T20-17 可直接复用本步加载/保存链结论。

---

## 6. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 18（分项和 5+7+4+2） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 12 有地址 / 12 唯一 / 0 重复 / 6 无地址 | ✅ |
| file/line 填实或说明 | 不许全空/不许假填 | 12 有地址行 DWARF 填实；6 无地址行 note 说明 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 18 = 18 | ✅ |
| bit24 设置点 | 坐实或断链+过程 | §1.2（**坐实**：CreateExport `or 0x1000200` flags 间接置位；T20-14 断链原因明确） | ✅ |
| ObjectFlags 写点实扫 | 口径写明+命中总数 | §1.1（or 24/and 9/xor 0/mov imm 947/mov reg 1795=2779；扫描方法写明） | ✅ |
| bit24 间接置位路径 | 逐条追溯 | §1.2（CreateExport→StaticConstructObject→StaticAllocateObject→[obj+0x1c]） | ✅ |
| DWARF RF_Destroyed 命名判定 | 枚举陈旧/位复用 | §1.3（**枚举版本不一致**：主/移位两套枚举，移位 bit24=RF_NeedPostLoad 与运行时一致） | ✅ |
| FArchive vtable 结构 | 槽位+指令证据 | §2.1（vptr+0x08=Serialize；operator<< 经 [vptr+0x08]） | ✅ |
| IsLoading/IsSaving 偏移 | 符号+指令证据 | §2.2（ArIsLoading@0x10、ArIsSaving@0x14，DWARF 实锤） | ✅ |
| FileReader/Writer/内存差异 | 差异点 | §2.3（Serialize 子类自实现；CountBytes 唯 FArchiveCountMem 覆盖） | ✅ |
| ULinkerLoad::Serialize 本体 | 读取顺序+衔接 | §2.4（header→import×0x1c→export×36，CountBytes 计数；委托 Loader@0x4f4；2026-12-20 T20-17 更正互换） | ✅ |
| 属性序列化衔接 | 12 SerializeItem 入口 | §2.5（UObject::Serialize 分发 12 个 SerializeItem，计数确认） | ✅ |
| 保存侧 flags 过滤 | 指令证据 | §3.1（test [edx+0x1c],ebx；ClearFlags 清 bit3/4/16/17/18） | ✅ |
| bit24/bit29 保存侧处置 | 坐实 | §3.2（SavePackage 无 bit24/bit29 写点；保存不清 PostLoad 位） | ✅ |
| GameState struct travel | 能否静态判定 | §3.3（维持 T20-03 未验证；本步无新增判定点） | ✅ |
| 附带修正真改 | diff 含被改文件 | §4（22 CSV file/line 补实 + T20-14 报告说法对齐；4 文件） | ✅ |
| 22 CSV file/line 补实 | 落地 | §4.1（13 有地址行 DWARF 填实；说法对齐） | ✅ |
| GUR-001/047/051 | 逐条清单 | §5.1（001/047 缩小、051 不涉及，与正文表对齐） | ✅ |
| T20-16/T20-17 边界 | 指出前置 | §5.2 | ✅ |
| 运行时未写成已验证 | 是 | `.usa` 写入/字段映射/契约内容均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 7. 运行时边界（必须写明，不得省略）

1. **运行时实际序列化结果未验证**：本步坐实静态序列化链/分发/flags 处置，**未验证** `.usa` 实际字段写入、per-property 到玩家状态字段的精确映射、运行时 archive 实际类型。
2. **`.usa` 未碰**：未读/写/删存档文件；包文件实际 export/import 表内容、实际序列化字段未验证。
3. **DWARF EObjectFlags 跨 CU 不一致**：主/移位两套枚举位值移位 1；运行时语义以反汇编为准（bit24=PostLoad-need），**枚举名的最终权威来源（哪套是编译时实际使用的头文件）未验证**。
4. **GameState struct travel 继承未验证**：维持 T20-03 判定（struct 成员是否随外层 array 序列化无静态证明）。
5. **GUR-051 不涉及**：ConvertToNewGameState 是脚本/数据层，本步未提供证据。
6. **FName 表机制未展开**：本步仅述 FName 序列化/解析存在（UPackageMap::SerializeName / FNameEntry operator<<），表布局/哈希/index 恢复留 T20-16。
7. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 8. 结论

1. **bit24 设置点（题眼，T20-14 断链回收）**：`ULinkerLoad::CreateExport 0x08178a60` 经 flags 参数 `or 0x1000200`（bit24+bit9）置位，掩码 `0x067f00a5`=RF_LoadContextFlags 不含 bit24；传递链 CreateExport→StaticConstructObject→StaticAllocateObject（flags=[ebp+0x14]）→`0x81595fa mov [esi+0x1c]`写 ObjectFlags。**全 ELF `or [reg+0x1c],0x1000000` 直接指令 = 0 处**（T20-14 断链原因：间接置位）；`or 0x1000200` 唯一（`0x8178cce`）。导出对象置 bit24→触发 PostLoad；IndexToObject 既有对象不置。
2. **DWARF 枚举判定**：两套 EObjectFlags（主/移位）位值移位 1；移位枚举 bit24=RF_NeedPostLoad 与运行时一致，主枚举 bit24=RF_Destroyed 不一致；**枚举版本不一致（非位复用），运行时语义以反汇编为准**。
3. **FArchive 分发**：vptr+0x08=Serialize（base stub，子类实现）；operator<< 经 [vptr+0x08]；**ArIsLoading@0x10、ArIsSaving@0x14**（DWARF）；FileReader/Writer/CountMem 差异（CountBytes 唯 FArchiveCountMem 覆盖）。
4. **ULinkerLoad::Serialize 链（2026-12-20 T20-17 更正残留互换）**：ULinker::Serialize 读 header（UObject::Serialize）→**import 表（[ebp+0x7c]×0x1c）→export 表（[ebp+0x88]×36）**，CountBytes 字节计数非表读取；ULinkerLoad 委托 Loader@0x4f4；属性序列化 12 个 SerializeItem（UObject::Serialize 分发）。
5. **保存侧对照**：SavePackage flags 过滤 `test [edx+0x1c],ebx`；ClearFlags 清 bit3/4/16/17/18；**bit24/bit29 保存侧不触碰**（加载 transient 状态）；GameState struct travel 维持 T20-03 未验证。
6. **附带修正**：22 号 CSV file/line 原生行补实（13 行 DWARF addr2line）；T20-14 报告「DWARF 填充」说法对齐（实查全空→本步真填）。
7. **GUR**：GUR-001/047 静态缩小（`.usa` 写入/契约内容仍运行时）；GUR-051 不涉及。
8. **T20-16/T20-17 前置**：FName 表/UPackageMap::SerializeName→T20-16；T20-17 正交无前置。

---

**提交信息：** `Add T20-15 engine-level serialization: bit24 setpoint recovered (CreateExport or 0x1000200 via flags arg, T20-14 broken-link resolved), DWARF EObjectFlags cross-CU inconsistency judged (shifted enum bit24=RF_NeedPostLoad matches runtime), FArchive vtable (Serialize@vptr+0x08, ArIsLoading@0x10/ArIsSaving@0x14), ULinker::Serialize read order (header/export x0x1c/import x36), save-side flags filter + bit24/bit29 untouched; fix 22 CSV file/line fill; native/23_NATIVE_ENGINE_SERIALIZE_CALLSITES.csv + native/NATIVE_ENGINE_SERIALIZE_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
