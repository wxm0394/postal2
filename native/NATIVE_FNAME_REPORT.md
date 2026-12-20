# 第 18 步（T20-16）FName 表 / index 0x13d（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `f808ac76`（第 17 步 T20-15 引擎级序列化）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_FNAME_REPORT.md` + `native/24_NATIVE_FNAME_CALLSITES.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节/动态 FName index）。**静态路径存在 ≠ 运行时实际派发已证。**

**CSV 对账（列语义写死）：** `native/24_NATIVE_FNAME_CALLSITES.csv` 表头 1 行 + 数据行 **21 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体指令地址（无地址行不硬填、不留 `??`，在 note 说明）；**9 有地址全部唯一，0 重复，12 无地址行**（结构行/判定行/修正行无单一主体指令地址，已在 scope/note 说明）；`file`/`line` 列 **9 个有地址行全部以 DWARF `addr2line -f -C -e` 填实**（前缀 `/media/sf_POSTAL2PL/` 剥为仓库相对，如 `Core/Src/UnName.cpp:126`），**12 个无地址行 file/line 留空并在 note 说明原因**；scope 列分布：`binary_native_fname_struct` 6、`binary_native_index_0x13d` 3、`binary_native_fname_mech` 3、`binary_native_serialize` 2、`binary_native_fixup` 7；**分项和 6+3+3+2+7 = 21 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **index 0x13d 名称判定（题眼）= "EndState"，T20-06 假设"Destroyed"错误**：FName::StaticInit 硬编码名表静态解码——index=0x13d(317) 的 `AllocateNameEntry` name_ptr=`0x08460c84`，objdump -s 读 wide string = **"EndState"**。`addr2line 0x081f0b0f`（DestroyActor 内该 FName 的 FindFunctionChecked 调用点）= `UObject::eventEndState`（`UnObjBas.h:1100`），双重佐证。**"Destroyed" 不在 289 个硬编码名中**，是独立动态 FName 全局 `ENGINE_Destroyed`（`0x86373d8`，UEngine::Init 动态构造 `FName("Destroyed")`）。
2. **DestroyActor 事件派发复核（T20-06 更正）**：DestroyActor（`0x081f0900`）派发 **3 个**事件非 1 个——① `0x81f0b0f` FName=0x13d="**EndState**"（victim）；② `0x81f0df9` FName=[`0x86373d8`]=ENGINE_Destroyed="**Destroyed**"（victim）；③ `0x81f0e72` FName=[`0x86373d0`]=ENGINE_LostChild="**LostChild**"（Owner 通知）。**T20-06「Destroyed 事件 FName 0x13d」双重错误**：0x13d=EndState（非 Destroyed）；Destroyed 经 ENGINE_Destroyed 动态 FName（非 0x13d）。
3. **FNameEntry 结构（DWARF byte_size=140）**：Index@0(int) / Flags@4 / HashNext@8(FNameEntry* 哈希链) / Name@12(内联 wchar_t[64]=128B)。**FName 结构（DWARF byte_size=4）单成员 Index@0——FName 即 int 索引**，比较 = 整数相等。
4. **全局名字表**：`FName::Names@0x862e56c`（TArray<FNameEntry*> 12B：Data@0/Count@4/ArrayDim@8）；`FName::NameHash@0x862e580`（**4096 桶** × 4B，Hardcode 内 `and edx,0xfff` 取模）；`FName::Available@0x862e560`；哈希查表 `GCRCTable@0x85abe00`（0x400B）。初始化：`FName::StaticInit 0x0814c4b0`（size 0x32c8）清零 4096 桶 + **289 个硬编码名** `AllocateNameEntry`+`Hardcode`；index 范围 0..1101（稀疏，813 缺失 = 包动态加载名）。
5. **FName 哈希/比较机制**：`FName::FName(wchar*, EFindName) 0x0814f780` 哈希名（GCRCTable 查表 + 大小写归一）→ NameHash 桶 → `appStricmp` 比对（`0x814f871 call appStricmp`）；命中返回已有 index，未命中分配新 index。**FName 相等 = Index 整数相等**（`UObject::FindObjectField 0x8150faf cmp [eax+0x20],edx`）。
6. **FindFunctionChecked 解析链（`0x081571e0`）**：`UObject::FindObjectField(this, FName, int)` → `Cast<UFunction>`；null 时 `FName::Names.Data[FName 索引]` → FNameEntry* → `.Name@12`（显示用）。**FName(索引) → Names.Data[索引] → FNameEntry → .Name**。
7. **序列化衔接**：`UPackageMap::SerializeName 0x08170cc0` 以**整数索引**序列化名字（archive `[vptr+0x10]`=SerializeInt）；`FNameEntry operator<< 0x0814fa60` 写**名字字符串**（包 export 表用）——两种编码路径分工。
8. **附带修正（T20-15 遗留，7 项真改）**：① ULinker 两表归属互换更正（[ebp+0x7c]=ImportMap.Count 非 export、[ebp+0x88]=ExportMap.Count 非 import）；② CountBytes 三处改判（[vptr+0x18]=CountBytes 字节计数非表读取）；③ §1.1 枚举清单数对齐（or 24 非 20、and 9 非 8）；④ 三处 and 位标注更正（0xffffffbf=bit6 非 bit21、0xffffffef=bit4 非 bit20、0xfffffbff=bit10 非 bit21）；⑤ §4.1 映射表非 CSV 地址区分 + 实值补齐；⑥「位值整体移位 1」措辞降级；⑦ 22 号 CSV bit24 断链表述更新（已被 T20-15 回收）。
9. **GUR-016 静态关闭**：index 0x13d 名称 = EndState（硬编码名表静态解码 + addr2line 佐证）；销毁前事件名判定完成。

---

## 1. FName 表结构与 index 0x13d（任务 1，题眼）

### 1.1 FNameEntry / FName 结构（DWARF 实锤）

**FNameEntry**（DWARF 完整定义，decl_file 12 line 38，byte_size=140）：

| 字段 | 偏移 | 类型 | 说明 |
|---|---|---|---|
| Index | 0x0 | int（type `<0x84ca5>`） | 名字索引 |
| Flags | 0x4 | （type `<0x81c39>`） | 标志（FNAME_Add=1/FNAME_Intrinsic=2 等，EFindName 枚举） |
| HashNext | 0x8 | FNameEntry*（type `<0x84d0c>`） | 哈希链下一项 |
| Name | 0xc | array[64] wchar_t（upper_bound 63） | **内联** wchar 名（64×2=128B）；12+128=140 ✓ |

**FName**（DWARF 完整定义，byte_size=4）：单成员 **Index@0**。**FName 值 = 全局名字表索引（int）**；字符串经 `FName::Names.Data[index]->Name` 解析；**FName 相等 = Index 整数相等**。

### 1.2 全局名字表与初始化

| 全局 | 地址 | 大小 | 结构 |
|---|---|---|---|
| `FName::Names` | `0x862e56c` | 0xc（12B） | TArray<FNameEntry*>：Data@0 / Count@4 / ArrayDim@8 |
| `FName::NameHash` | `0x862e580` | 0x4000（16384B） | **4096 桶** × 4B 指针（哈希桶头） |
| `FName::Available` | `0x862e560` | 0xc | TArray 类 |
| `FName::Initialized` | `0x8632580` | 4 | 初始化标志 |
| `GCRCTable` | `0x85abe00` | 0x400（1024B） | CRC 哈希查表 |

**初始化点 `FName::StaticInit 0x0814c4b0`**（size `0x32c8`，`Core/Src/UnName.cpp:126`）：
```
0x814c4ef-0x814c502: 清零 NameHash 4096 桶（循环 cmp eax,0x1000）
然后 289 组：AllocateNameEntry(name_ptr, index, flags, 0) + Hardcode(entry)
```
- **硬编码名 289 个**（实扫 StaticInit 全函数 `AllocateNameEntry` 调用计数）。
- index 范围 **0..1101**（稀疏；区间内 813 个缺失 = 包动态加载名，非硬编码）。
- **index 0x13d=317 在硬编码表中**（present）。

**`AllocateNameEntry 0x0814c400`**（`Core/Src/UnName.cpp:267`）：分配 FNameEntry，`[ebx]=index`（Index@0）、`[ebx+4]=flags`、`[ebx+8]=HashNext`、`appStrcpy(Name@12, name)`；长度截断（`appStrlen` 后 `edx=0x3f-len`，超 63 字符截断）。

**`FName::Hardcode 0x0814bef0`**（`Core/Src/UnName.cpp:32`）：逐 wchar 哈希（GCRCTable 查表，`lea esi,[eax-0x61]/cmp si,0x19/cmovbe` 大小写归一 a-z→A-Z）→ `and edx,0xfff`（4096 桶）→ `NameHash[edx]=entry` → Names 数组增长。

### 1.3 index 0x13d 名称判定（题眼）

**判定方法**：StaticInit 反汇编提取全部 `(index, name_ptr)` 对 → index=0x13d(317) → name_ptr=`0x08460c84` → `objdump -s` 读 wide string。

**结果**：`0x08460c84` = **"EndState"**（E.n.d.S.t.a.t.e）。

**双重佐证**：`addr2line 0x081f0b0f`（DestroyActor 内使用 FName 0x13d 的 `FindFunctionChecked` 调用点）= **`UObject::eventEndState`**（`Engine/Inc/UnObjBas.h:1100`）——DWARF 内联帧名与硬编码名表解码一致。

**T20-06 更正**：T20-06 假设 index 0x13d = "Destroyed" 事件。**实际 0x13d = "EndState"**。"Destroyed" **不在 289 个硬编码名中**，是独立动态 FName 全局 `ENGINE_Destroyed`（见 §1.4）。

### 1.4 DestroyActor 事件派发复核（T20-06 更正）

DestroyActor（`0x081f0900`）内 **3 个** `FindFunctionChecked` 事件派发（非 T20-06 所述 1 个）：

| # | 调用点 | FName 来源 | 名称 | 对象 |
|---|---|---|---|---|
| ① | `0x81f0b0f` | 立即数 `0x13d` | **EndState**（硬编码 index 317） | victim |
| ② | `0x81f0df9` | `[0x86373d8]`=ENGINE_Destroyed | **Destroyed**（动态 FName） | victim |
| ③ | `0x81f0e72` | `[0x86373d0]`=ENGINE_LostChild | **LostChild**（动态 FName） | Owner 通知 |

**ENGINE_Destroyed（`0x86373d8`）= FName("Destroyed")**，由 `UEngine::Init 0x081c4380` 动态构造：
```
0x81c43e5: lea eax,[esp+0x3c]
0x81c43ec: call FName::FName(wchar* 0x8460bee="Destroyed", EFindName=2)
0x81c43f1: eax=[esp+0x3c]
0x81c4405: mov [0x86373d8],eax
```
`0x8460bee` wide string = "Destroyed"（objdump -s 解码 D.e.s.t.r.o.y.e.d）。**ENGINE_Destroyed 的 index 在 UEngine::Init 时动态分配（运行时值，静态不可定）**；ENGINE_LostChild（`0x86373d0`）同理。

**T20-06 双重错误更正**：
1. FName 0x13d 名称 = **EndState**（非 Destroyed）。
2. Destroyed 事件经 **ENGINE_Destroyed 动态 FName**（非 0x13d）；DestroyActor 派发 **3 事件**（EndState/Destroyed/LostChild）非 1 事件。

### 1.5 FName 比较/哈希机制

- **比较**：FName byte_size=4 单成员 Index@0 → **相等 = Index 整数相等**。实锤：`UObject::FindObjectField 0x08150f70` 内 `0x8150faf cmp [eax+0x20],edx`（edx=FName 索引），按索引整数比较字段。
- **哈希查找**：`FName::FName(wchar*, EFindName) 0x0814f780`（`Core/Src/UnName.cpp:58`）：`0x814f84e mov edi,[esi*4+0x862e580]`（NameHash 桶头）→ `0x814f871 call appStricmp 0x08126c20`（比对名）；哈希同 Hardcode（GCRCTable 查表 + 大小写归一）；命中返回已有 index，未命中分配新 index。
- **appStricmp 调用点抽样**：FName ctor 内 `0x814f871`（坐实）；哈希链遍历 NameHash[桶]→HashNext。

### 1.6 FindFunctionChecked 解析链（`0x081571e0`）

```
FindFunctionChecked(UObject* this=[esp+0x20], FName=[esp+0x24], int=[esp+0x28]):
  0x8157206: call UObject::FindObjectField 0x08150f70 (this, FName, int) -> UObject*
  0x815720e: call Cast<UFunction> 0x08162360 -> UFunction*
  if null:
    0x815723c: eax = [0x862e56c] = FName::Names.Data
    0x8157241: eax = [eax + edx*4]   (edx = FName 索引) = FNameEntry*
    0x815724c: eax += 0xc            = &FNameEntry.Name
    Logf 警告用名（"function %s not found..."）
```
**解析链**：FName(索引) → `Names.Data[索引]` → FNameEntry* → `.Name@12`（显示）；实际 UFunction 查找经 `FindObjectField` 按索引比较字段。

---

## 2. 序列化衔接（任务 2）

### 2.1 UPackageMap::SerializeName（名字以整数索引序列化）

**`UPackageMap::SerializeName 0x08170cc0`**（`Core/Src/UnCoreNet.cpp:105`）：
```
0x8170d1a: call [eax+0x10]   ; eax=[edi]=archive vptr; [vptr+0x10]=FArchive::SerializeInt 0x0811bd30
```
**名字在包文件中 = 整数索引（SerializeInt），非字符串**。加载时 index → FNameEntry 经 `FName::Names` 表重映射。

### 2.2 FNameEntry operator<<（名字字符串序列化）

**`operator<<(FArchive&, FNameEntry&) 0x0814fa60`**（`Core/Src/UnName.cpp:237`）：
```
0x814fa8e: cmp [ebx+4],0x3f   ; Flags 检查（FNameEntry.Flags@4）
0x814fa94: edi=[ebx+0x10]     ; 字段
经 archive [vptr+0x08]=Serialize 写名字字符串
```
**用于包 export 表的名字编码（字符串）**。

### 2.3 两种编码路径分工

| 路径 | 函数 | 编码 | 用途 |
|---|---|---|---|
| 对象引用中的名字 | `UPackageMap::SerializeName` | **整数索引**（SerializeInt） | 包内对象引用的名字（紧凑） |
| export 表名字 | `FNameEntry operator<<` | **字符串** | 包 export 表的名字（自描述） |

**加载时 FName 重映射**：包文件存 index；加载经 `FName::Names.Data[index]` 解析为 FNameEntry（运行时重映射到本进程名字表）。

---

## 3. 附带修正（任务 3，同一推送，真改文件）

### 3.1 T20-15 遗留①：ULinker 两表归属互换更正

**T20-15 §2.4 称**：「export 表（[ebp+0x7c]×0x1c）→ import 表（[ebp+0x88]×36）」。

**本步更正（DWARF 实锤）**：
- ULinker DWARF：`ImportMap@0x78`（TArray<FObjectImport>：Data@0x78 / **Count@0x7c** / ArrayDim@0x80）、`ExportMap@0x84`（TArray<FObjectExport>：Data@0x84 / **Count@0x88** / ArrayDim@0x8c）。
- `FObjectImport` byte_size=**28=0x1c**；`FObjectExport` byte_size=**36=0x24**。
- **正确**：`[ebp+0x7c]`=ImportMap.Count × 0x1c = **IMPORT 表**；`[ebp+0x88]`=ExportMap.Count × 36 = **EXPORT 表**。
- **T20-15 两表归属互换错误**（把 import 说成 export、export 说成 import）。

### 3.2 T20-15 遗留②：CountBytes 三处改判

**T20-15 称**：`ULinker::Serialize` 的 `[eax+0x18]` 调用「读 export 表 / 读 import 表」。

**本步更正（反汇编实锤）**：
- FArchive `vptr+0x18` = **CountBytes(uint,uint)** `0x0811bd60`（FileReader/Writer 为 stub `repz ret`；唯 FArchiveCountMem `0x081600f0` 覆盖）。
- 三处调用：`ULinker::Serialize 0x8175372`（CountBytes(ImportMap.Count×0x1c, ImportMap.ArrayDim×0x1c)）、`0x817539a`（CountBytes(ExportMap.Count×36, ExportMap.ArrayDim×36)）、`ULinkerLoad::Serialize 0x817562b`（CountBytes(LazyLoaders.Count×4, LazyLoaders.ArrayDim×4)）。
- **均为字节计数（size 计算 pass），非表读取**。实际表数据读取经 archive `Serialize`（operator<<）。
- **T20-15 CountBytes 误读为表读取，本步改判。**

### 3.3 T20-15 遗留③：§1.1 枚举清单数对齐

**T20-15 §1.1 声称** or imm 24 / and imm 9，但**清单仅列 20 个 or、8 个 and**。

**本步实扫对齐**：
- `or [reg+0x1c],imm` 实扫 **24**：`0x1×6` / 0x10 / 0x1000 / 0x2000000 / 0x20000000 / 0x300000 / 0x300001×2 / 0x400 / 0x40000000 / 0x42×3 / 0x8×2 / 0x800000 / 0x8000000 / 0x80000000 / 0x80004。**T20-15 列 0x1×2，实为 0x1×6（漏 4 个 0x1）**→ 清单 20 vs 实扫 24。
- `and [reg+0x1c],imm` 实扫 **9**：0xffffefff / 0xffffffbf / 0xfff8ffe7 / 0xffffffef / 0xffff7fff / 0xfffffbff / **0xfffffffe×2** / 0xff7fffff。**T20-15 列 0xfffffffe×1，实为 ×2（漏 1）**→ 清单 8 vs 实扫 9。
- **对齐后**：or 24（清单补 4×0x1）、and 9（清单补 1×0xfffffffe）；分项和=声称数。

### 3.4 T20-15 遗留④：三处 and 位标注更正

**T20-15 §1.1 and 位标注错误（按 ~mask 清位计算）**：

| mask | T20-15 标注 | **实际清除位** | 更正 |
|---|---|---|---|
| `0xffffffbf` | bit21 | ~0x40 = **bit6** | ✗→bit6 |
| `0xffffffef` | bit20 | ~0x10 = **bit4** | ✗→bit4 |
| `0xfffffbff` | bit21 | ~0x400 = **bit10** | ✗→bit10 |

其余正确：`0xffffefff`=bit12、`0xfff8ffe7`=bit3/4/16/17/18、`0xffff7fff`=bit15、`0xfffffffe`=bit0、`0xff7fffff`=bit23。

### 3.5 T20-15 遗留⑤：§4.1 映射表非 CSV 地址区分 + 实值补齐

**T20-15 §4.1 报告表问题**：混合了 22 号 CSV 实际行与 T20-14 散文地址，且含占位（「addr2line 取实值」）。

**本步区分 + 补齐**：
- **22 号 CSV 实有 13 有地址行**：`08150ec0`/`08150eea`/`08150f0e`/`08150f11`/`0814fff0`/`08127b53`/`08151dec`/`081dca88`/`081dcb27`/`081dc365`/`081dc3e4`/`081dbf62`/`081d7023`（file/line 已在 T20-15 填实）。
- **非 22 CSV 地址（T20-14 散文）**：`081dc530`/`081dc5d5`/`081d6fb7`/`081d7006`/`081dcd7c`/`081dcf3a`——这些是 T20-14 报告正文地址，**非 22 CSV 行**，不应混入 CSV 映射表。
- **实值补齐**（22 CSV 已正确填实）：`08150ec0`=UnObj.cpp:392、`0814fff0`=**UnFile.h:203**（非 UnObj.cpp）、`08127b53`=UnClass.cpp:929、`08151dec`=UnObj.cpp:2620、`081dcb27`=UnGame.cpp:2353。
- **T20-15 §4.1 表应区分 CSV 行与散文地址**（本步在 24 CSV fixup 行记录；T20-15 报告本步同步更正，见 §3.8）。

### 3.6 T20-15 遗留⑥：「位值整体移位 1」措辞降级

**T20-15 §1.3 称**：主/移位枚举「位值整体移位 1」。

**本步对账降级**：主枚举 bit24=RF_Destroyed/bit25=RF_NeedPostLoad，移位枚举 bit23=RF_Destroyed/bit24=RF_NeedPostLoad/bit25=RF_HasStack——**观察到位值差 1，但「移位 1」是对两套枚举值关系的描述，非证明存在移位机制/编译选项**。「位值整体移位 1」降级为「**两套枚举位值命名不一致（差 1），运行时语义以反汇编为准**」。保留「两套枚举命名不一致」事实，撤回「移位机制」暗示。

### 3.7 T20-15 遗留⑦：22 号 CSV bit24 断链表述更新

**22 号 CSV 行 9**（`binary_native_conditionalpostload_callers`）旧 note 称「bit24 守卫位设置点实扫断链...可能经计算掩码间接置位，未定位」。

**本步更新**：bit24 设置点**已被 T20-15 回收**（CreateExport `0x8178cce or 0x1000200` 经 flags 参数间接置位，传递链 CreateExport→StaticConstructObject→StaticAllocateObject→`[obj+0x1c]`）。**断链表述撤回**，更新为「设置点已定位（CreateExport flags or 0x1000200），T20-15 回收」。

### 3.8 修正汇总（真改文件）

| 文件 | 修正内容 | 行数变化 |
|---|---|---|
| `native/24_NATIVE_FNAME_CALLSITES.csv` | 新增，21 数据行 + 1 表头 | +22 |
| `native/NATIVE_FNAME_REPORT.md` | 新增（本文件） | +本文件行数 |
| `native/NATIVE_ENGINE_SERIALIZE_REPORT.md` | T20-15 §1.1/§1.3/§2.4/§4.1 七项更正（两表归属/CountBytes/枚举数/and 位/映射表/移位措辞/22 CSV 断链） | ±若干行内容替换 |
| `native/22_NATIVE_POSTLOAD_CALLSITES.csv` | 行 9 note bit24 断链表述更新（已回收） | ±1 行内容替换（行数不变，仍 24 数据行） |

**diff 必须真的包含被修正文件**：本步 diff 含 4 文件（2 新增 + 2 修正）。**行数变化同步对账**：22 CSV 仍 24 数据行（note 内容替换）；T20-15 报告行数变化见 diff stat；24 CSV 新增 22 行。

---

## 4. 未决收尾（任务 4）

### 4.1 GUR 逐条（FName 相关，按 06 CSV 关联列）

06 CSV T20-16 关联 **GUR-016**（唯一 FName 关联 GUR）。

| GUR | 定义（04 CSV） | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-016** | 预销毁事件名（FName index 0x13d）是什么？ | **静态关闭**：index 0x13d = **"EndState"**（硬编码名表静态解码 `0x08460c84` + `addr2line 0x81f0b0f`=UObject::eventEndState 双重佐证）；并更正 T20-06：Destroyed 经 ENGINE_Destroyed 动态 FName（非 0x13d），DestroyActor 派发 3 事件（EndState/Destroyed/LostChild）。 | 无（名称已静态判定；运行时各事件实际派发对象/结果仍须运行时，但 GUR-016 仅问名称，已闭）。 |

**本步静态关闭**：GUR-016（index 0x13d 名称 = EndState）。
**仍须运行时**（非 GUR-016 范围，附带说明）：DestroyActor 三事件（EndState/Destroyed/LostChild）运行时实际派发对象/顺序/结果；ENGINE_Destroyed/ENGINE_LostChild 动态 FName 的运行时 index 值。

### 4.2 与 T20-17 / T20-19 的边界

- **T20-17（NPC/AI 抽样）**：本步坐实 FName 表结构/哈希/比较/FindFunctionChecked 解析链。T20-17 的 `AAIController::execWaitToSeeEnemy` 等 exec 方法经 `UFunction::Bind` 分发（T20-12 已坐实），其**方法名解析**依赖 FName 表（本步结论可复用）；但 AI **方法语义**（行为逻辑）本步未涉及。**本步留的前置**：无（T20-17 不依赖 FName 进一步深挖；FName 机制已闭合）。
- **T20-19（GameInfo/Mutator）**：本步坐实 `UPackageMap::SerializeName`（名字整数索引）/`FNameEntry operator<<`（字符串）/包 export-import 表读取。T20-19 的 GameInfo/Mutator 动态类加载涉及包加载（`ULinkerLoad::CreateExport/CreateImport`）与名字解析（本步 FName 机制）。**本步留的前置**：包 export/import 表的**实际数据读取路径**（本步坐实 CountBytes 非表读取，但表数据的 archive Serialize 读取点未逐指令展开——T20-19 若需包内类名字解析，须展开 `ULinkerLoad::CreateImport 0x08178620` / `VerifyImport 0x08177870` 内名字读取）。
- **本步不留的前置**：FName 表结构/哈希/比较/index 0x13d 名称/FindFunctionChecked 解析链/序列化编码已闭合，T20-17/T20-19 可直接复用。

---

## 5. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 21（分项和 6+3+3+2+7） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 9 有地址 / 9 唯一 / 0 重复 / 12 无地址 | ✅ |
| file/line 填实或说明 | 不许全空/假填 | 9 有地址行 DWARF 填实；12 无地址行 note 说明 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 21 = 21 | ✅ |
| FNameEntry 结构 | DWARF+反汇编 | §1.1（Index@0/Flags@4/HashNext@8/Name@12 wchar[64]，byte_size=140） | ✅ |
| 全局名字表 | 数组/哈希桶地址+容量+初始化点 | §1.2（Names@0x862e56c/NameHash 4096 桶@0x862e580/StaticInit 289 硬编码名） | ✅ |
| index 0x13d 名称 | 静态解码或断链+过程 | §1.3（**"EndState"**，硬编码名表解码+addr2line 佐证；T20-06"Destroyed"更正） | ✅ |
| 销毁事件对应复核 | T20-06 复核 | §1.4（3 事件 EndState/Destroyed/LostChild；T20-06 双重错误更正） | ✅ |
| FName 比较/哈希 | operator==/appStricmp 抽样 | §1.5（Index 整数相等；FName ctor appStricmp@0x814f871 抽样） | ✅ |
| FindFunctionChecked 解析链 | FName→UFunction | §1.6（FindObjectField→Cast<UFunction>；Names.Data[索引]→FNameEntry.Name） | ✅ |
| 序列化衔接 | SerializeName/operator<< | §2（SerializeName 整数索引；operator<< 字符串；两路径分工） | ✅ |
| 附带修正真改 | diff 含被改文件 | §3（T20-15 七项更正；4 文件） | ✅ |
| ULinker 两表归属 | 更正 | §3.1（[ebp+0x7c]=ImportMap.Count 非 export；T20-15 互换更正） | ✅ |
| CountBytes 三处 | 改判 | §3.2（[vptr+0x18]=CountBytes 字节计数非表读取） | ✅ |
| §1.1 枚举数对齐 | 20/24、8/9 | §3.3（or 24 补 4×0x1、and 9 补 1×0xfffffffe） | ✅ |
| 三处 and 位标注 | 更正 | §3.4（0xffffffbf=bit6、0xffffffef=bit4、0xfffffbff=bit10） | ✅ |
| §4.1 映射表 | 区分+补齐 | §3.5（CSV 行 vs 散文地址区分；实值补齐） | ✅ |
| 移位 1 措辞 | 降级对账 | §3.6（降级为"命名不一致差 1"，撤回移位机制暗示） | ✅ |
| 22 CSV 断链表述 | 更新 | §3.7（bit24 设置点已回收，断链撤回） | ✅ |
| GUR-016 | 关闭/剩余清单 | §4.1（**静态关闭**：index 0x13d=EndState） | ✅ |
| T20-17/T20-19 边界 | 指出前置 | §4.2 | ✅ |
| 运行时未写成已验证 | 是 | 动态 FName index/事件派发结果/`.usa` 均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 6. 运行时边界（必须写明，不得省略）

1. **运行时实际派发结果未验证**：DestroyActor 三事件（EndState/Destroyed/LostChild）运行时实际派发对象/顺序/结果未验证。
2. **动态 FName index 未验证**：ENGINE_Destroyed/ENGINE_LostChild 的 FName index 在 UEngine::Init/包加载时动态分配，**运行时值静态不可定**；`.usa` 未碰。
3. **包 export/import 表实际数据读取路径未逐指令展开**：本步坐实 CountBytes 非表读取，但表数据的 archive Serialize 读取点（`ULinkerLoad::CreateImport/VerifyImport` 内）未展开（留 T20-19）。
4. **DWARF 枚举最终权威来源未验证**：主/移位两套 EObjectFlags 枚举哪套是编译时实际使用头文件，未验证（T20-15 边界维持）。
5. **FName 硬编码名表 289 个为 StaticInit 实扫计数**；包动态加载名（index 稀疏缺失 813 个）未逐一解码。
6. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 7. 结论

1. **index 0x13d 名称 = "EndState"**（硬编码名表静态解码 `0x08460c84` + `addr2line 0x81f0b0f`=UObject::eventEndState 双重佐证）；**T20-06「Destroyed」假设错误**。
2. **DestroyActor 派发 3 事件**：EndState（FName 0x13d 硬编码）/ Destroyed（ENGINE_Destroyed 动态 FName）/ LostChild（ENGINE_LostChild 动态 FName）；T20-06 双重错误更正。
3. **FNameEntry**（byte_size=140：Index@0/Flags@4/HashNext@8/Name@12 wchar[64]）；**FName = int 索引**（byte_size=4 单成员 Index@0），比较 = 整数相等。
4. **全局名字表**：Names@0x862e56c（TArray<FNameEntry*>）/ NameHash 4096 桶@0x862e580 / GCRCTable@0x85abe00；StaticInit 289 硬编码名（index 0..1101 稀疏）。
5. **FindFunctionChecked 解析链**：FName(索引)→Names.Data[索引]→FNameEntry.Name；UFunction 查找经 FindObjectField 按索引比较。
6. **序列化**：SerializeName 整数索引（SerializeInt）；FNameEntry operator<< 字符串（export 表）；两路径分工。
7. **附带修正（T20-15 七项）**：两表归属互换更正 / CountBytes 三处改判 / 枚举数对齐（or 24、and 9）/ 三处 and 位更正 / §4.1 映射表区分补齐 / 移位措辞降级 / 22 CSV 断链更新。
8. **GUR-016 静态关闭**（index 0x13d=EndState）。
9. **T20-17/T20-19 前置**：T20-17 无前置（FName 机制闭合）；T20-19 前置=包 export/import 表实际数据读取路径（CreateImport/VerifyImport 内名字读取，本步未展开）。

---

**提交信息：** `Add T20-16 FName table / index 0x13d: index 0x13d = "EndState" (hardcoded name table decode + addr2line eventEndState, T20-06 Destroyed assumption disproven), DestroyActor dispatches 3 events (EndState/Destroyed/LostChild), FNameEntry struct (Index@0/Flags@4/HashNext@8/Name@12 wchar[64]), FName = int index, global name table (Names/NameHash 4096 buckets/GCRCTable, StaticInit 289 hardcoded names), FindFunctionChecked resolution chain, serialization (SerializeName int index / FNameEntry operator<< string); fix T20-15 seven items (ULinker table swap, CountBytes reclassify, enum counts, and-bit labels, mapping table, shift wording, 22 CSV broken-link); native/24_NATIVE_FNAME_CALLSITES.csv + native/NATIVE_FNAME_REPORT.md`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
