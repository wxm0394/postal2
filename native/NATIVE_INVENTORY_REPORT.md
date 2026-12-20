# 原生二进制符号盘点与 native 对账报告（第 14 步）

- 分析对象：`game/POSTAL 2/System/postal2-bin`（只读）
- 分支：`rebuild/stp-ucc-trial`（基于 `fc95207f9dd047be4c81a19f6697d27dfb52b77d`）
- 日期：2026-12-17
- 性质：符号盘点、声明对账、未决/子系统三分类映射与优先级清单；本步不深挖单个函数，不运行游戏，不访问 `.usa`。

## 0. 范围、只读声明与工具口径

- **只读声明**：本步未改动 `game/`、`ref/`、`rebuild/` 本体、封存证据、89 条未决权威登记或其他既有交付物；所有新增产出仅位于 `native/`。
- **未执行事项**：未运行游戏/任何二进制；未访问或生成 `.usa`；未做新 UELib 提取、解析器修改、网络测试、动态注入或整 ELF 反汇编 dump；未修改任何未决登记状态。
- **工具**：GNU Binutils 2.40（`nm`、`readelf`、`objdump`，系统已有）与 Python 3.13.5 只读分析脚本。本步未下载任何新工具；本步所需工具均已具备，无缺失工具阻塞。`objdump` 仅在既有研究报告的边界证据引用范围内使用，本步以 `nm`/`readelf` 符号盘点为主。
- **声明源**：`rebuild/<pkg>/Classes/*.uc`（7 个包：BaseFX、Core、Editor、Engine、FPSGame、IpDrv、UWeb），及既有旧口径 JSON `/tmp/opencode/audit_native2.json`、既有未决主表/可行性矩阵、既有静态研究与验收报告。
- **口径区分**：`rebuild/STATIC_AUDIT_REPORT.md §4.2` 的 `375/378` 是“旧 378 条源码声明 对 原版 `.u` 导出表同名函数”的口径（仅 `Core.Locale` 3 条差异）；本步的二进制对账口径是“声明 对 `postal2-bin` 的 `exec` 实现符号表”，两者不可混用。

### 0.1 证据等级定义（本报告与全部 CSV 统一使用）

- **符号表实锤**：直接来自 `nm`/`readelf` 的 ELF 元数据、符号名、地址、类型、大小、注册表符号等可复核事实。
- **反汇编推断**：来自既有静态报告/反汇编观察的分支、字段、callsite、栈槽、行为或注册片段推断；非运行时观测。静态脚本/数据证据在引用既有静态研究时也归入本等级并明确注明来源，不夸大为符号表实锤或运行时事实。
- **未验证**：尚未闭环、需要运行时/存档/授权、属于档案记录类、配对未验证或缺少直接证据的结论。

补充规则：CSV `address` 列为无 `0x` 的 8 位十六进制（与 `nm` 一致）；正文地址写 `0x` 前缀。`04_GUR89_NATIVE_TRIAGE_MAP.csv` 中出现的非 `nm` 符号十六进制地址（如 callsite/指令/栈槽地址 `0x081d3b05`、`0x08302f2c`、`0x081dca8d`、`[ebp-0x48bc]` 等）均来自既有静态报告/寄存器，证据等级为 **反汇编推断**，不是符号表实锤。**符号表无某符号只代表本二进制符号表静态未见，不证明运行时不存在实现。**

## 1. 二进制与符号统计

### 1.1 ELF 基本信息

| 项目 | 值 | 证据等级 |
|---|---|---|
| 路径 | `game/POSTAL 2/System/postal2-bin` | 符号表实锤（只读文件元数据） |
| SHA-256 | `324c3916be1a7f315b830b9c88cac65ef7a326de7012d4b8586f58f17294bb29` | 符号表实锤（哈希复核） |
| 大小 | 54,057,265 bytes | 符号表实锤（file/stat） |
| 格式 | ELF 32-bit LSB executable, Intel 80386, version 1 (GNU/Linux), dynamically linked, interpreter `/lib/ld-linux.so.2`, with debug_info, not stripped | 符号表实锤（file/readelf） |
| Build ID | `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870` | 符号表实锤（readelf -n） |
| 入口点 | `0x081134ed` | 符号表实锤（readelf -h） |
| .text | 地址 `0x0810b0a0`，大小 `0x347bac` | 符号表实锤（readelf -S） |
| .data | 地址 `0x08556460`，大小 `0x0070c8` | 符号表实锤（readelf -S） |
| .bss | 地址 `0x0855d540`，大小 `0x227030` | 符号表实锤（readelf -S） |

### 1.2 `nm` / `readelf` 符号计数

| 统计项 | 数量 | 口径/说明 |
|---|---|---|
| `nm --defined-only` 行数 | 15,118 | 全部定义符号（含各类型） |
| 类型 T | 6,455 | 全局文本符号 |
| 类型 W | 3,372 | 弱符号 |
| 类型 V | 1,519 | 弱对象符号 |
| 类型 b | 1,301 | 局部 BSS 符号 |
| 类型 B | 1,195 | 全局 BSS 符号 |
| 类型 D | 715 | 全局数据符号 |
| 类型 t | 446 | 局部文本符号 |
| 类型 d | 62 | 局部数据符号 |
| 类型 r | 33 | 局部只读数据符号 |
| 类型 u | 15 | GNU unique 符号 |
| 类型 R | 5 | 全局只读数据符号 |
| `nm` 全部行数 | 15,393 | 含未定义/调试类输出行 |
| `nm -D` 行数 | 13,551 | 动态符号视图 |
| `.dynsym` 条目 | 13,552 | FUNC 10,097 = defined 9,826 + undef 271 |
| `.symtab` 条目 | 15,754 | FUNC 10,543 = defined 10,272 + undef 271 |

### 1.3 `execXXX` 实现符号与注册表符号

- **唯一 `Class::execName(FFrame&, void*)` 函数符号**：40 个类共 **587** 个（按 `nm` 定义符号中精确签名匹配），无同名多地址冲突（**符号表实锤**）。
- **`int<Class>exec<Name>` 数据符号**：**586** 个；唯一差异是 `UObject::execUndefined`（`0x08136ff0`，有函数符号、无对应 `int` 数据符号）（**符号表实锤**）。
- **`G*Natives` 符号**：**41** 个 = 全局 `GNatives`（`0x085995c0`，大小 32768 bytes）+ 40 个按类/包的 `G*Natives` 注册表；`GCoreUObjectNatives` 位于 `0x08558900`，大小 3372 bytes = 281×12（**符号表实锤**）。40 个按类注册表合计 612 个 12-byte 槽位（按 `readelf -sW` 的 size/12 计算，均无余数）。
- **`GRegisterNative`**：`0x0813cff0`（**符号表实锤**）。
- **`_GLOBAL__sub_I_GNatives`**：起始 `0x0810f0e0`，下一符号 `_GLOBAL__sub_I_qRandSeed 0x08110fb0`；范围 `0x0810f0e0–0x08110fb0`（**符号表实锤**）。该范围内解析到 **283** 次 `GRegisterNative` 调用；其中 **217** 次可解析为直接立即数 index（index 唯一，范围 0–543），其余 **66** 次未解析为直接 index，**不纳入**本次算子注册交叉核验（**反汇编推断/未验证**；反汇编解析结果来自本步脚本化检查）。

40 个含 `exec` 符号的类及数量（T/W 符号行数为 `nm` 定义符号中该类 `T/t/W/w` 行数；`int` 数据符号列按 `int<Class>exec<Name>` 计数）：

| C++ 类 | T/W 方法符号行数 | exec handler 符号 | int exec 数据符号 |
|---|---|---|---|
| AAIController | 12 | 2 | 2 |
| AActor | 255 | 127 | 127 |
| AController | 56 | 27 | 27 |
| AEmitter | 16 | 1 | 1 |
| AFPSController | 13 | 5 | 5 |
| AFPSGameInfo | 10 | 3 | 3 |
| AFileLog | 10 | 3 | 3 |
| AFluid | 9 | 2 | 2 |
| AFluidSurfaceInfo | 27 | 1 | 1 |
| AGameInfo | 13 | 3 | 3 |
| AGameStats | 8 | 1 | 1 |
| AHUD | 11 | 1 | 1 |
| AInternetLink | 20 | 9 | 9 |
| AKConstraint | 17 | 3 | 3 |
| AKVehicle | 10 | 1 | 1 |
| ALevelInfo | 35 | 22 | 22 |
| AP2Emitter | 10 | 2 | 2 |
| APawn | 93 | 2 | 2 |
| APlayerController | 30 | 12 | 12 |
| AProjector | 26 | 5 | 5 |
| ASceneManager | 26 | 1 | 1 |
| ASubtitleManager | 13 | 1 | 1 |
| ATcpLink | 26 | 9 | 9 |
| AUdpLink | 17 | 5 | 5 |
| AVolume | 12 | 1 | 1 |
| AWarpZoneInfo | 10 | 2 | 2 |
| AWeapon | 9 | 1 | 1 |
| AZoneInfo | 9 | 1 | 1 |
| UCanvas | 32 | 12 | 12 |
| UCommandlet | 10 | 1 | 1 |
| UInteraction | 11 | 4 | 4 |
| UInteractionMaster | 21 | 3 | 3 |
| UMovie | 16 | 8 | 8 |
| UMovieTexture | 14 | 1 | 1 |
| UObject | 485 | 284 | 283 |
| UParticleEmitter | 20 | 1 | 1 |
| UStripEmitter | 15 | 4 | 4 |
| USuperSpriteEmitter | 15 | 5 | 5 |
| UWebRequest | 12 | 5 | 5 |
| UWebResponse | 17 | 6 | 6 |

说明：`UObject` 的 exec handler 为 284、`int` 数据符号为 283，差 1 即 `UObject::execUndefined`（无 `int` 数据符号）；其余 39 类两列一致。全部 587 个 handler 均为**符号表实锤**。

## 2. 490 条准确 native 声明与二进制 `execXXX` 符号对账

### 2.1 口径与解析方法

准确 parser（`/tmp/opencode/native_work/parse_native.py`）先剥离 `//` 与 `/* ... */` 注释，再在 7 个包的 `rebuild/<pkg>/Classes/*.uc` 中扫描带 `native`/`native(N)` 的 `function`、`event`、`operator`、`preoperator`、`postoperator` 声明，排除 `var/struct/class/const/enum/replication/单独 native` 等非函数声明，共得到 **490** 条活跃声明。函数/事件以 `Class::exec<Name>(FFrame&, void*)` 直接匹配 `nm` 定义符号；算子以 UE2 命名约定（`Class::exec<Op>_<ArgTypes>`）映射 handler，并对可解析的 `_GLOBAL__sub_I_GNatives` 注册记录作 slot→handler 交叉核验。

总结果：**490 = 471 FOUND + 19 MISSING**（**符号表实锤/反汇编推断**分项见下）。

| 包 | 声明数 | FOUND | MISSING |
|---|---|---|---|
| BaseFX | 12 | 12 | 0 |
| Core | 180 | 180 | 0 |
| Editor | 14 | 0 | 14 |
| Engine | 244 | 239 | 5 |
| FPSGame | 6 | 6 | 0 |
| IpDrv | 23 | 23 | 0 |
| UWeb | 11 | 11 | 0 |
| 合计 | 490 | 471 | 19 |

| 声明类型 | 总数 | FOUND | MISSING |
|---|---|---|---|
| function | 381 | 362 | 19 |
| event | 4 | 4 | 0 |
| operator | 92 | 92 | 0 |
| preoperator | 9 | 9 | 0 |
| postoperator | 4 | 4 | 0 |
| 合计 | 490 | 471 | 19 |

- 471 条 FOUND = 362 条 function + 4 条 event（直接 `exec` 符号，**符号表实锤**） + 105 条算子（92 operator + 9 preoperator + 4 postoperator；handler 符号/地址为**符号表实锤**，配对证据见 §3）。
- 19 条 MISSING 均为类符号不在 `nm` 符号表中的类：`Editor.BrushBuilder` 13 条、`Editor.MaterialFactory` 1 条、`Engine.ScriptedTexture` 5 条（**符号表实锤**仅针对本二进制符号表；不证明运行时不实现，运行时状态**未验证**）。二进制字符串检索亦未见这三个类名（既有检查）。
- 逐条明细：`native/01_NATIVE_DECL_RECONCILIATION_490.csv`（490 行，含 `decl_id`、包/类/行、kind、name、native_index、cpp_class、exec_symbol_or_handler、address、match_status、match_basis、evidence_level、evidence_note、signature）。

### 2.2 19 条 MISSING 清单

| ID | 包 | 类 | 行 | 类型 | 名称 | native_index | 期望 exec 符号 | 原因 |
|---|---|---|---|---|---|---|---|---|
| NM-01 | Editor | BrushBuilder | 37 | function | BeginBrush | — | execBeginBrush(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-02 | Editor | BrushBuilder | 38 | function | EndBrush | — | execEndBrush(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-03 | Editor | BrushBuilder | 39 | function | GetVertexCount | — | execGetVertexCount(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-04 | Editor | BrushBuilder | 40 | function | GetVertex | — | execGetVertex(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-05 | Editor | BrushBuilder | 41 | function | GetPolyCount | — | execGetPolyCount(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-06 | Editor | BrushBuilder | 42 | function | BadParameters | — | execBadParameters(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-07 | Editor | BrushBuilder | 43 | function | Vertexv | — | execVertexv(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-08 | Editor | BrushBuilder | 44 | function | Vertex3f | — | execVertex3f(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-09 | Editor | BrushBuilder | 45 | function | Poly3i | — | execPoly3i(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-10 | Editor | BrushBuilder | 46 | function | Poly4i | — | execPoly4i(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-11 | Editor | BrushBuilder | 47 | function | PolyBegin | — | execPolyBegin(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-12 | Editor | BrushBuilder | 48 | function | Polyi | — | execPolyi(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-13 | Editor | BrushBuilder | 49 | function | PolyEnd | — | execPolyEnd(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-14 | Editor | MaterialFactory | 11 | function | ConsoleCommand | — | execConsoleCommand(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-15 | Engine | ScriptedTexture | 20 | function | DrawTile | 473 | execDrawTile(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-16 | Engine | ScriptedTexture | 21 | function | DrawText | 472 | execDrawText(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-17 | Engine | ScriptedTexture | 22 | function | DrawColoredText | 474 | execDrawColoredText(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-18 | Engine | ScriptedTexture | 23 | function | ReplaceTexture | 475 | execReplaceTexture(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |
| NM-19 | Engine | ScriptedTexture | 24 | function | TextSize | 476 | execTextSize(FFrame&, void*) | 该包/类在 nm 符号表中无对应类符号 |

边界声明（全部 19 条）：本二进制符号表/字符串静态检索未见对应类与 `exec` 符号（**符号表实锤**），运行时不实现的结论**未验证**；其中 `Editor.BrushBuilder`（13）、`Editor.MaterialFactory`（1）、`Engine.ScriptedTexture`（5）均无类符号/exec 符号。完整 `conclusion_boundary` 见 `native/02_NATIVE_MISSING_19.csv`。

### 2.3 旧 378 条口径对账与桥接

旧口径 `/tmp/opencode/audit_native2.json` 共 **378** 条（旧 parser 的行首匹配结果，含 4 条块注释误收）。桥接结果：

- **374 条**可按 `(pkg, cls, line)` 定位到 490 条准确活跃集合（`BRIDGED_ACTIVE_DECL`）；其中 **355 条 FOUND**、**19 条 active MISSING**（MISSING 清单同 §2.2）。
- **4 条**仅出现在块注释内、非活跃声明（`COMMENT_ONLY_NOT_ACTIVE`）：`Core.Locale` 25/28/31 与 `BaseFX.Fluid` 500；它们在旧口径中计为 `MISSING_COMMENT_ONLY`（其中 `BaseFX.Fluid` 500 的 `ThickLineCylinderCollide` 在 `AFluid` 无 exec 符号，但同名的 `AP2Emitter::execThickLineCylinderCollide 0x0834b120` 存在于另一类，符号表实锤）。
- 旧口径对二进制的合计：**378 = 355 FOUND + 19 active MISSING + 4 comment-only**。
- 490 条准确集合相对旧 378 多出 **116 条** = Core operator 88 + Engine operator 4 + Engine 非行首 function 23 + Core `Object.Rand` 1。
- 旧口径中有 **13 条** preoperator/postoperator 的 `name` 字段被旧 parser 误写为返回类型；桥接表已按准确 `kind`/`name` 对照并在 `note` 标注（旧记录提取缺陷）。

| 包 | 旧口径 378 | 桥接到活跃声明 | 仅注释 | 二进制 FOUND | 二进制 active MISSING |
|---|---|---|---|---|---|
| BaseFX | 13 | 12 | 1 | 12 | 0 |
| Core | 94 | 91 | 3 | 91 | 0 |
| Editor | 14 | 14 | 0 | 0 | 14 |
| Engine | 217 | 217 | 0 | 212 | 5 |
| FPSGame | 6 | 6 | 0 | 6 | 0 |
| IpDrv | 23 | 23 | 0 | 23 | 0 |
| UWeb | 11 | 11 | 0 | 11 | 0 |
| 合计 | 378 | 374 | 4 | 355 | 19 |

口径桥接结论：`STATIC_AUDIT_REPORT §4.2` 的 `375/378`（对原版 `.u` 导出表）与本节的 `355/378 found`（对二进制 `exec` 符号）不是同一口径；前者仅 `Core.Locale` 3 条导出表差异，后者 23 条差异 = 19 条活跃声明在本 ELF 符号表无类/exec 符号 + 4 条块注释误收。旧 378 条逐条桥接明细见 `native/03_LEGACY_378_RECONCILIATION.csv`。

## 3. 算子声明（105 条）与 GNatives 注册交叉核验

- 105 条算子 = UObject operator 88 + preoperator 9 + postoperator 4 + AActor operator 4。全部 105 条的 handler `Class::exec<Op>_<ArgTypes>` 均在 `nm` 定义符号中找到，地址一致（**符号表实锤**）。
- 其中 **100 条** pair 与本次从 `_GLOBAL__sub_I_GNatives` 解析出的直接立即数 index 注册记录交叉核验一致（slot→handler 同一 handler，**0 不一致**），配对证据等级标为**反汇编推断**（`match_basis=operator_naming_convention+gnatives_registration_crosscheck`）。
- 注册解析边界：该函数范围内共 283 次 `GRegisterNative` 调用，217 次解析出直接 index（index 唯一，0–543）；其余 66 次未解析为直接 index，不纳入交叉核验。
- 剩余 **5 条**配对**未验证**（handler 符号/地址=**符号表实锤**，配对仅命名约定，证据等级=**未验证**）：

| ID | 包 | 类 | 行 | 类型 | 算子 | native_index | handler 符号 | 地址 | 证据等级 |
|---|---|---|---|---|---|---|---|---|---|
| ND-139 | Core | Object | 311 | operator | ClockwiseFrom | 无 | UObject::execClockwiseFrom_IntInt(FFrame&, void*) | 0x081358e0 | 未验证 |
| ND-326 | Engine | Actor | 1214 | operator | - | 549 | AActor::execSubtract_ColorColor(FFrame&, void*) | 0x0827d5d0 | 未验证 |
| ND-327 | Engine | Actor | 1215 | operator | * | 550 | AActor::execMultiply_FloatColor(FFrame&, void*) | 0x0827d360 | 未验证 |
| ND-328 | Engine | Actor | 1216 | operator | + | 551 | AActor::execAdd_ColorColor(FFrame&, void*) | 0x0827d4d0 | 未验证 |
| ND-329 | Engine | Actor | 1217 | operator | * | 552 | AActor::execMultiply_ColorFloat(FFrame&, void*) | 0x0827d1f0 | 未验证 |

- 4 条 AActor color 算子的 native index 为 549–552，不在本次已解析的直接 index 注册片段（0–543）范围内；1 条 `UObject.ClockwiseFrom` 无 `native_index`。二者均不因本次片段未命中而断言“未注册”（**未验证**）。

## 4. 89 条未决登记三分类映射

### 4.1 分类规则与计数

| 规则 | 输入条件 | triage_bucket | 条数 | 说明 |
|---|---|---|---|---|
| R1 | 可行性 C4/C5/C6/C7 | 必须运行时（非静态/需外部输入） | 17 | C4 运行时观测 12 + C5 存档文件访问 3 + C6 授权范围边界 1 + C7 外部环境/渲染器 1；证据等级均为未验证 |
| R2 | 可行性 C3/C8（档案/对账类） | 已有部分证据（档案类，非机制结论/记录类） | 20 | C3 7 + C8 13；每行字面写入「非机制结论/记录类」，不冒充技术机制证据；证据等级未验证 |
| R3 | 可行性 C1 / PCE-WS-02 目标 / runtime_required=PARTIAL | 已有部分证据（技术类） | 21 | C1 8 + PCE-WS-02 11 + PARTIAL 2；证据等级反汇编推断（引用既有静态研究，未运行时证实） |
| R4 | 可行性 C2 且无 C1/PCE 覆盖、非 PARTIAL | 原生层静态能答 | 31 | 证据等级未验证（本步仅盘点优先级，未深挖机制）；按分析面细分 subtype 11/13/7 |

**三分类总计：89 = 原生层静态能答 31 + 必须运行时 17 + 已有部分证据 41。**

| triage_bucket | triage_subtype | 条数 | GUR ID |
|---|---|---|---|
| 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 11 | GUR-001, GUR-003, GUR-011, GUR-016, GUR-018, GUR-024, GUR-030, GUR-046, GUR-065, GUR-067, GUR-068 |
| 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 13 | GUR-005, GUR-021, GUR-035, GUR-037, GUR-038, GUR-039, GUR-041, GUR-042, GUR-044, GUR-045, GUR-051, GUR-052, GUR-063 |
| 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 7 | GUR-006, GUR-007, GUR-008, GUR-026, GUR-047, GUR-050, GUR-087 |
| 必须运行时 | 外部环境/渲染器(C7) | 1 | GUR-069 |
| 必须运行时 | 存档文件访问(C5) | 3 | GUR-002, GUR-013, GUR-084 |
| 必须运行时 | 授权范围边界(C6) | 1 | GUR-078 |
| 必须运行时 | 运行时观测(C4) | 12 | GUR-004, GUR-012, GUR-031, GUR-032, GUR-048, GUR-049, GUR-058, GUR-059, GUR-060, GUR-071, GUR-079, GUR-085 |
| 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 11 | GUR-019, GUR-022, GUR-025, GUR-029, GUR-036, GUR-056, GUR-057, GUR-061, GUR-062, GUR-066, GUR-086 |
| 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 13 | GUR-014, GUR-015, GUR-028, GUR-053, GUR-054, GUR-055, GUR-070, GUR-077, GUR-080, GUR-081, GUR-082, GUR-088, GUR-089 |
| 已有部分证据 | 既有状态 PARTIAL（静态+运行时边界） | 2 | GUR-027, GUR-043 |
| 已有部分证据 | 既有静态证据（C1 定向重读） | 8 | GUR-009, GUR-010, GUR-017, GUR-020, GUR-023, GUR-033, GUR-034, GUR-040 |
| 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 7 | GUR-064, GUR-072, GUR-073, GUR-074, GUR-075, GUR-076, GUR-083 |

### 4.2 分析面细分与其他口径说明

- 31 条“原生层静态能答”（均为 C2 新静态分析）按 subtype 细分分析面：**原生二进制/ELF-DWARF 11 条**、**纯静态脚本/数据包（非 native 二进制）13 条**、**脚本+原生混合 7 条**（见上表）。这意味着“原生层静态能答”是广义静态可答桶，不等于每条都必须通过二进制反汇编；纯脚本/数据包项可由既有静态脚本静态推进。
- 11 条 PCE-WS-02 既有静态研究中，6 条完整确认（`GUR-019,022,029,036,056,057`）、5 条部分证据（`GUR-025,061,062,066,086`）；14/14 token 映射已由既有 PCE-WS-02 确认，但运行时行为未确认。
- 20 条档案类（C3 7 + C8 13）在 `triage_subtype` 与 `evidence_basis` 中均明确含字面 **`非机制结论/记录类`**，evidence_level=`未验证`，不得当作技术机制证据引用。
- 2 条 `runtime_required=NO` 但归入“必须运行时”桶：`GUR-078`（C6 授权范围边界）与 `GUR-069`（C7 外部环境/渲染器）。该桶的实际含义是“不能仅靠原生二进制静态闭环，需要运行时/存档授权/外部环境/范围授权”。
- `GUR-061` 的完整已知未决与静态结论边界见 §6 专节；在本表中它归入“已有部分证据 / PCE-WS-02 既有静态研究”，权威登记仍为 `OPEN_BLOCKED_BY_NATIVE` / `PRESERVED`（未改）。
- `04_GUR89_NATIVE_TRIAGE_MAP.csv` 保留原 `current_status`、`disposition`、`runtime_required`、`feasibility_category`、`source_locator` 等字段，并新增分类字段、证据等级、锚点证据等级与下一步边界。凡出现非 `nm` 符号地址的行均在 `evidence_basis` 尾部标明为反汇编推断、非符号表地址。

### 4.3 89 条逐条映射表

下表列出全部 89 条的 ID、机制、可行性类别、runtime_required、bucket、subtype 与证据等级；逐条 `precise_question`、`classification_rule`、`existing_evidence_ref`、`evidence_basis`、`native_anchor`、`anchor_evidence_level`、`next_step_boundary` 等完整内容见 `native/04_GUR89_NATIVE_TRIAGE_MAP.csv`。

| GUR | mechanism | feasibility | runtime_required | triage_bucket | triage_subtype | evidence_level | anchor_evidence_level |
|---|---|---|---|---|---|---|---|
| GUR-001 | SAVEGAME_SERIALIZATION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-002 | AUTHORIZATION_BOUNDARY | C5_SAVE_FILE_ACCESS | YES | 必须运行时 | 存档文件访问(C5) | 未验证 | 未验证 |
| GUR-003 | OBJECT_IDENTITY | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-004 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-005 | PLAYER_STATE_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-006 | PLAYER_STATE_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 符号表实锤 |
| GUR-007 | INVENTORY_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 符号表实锤 |
| GUR-008 | INVENTORY_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 符号表实锤 |
| GUR-009 | SAVEGAME_SERIALIZATION | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 符号表实锤 |
| GUR-010 | SAVEGAME_SERIALIZATION | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 符号表实锤 |
| GUR-011 | MAP_LOAD | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-012 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-013 | AUTHORIZATION_BOUNDARY | C5_SAVE_FILE_ACCESS | YES | 必须运行时 | 存档文件访问(C5) | 未验证 | 未验证 |
| GUR-014 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-015 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-016 | ACTOR_DESTRUCTION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-017 | ACTOR_DESTRUCTION | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 符号表实锤 |
| GUR-018 | ACTOR_DESTRUCTION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-019 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-020 | PRI_GRI_LIFECYCLE | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 未验证 |
| GUR-021 | ACTOR_DESTRUCTION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-022 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-023 | ACTOR_DESTRUCTION | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 符号表实锤 |
| GUR-024 | ACTOR_DESTRUCTION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-025 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-026 | ACTOR_DESTRUCTION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 符号表实锤 |
| GUR-027 | PRI_GRI_LIFECYCLE | C2_NEW_STATIC_ANALYSIS | PARTIAL | 已有部分证据 | 既有状态 PARTIAL（静态+运行时边界） | 反汇编推断 | 未验证 |
| GUR-028 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-029 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-030 | TRAVEL_DISPATCH | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-031 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-032 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-033 | TRAVEL_DISPATCH | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 符号表实锤 |
| GUR-034 | INVENTORY_PERSISTENCE | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 符号表实锤 |
| GUR-035 | DAY_TRANSITION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 未验证 |
| GUR-036 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-037 | INVENTORY_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-038 | INVENTORY_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 未验证 |
| GUR-039 | MAP_LOAD | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-040 | DAY_TRANSITION | C1_STATIC_EXISTING_EVIDENCE | NO | 已有部分证据 | 既有静态证据（C1 定向重读） | 反汇编推断 | 未验证 |
| GUR-041 | OBJECT_IDENTITY | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-042 | DAY_TRANSITION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 未验证 |
| GUR-043 | PLAYER_STATE_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | PARTIAL | 已有部分证据 | 既有状态 PARTIAL（静态+运行时边界） | 反汇编推断 | 符号表实锤 |
| GUR-044 | TRIGGERS_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 未验证 |
| GUR-045 | DAY_TRANSITION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 未验证 |
| GUR-046 | OBJECT_IDENTITY | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-047 | SAVEGAME_SERIALIZATION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 符号表实锤 |
| GUR-048 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-049 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-050 | SAVEGAME_SERIALIZATION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 符号表实锤 |
| GUR-051 | PLAYER_STATE_PERSISTENCE | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-052 | ECONOMY_CONSERVATION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 符号表实锤 |
| GUR-053 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-054 | MANIFEST_INTEGRITY | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-055 | TRIGGERS_PERSISTENCE | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-056 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-057 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-058 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-059 | TRAVEL_DISPATCH | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-060 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-061 | MAP_LOAD | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-062 | MAP_LOAD | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 反汇编推断 |
| GUR-063 | DAY_TRANSITION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（纯静态脚本/数据包，非 native 二进制） | 未验证 | 未验证 |
| GUR-064 | TRIGGERS_PERSISTENCE | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-065 | ENUM_SEMANTICS | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 未验证 |
| GUR-066 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-067 | OBJECT_IDENTITY | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-068 | TRAVEL_DISPATCH | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（原生二进制/ELF-DWARF） | 未验证 | 符号表实锤 |
| GUR-069 | ENVIRONMENT_RENDERING | C7_EXTERNAL_ENVIRONMENT | NO | 必须运行时 | 外部环境/渲染器(C7) | 未验证 | 未验证 |
| GUR-070 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-071 | MAP_LOAD | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-072 | HISTORICAL_RECORD | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-073 | PHASE2_TRACEABILITY | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-074 | PHASE2_TRACEABILITY | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-075 | PHASE2_TRACEABILITY | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-076 | PHASE2_TRACEABILITY | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-077 | PHASE2_TRACEABILITY | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-078 | AUTHORIZATION_BOUNDARY | C6_SCOPE_AUTHORIZATION | NO | 必须运行时 | 授权范围边界(C6) | 未验证 | 未验证 |
| GUR-079 | RUNTIME_VERIFICATION | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 未验证 |
| GUR-080 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-081 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-082 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-083 | VALIDATION_SCHEMA | C3_DOCUMENTATION_RECONCILIATION | NO | 已有部分证据 | 记录/文档对账（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-084 | AUTHORIZATION_BOUNDARY | C5_SAVE_FILE_ACCESS | YES | 必须运行时 | 存档文件访问(C5) | 未验证 | 未验证 |
| GUR-085 | RUNTIME_LOAD_ORDER | C4_RUNTIME_OBSERVATION | YES | 必须运行时 | 运行时观测(C4) | 未验证 | 符号表实锤 |
| GUR-086 | HELPER_MAPPING | C2_NEW_STATIC_ANALYSIS | NO | 已有部分证据 | PCE-WS-02 既有静态研究（部分/完整映射） | 反汇编推断 | 符号表实锤 |
| GUR-087 | CONSERVATION | C2_NEW_STATIC_ANALYSIS | NO | 原生层静态能答 | C2 新静态分析（脚本+原生混合） | 未验证 | 未验证 |
| GUR-088 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |
| GUR-089 | HISTORICAL_RECORD | C8_RETAINED_NO_ACTION | NO | 已有部分证据 | 已更正/保留无动作（档案类；非机制结论/记录类） | 未验证 | 未验证 |

## 5. 14 子系统 native 三分类映射

**计数：14 = 原生层静态能答 8 + 必须运行时 1 + 已有部分证据 5。** 原 `01_FINAL_SUBSYSTEM_REGISTRY.csv` 的登记字段在映射表中保留（仅新增分类/证据/下一步列，并保留原 `research_status`、`evidence_coverage`、`unresolved_reference` 等）。

- **原生层静态能答（8）**：CORE_ENGINE, ACTOR_LIFECYCLE, GAMEINFO_MUTATOR, PLAYER_CONTROLLER, PAWN, NPC_AI, ERRAND_DAY, ECONOMY
- **必须运行时（1）**：SAVE_LOAD
- **已有部分证据（5）**：PRI_GRI, WEAPONS_COMBAT, WORLD_LEVEL, INVENTORY, LEVEL_TRAVEL

| 子系统 | 名称 | triage_bucket | triage_subtype | anchor_evidence_level | native_anchor_symbols（地址均核对 nm） | rationale |
|---|---|---|---|---|---|---|
| CORE_ENGINE | Core Engine | 原生层静态能答 | C2 新静态分析（原生二进制） | 符号表实锤 | GNatives 0x085995c0; GRegisterNative 0x0813cff0; _GLOBAL__sub_I_GNatives 0x0810f0e0; GCoreUObjectNatives 0x08558900 (3372 bytes); 40×G*Natives | nm/readelf 已确认全局 GNatives 数组、GRegisterNative、_GLOBAL__sub_I_GNatives 及 40 个按类 G*Natives 注册表，587 个 exec handler 符号（符号表实锤）；注册/分发表可静态重建，无需运行时。 |
| ACTOR_LIFECYCLE | Actor Lifecycle | 原生层静态能答 | C2 新静态分析（原生二进制） | 符号表实锤 | AActor::Destroy 0x0818c2b0; ULevel::DestroyActor 0x081f0900; AActor::execDestroy 0x0827a0e0; ULevel::CleanupDestroyed 0x081eb610; AActor::execSpawn 0x08281090; ULevel::SpawnActor 0x081f20a0 | 销毁/生成路径函数符号均存在（AActor::Destroy/execDestroy、ULevel::DestroyActor/CleanupDestroyed、execSpawn/SpawnActor）；分支条件与 dispatch 时序可静态重建；GUR-025 已有 PCE-WS-02 部分证据，但子系统未决主项仍可由反汇编推进；实际运行时序未验证。 |
| GAMEINFO_MUTATOR | GameInfo and Mutator | 原生层静态能答 | C2 新静态分析（原生/脚本） | 符号表实锤 | AMutator::StaticClass 0x081debc0; AMutator::InternalConstructor 0x081c6240; AGameInfo::execDeleteSave 0x0827d0b0; AGameInfo::eventInitGame 0x081e0720 | AMutator/AGameInfo 类符号存在但 native exec 方法很少（AMutator 7 methods/0 exec; AGameInfo 13/3），subclass 行为主要在已提取静态脚本；可由静态脚本+native 符号追踪，无需运行时。 |
| PLAYER_CONTROLLER | PlayerController | 原生层静态能答 | C2 新静态分析（静态脚本+原生符号） | 符号表实锤 | APlayerController::execClientTravel 0x0827e5c0; APlayerController::PostScriptDestroyed 0x081bec00; APlayerController::Tick 0x081fc4a0; APawn::execSetTwistLook 0x082324d0; APawn::execReachedDestination 0x0822c680 | PreBeginPlay 为脚本 event（Actor.uc:1230 / Controller.uc:378），binary 中无同名 native 符号（符号表未见）；其 receiver 语义可在已提取脚本与引擎调用点静态核对；APlayerController 相关 native symbol 已定位。 |
| PAWN | Pawn | 原生层静态能答 | C2 新静态分析（脚本+原生符号） | 符号表实锤 | AActor::execDestroy 0x0827a0e0; AActor::execSetOwner 0x082799f0; AInventory::StaticClass 0x081a3940; APickup::StaticClass 0x081df140; APawn::StaticClass 0x081a3760 | 死亡掉落/销毁库存主要表现为脚本流程，native 侧可锚定 AActor::execDestroy/execSetOwner 与 AInventory/APickup 类符号；可静态追踪掉落 vs Destroy 分支；运行时结果未验证。 |
| PRI_GRI | PRI and GRI | 已有部分证据 | 既有静态研究/前提已更正 | 符号表实锤 | APlayerReplicationInfo 9 methods/0 exec; AGameReplicationInfo 8 methods/0 exec; APlayerReplicationInfo::StaticClass 0x081a3980; AGameReplicationInfo::StaticClass 0x081a39c0 | 未决 premise 已被纠正为 false；残余问题为 RemovePRI 其他 caller (GUR-020 C1 既有静态证据) 与 cleanup runtime-complete (GUR-027 PARTIAL)。native 类多为字段/网络方法，无直接 exec 清理 handler。 |
| NPC_AI | NPC and AI | 原生层静态能答 | C2 新静态分析（原生二进制，需优先级裁剪） | 符号表实锤 | AAIController::execWaitToSeeEnemy 0x081bbc70; AAIController::execPollWaitToSeeEnemy 0x081b8e10; AController::execFindBestInventoryPath 0x081be440 | ELF 未剥离且 AAIController (12 methods/2 exec) 与 AController (56/27) 符号存在（符号表实锤）；抽取源码中缺失的 native bodies 可由反汇编静态恢复；191 项范围大，需按优先级裁剪。 |
| WEAPONS_COMBAT | Weapons and Combat | 已有部分证据 | PCE/既有静态部分覆盖 | 符号表实锤 | AWeapon::execGetAssistedAimTarget 0x08281dc0; GNatives 0x085995c0; 105 operator handlers (UObject 101/AActor 4) 已对账 | PCE-WS-02 已映射 14 个 helper token family（6 目标完整确认），PCE-WS-03 已确认武器/拾取调用点（P2Weapon.GiveTo/P2PowerupInv.PickupFunction 等）；但 9631 项与通用 helper token 空间仍开放，属已有部分证据。 |
| WORLD_LEVEL | World and Level | 已有部分证据 | 既有静态研究部分覆盖 | 符号表实锤 | UGameEngine::LoadMap 0x081d6b60; UGameEngine::Browse 0x081d31a0; ULevel::SpawnPlayActor 0x081f2c20; FURL::IsLocalInternal 0x082ed7a0 | 已有 45 条 travel 记录与 GUR-061 静态研究的本地旅行分支结论（Tick→Browse→LoadMap；两处 LoadMap callsite）；但目的地映射与 45 条记录尚未与已确认路径统一，剩余可静态对账。 |
| ERRAND_DAY | Errand and Day | 原生层静态能答 | C2 新静态分析（静态脚本/数据） | 未验证 | 无直接 native 符号（静态脚本/包数据） | Day 写入/转换逻辑主要为静态脚本与数据（GameState/P2GameInfoSingle），无已知专用 native 符号；可静态扩展覆盖已检查子集外的写点，运行时联合顺序另属 GUR-042/063 边界。 |
| INVENTORY | Inventory | 已有部分证据 | PCE-WS-03/GUR-061 既有静态部分证据 | 符号表实锤 | AActor::execSetOwner 0x082799f0; AActor::execDestroy 0x0827a0e0; ExportTravel 0x081d6860; AInventory 8 methods/0 exec; APickup 9/0 | PCE-WS-03 已确认所有权模型、14 个转移调用点、bTakePlayerInventory 极性与 GameState 载体；跨层指针同一性/守恒不可静态证明（NOT_VERIFIABLE），570 类覆盖不完全，属已有部分证据。 |
| ECONOMY | Economy | 原生层静态能答 | C2 新静态分析（静态脚本+序列化符号） | 符号表实锤 | UObject::SavePackage 0x0815c020; UObject::Serialize 0x08153250; UGameEngine::SaveGame 0x081d6420 | 经济状态/序列化路径可静态追踪（脚本 GameState/MoneyInv + UObject 序列化符号）；HUD 实际显示与 .usa 保存内容需运行时/存档权限（GUR-002/013/084/052），但子系统未决主项首先可由静态推进。 |
| SAVE_LOAD | Save and Load | 必须运行时 | 存档文件访问(C5)/运行时会话 | 符号表实锤 | UGameEngine::SaveGame 0x081d6420; UObject::SavePackage 0x0815c020; UObject::LoadPackage 0x0815b130; ULinkerLoad::IndexToObject 0x081786f0 | 存档文件存在性、内容、兼容性与 PostLoadGame 运行结果均需授权的 .usa 检查/运行时加载测试（GUR-002/004/013/084）；静态可做序列化器映射但不能独立闭环“format uninspected”。 |
| LEVEL_TRAVEL | Level Travel | 已有部分证据 | GUR-061/PCE-WS-03 既有静态部分证据 | 符号表实锤 | UGameEngine::LoadMap 0x081d6b60; UGameEngine::Browse 0x081d31a0; ExportTravel 0x081d6860; ULevel::SpawnPlayActor 0x081f2c20 | GUR-061 静态研究与 PCE-WS-03 已确认本地旅行分支（IsLocalInternal→LoadMap）、脚本 TravelInv+GameState 载体、bTravel/ExportTravel/SpawnPlayActor；跨层状态存活/指针同一性/守恒未证，属已有部分证据。 |

14 个子系统的 `related_gur_ids`、`next_step` 与完整锚点见 `native/05_SUBSYSTEM14_NATIVE_TRIAGE_MAP.csv`。其中：

- `CORE_ENGINE`、`ACTOR_LIFECYCLE`、`GAMEINFO_MUTATOR`、`PLAYER_CONTROLLER`、`PAWN`、`NPC_AI`、`ERRAND_DAY`、`ECONOMY` 归“原生层静态能答”，各自分析面由 subtype 标明（原生二进制/脚本+原生/静态脚本+序列化符号等）；证据等级：地址/符号为符号表实锤，机制尚未深挖（未验证）。
- `SAVE_LOAD` 归“必须运行时”：存档格式未检查，需 `C5` 授权 `.usa` 只读检查与运行时加载测试；其锚点符号地址仍为符号表实锤，但无法静态闭环“format uninspected”。
- `PRI_GRI`、`WEAPONS_COMBAT`、`WORLD_LEVEL`、`INVENTORY`、`LEVEL_TRAVEL` 归“已有部分证据”：引用既有静态研究/更正结论（反汇编推断），残余运行时/守恒/指针同一性边界保持未验证。

## 6. GUR-061 专节（已知未决与证据边界）

### 6.1 权威登记与总体状态

- **GUR-061 权威登记未改**：`current_status=OPEN_BLOCKED_BY_NATIVE`，`disposition=PRESERVED`，`notes=Not reconstructed`（89 条主表原样保留，本步未修改登记）。
- 既有静态研究完成度：**`MECHANISM_PARTIAL`**；Q1b 子问题 **`CONFIRMED (static)`**（正式验收包 `analysis/post_closure/independent_acceptance/GUR-061-Q1B/`）；运行时行为未被确认。
- 三分类映射行：`triage_bucket=已有部分证据`；`triage_subtype=PCE-WS-02 既有静态研究（部分/完整映射）`；`evidence_level=反汇编推断`；`anchor_evidence_level=符号表实锤`（锚点符号地址均为 nm 地址；callsite/栈槽地址另标反汇编推断）。该行同时显式标注 `__NFUN_272__` ELF 注册/实际地址未验证（`NOT_VERIFIABLE`）。

### 6.2 已知未决问题

GUR-061 原问题：**“Where is `UPendingLevel` constructed/populated, and how is inventory transferred natively?”** 权威登记将两问保留为未决：
1. **UPendingLevel 构造/填充**的完整调用方/工厂/字段 writer 路径（`MECHANISM_PARTIAL`，未升级）。
2. **库存原生转移机制**：未定位到独立 native inventory-transfer helper（范围受限负结果）；跨层指针同一性/库存守恒不可静态证明。

### 6.3 既有静态结论（逐条标注证据等级）

| 结论 | 证据等级 | 边界/来源 |
|---|---|---|
| 本地旅行经 `IsLocalInternal()` → `LoadMap` 分支；`?load=` 走存档加载 `LoadMap` 分支；两者均不构造 `UNetPendingLevel`，也不写 `[Engine+0x118]`（GPendingLevel） | 反汇编推断（既有静态报告/独立验收 `CONFIRMED (static)`；非运行时观测） | `UGameEngine::Browse 0x081d31a0`、`UGameEngine::LoadMap 0x081d6b60` 为符号表实锤；callsite `0x081d3d3c`/`0x081d387b` 为反汇编推断；GUR-061 静态研究报告 §1–2、Q1B 验收包 |
| 仅非本地内部 URL 且 `GIsClient != 0` 才在 `Browse` 内进入 pending 分支：调用 `UNetPendingLevel::UNetPendingLevel`（ctor `0x0830c8b0`）并存入 `GPendingLevel`；调用点 `0x081d3b05`，写入点 `0x081d3b0d` | 反汇编推断（函数地址为符号表实锤） | GUR-061 静态研究报告 §1.2、§2；callsite/写入点为反汇编指令地址 |
| 仅有两个 pending-level 构造点：① `Browse` → `UNetPendingLevel` 构造；② `UDemoPlayPendingLevel::UDemoPlayPendingLevel`（`0x08302f10`）→ 基类 `UPendingLevel::UPendingLevel`（`0x0830bf90`，xref `0x08302f2c`）为 demo 路径 | 反汇编推断（构造函数地址为符号表实锤） | `0x08302f2c` 为反汇编 callsite 地址；GUR-061 报告 §1.2；PCE-WS-02 §5.8 |
| `UPendingLevel` 字段 `Success`/`SentJoin`/`LonePlayer`/`FilesNeeded`/`Error`：`Success`/`SentJoin`/`FilesNeeded` 由网络 pending 回调写入（`UNetPendingLevel::SendJoin` `0x0830bc70` 置 `SentJoin`；`UNetPendingLevel::NotifyReceivedText` `0x0830cb70` 置 `Success` 并递增 `FilesNeeded`；`UNetPendingLevel::NotifyReceivedFile` `0x0830c580` 递减 `FilesNeeded`）；`LonePlayer` 仅见初始化为 0、`Error` 仅见 ctor 零初始化，均未定位到额外 writer；本地旅行路径未定位到上述 writer | 反汇编推断（函数地址为符号表实锤） | GUR-061 报告 §1.3–1.4；字段偏移/指令地址来自既有静态报告（反汇编推断）；`LonePlayer` 仅有初始化 0、未见 writer |
| 库存转移由脚本层 `TravelInv` 打包 + `GameState` 载体承担：`TheGameState` 作为 Inventory 项经 `AddInventory` 放入 `Player.Pawn` inventory 链，到达后 `PostTravel` 用 `FindInventoryType(GameStateClass)` 取回；`bTakePlayerInventory` 极性与 14 个转移调用点已由 PCE-WS-03 记录（调用点均为 UnrealScript VM 函数，无原生 ELF 符号/地址） | 反汇编推断（静态脚本证据，未运行时证实） | GUR-061 报告 §3.3；PCE-WS-03 报告 §2/§4/§7；不构成跨层指针恒等或守恒证明 |
| native 侧已确认的旅行支持仅限：`bTravel` 标志、`ExportTravel(FOutputDevice&, AActor*)`（`0x081d6860`）文本属性导出、`ULevel::SpawnPlayActor`（`0x081f2c20`）accepted-actor 列表与 `TravelPreAccept`/`TravelPostAccept` 回调派发 | 反汇编推断（函数地址为符号表实锤） | GUR-061 报告 §3.1–3.2；`ExportTravel` 是文本导出而非二进制序列化，不是 native inventory-transfer helper；`SpawnPlayActor` 不是库存序列化器 |
| 在已审查范围内未定位到独立 native inventory-transfer helper（审查范围：`ExportTravel`、`SpawnPlayActor`、`Tick`/`Browse` 旅行入口） | 未验证（范围受限阴性发现 `NO_HELPER_LOCATED_WITHIN_REVIEWED_SCOPE`；非全 ELF 不存在证明） | GUR-061 报告 §3、§5（Q2a）；全 ELF 搜索超出本次只读范围 |
| 跨层指针同一性：没有 Inventory 实例被证明在层级旅行中保持相同指针；`GameState` 也是按类查找恢复而非原指针恢复 | 未验证（`NOT_VERIFIABLE`） | GUR-061 报告 §4；PCE-WS-03 §2 |
| 库存/金钱/弹药守恒：无全局守恒不变式证据；单次调用点成功不等于全局守恒 | 未验证（`NOT_VERIFIABLE`） | GUR-061 报告 §4；PCE-WS-03 §2 |
| `__NFUN_272__`：源码语义 `SetOwner` = `CONFIRMED`（`Actor.uc:809 native(272)`）；v5100 token 对应 = `PARTIALLY_CONFIRMED`；ELF 注册/实际地址 = `NOT_VERIFIABLE` | 未验证（token↔ELF 注册链未在本次静态审计中独立确认） | PCE-WS-03 报告 §6、OWN-010；本步未做新注册链深挖；列为 Top20 T20-09 |
| 关联 `GUR-062`（LoadMap PostLoadGame guard）：非零 guard 启用全员 `PostLoadGame` 扫描；guard 栈槽 `[ebp-0x48bc]`（加载 `0x081dca8d`、测试 `0x081dca9e`）语义已解析，但精确 local 名 `NOT_VERIFIABLE`（`bLoadedSavedGame` 与 `MapParent` 重叠 DWARF location） | 反汇编推断（`UGameEngine::LoadMap 0x081d6b60` 地址为符号表实锤；栈槽/callsite 为反汇编推断；local 名未验证） | PCE-WS-02 §5.9；GUR-062 权威登记仍 `OPEN_BLOCKED_BY_DATA` / `PRESERVED`，本步未改 |

**GUR-061 判定边界**：以上静态结论不升级 `MECHANISM_PARTIAL`；不将指针同一性/守恒/`__NFUN_272__` ELF 注册或范围受限阴性发现写成事实；不修改权威登记。完整原报告与验收包保持只读：`analysis/post_closure/gur_061_static_research/GUR-061_READONLY_STATIC_RESEARCH.md`、`analysis/post_closure/native_helper_mapping/PCE-WS-02/PCE_WS02_NATIVE_HELPER_MAPPING_REPORT.md`、`analysis/post_closure/native_inventory_transfer/PCE-WS-03/PCE_WS03_NATIVE_INVENTORY_TRANSFER_REPORT.md`、`analysis/post_closure/independent_acceptance/GUR-061-Q1B/GUR_061_Q1B_FORMAL_ACCEPTANCE.md`。

## 7. 前 20 个待深挖目标（Top 20）

完整机器可读表见 `native/06_TOP20_DEEP_DIVE_TARGETS.csv`。排名依据：解锁 GUR/子系统数量、既有静态证据强度、范围单一性与深挖成本。所有地址均已对照 `nm` 定义符号核验（**符号表实锤**）；机制结论尚待深挖的条目已标 **未验证**。

### 1. T20-01 本地旅行分支与 ?load= 地图解析
- **符号与地址**：UGameEngine::LoadMap 0x081d6b60; UGameEngine::Browse 0x081d31a0; FURL::IsLocalInternal 0x082ed7a0; FURL::IsInternal 0x082ed720
- **关联未决/子系统**：GUR：GUR-011; GUR-030; GUR-061; GUR-062; GUR-071；子系统：LEVEL_TRAVEL; WORLD_LEVEL; CORE_ENGINE
- **深挖问题**：LoadMap 两个 callsite（?load= 与 IsLocalInternal）的守卫与 URL→package 解析；Browse 内 pending 分支条件；PostLoadGame guard 语义收尾。
- **预期产出**：静态分支图 + callsite xref 表 + URL/package 解析路径 + 守卫条件注释；运行时 per-session 选择仍归 GUR-071 运行时。
- **当前证据等级**：符号表实锤（地址）；反汇编推断（既有 GUR-061 分支结论）
- **优先级理由**：解锁 travel/map load 相关 5+ GUR 与多个子系统；既有静态证据强，深挖边际成本低。

### 2. T20-02 UPendingLevel / UNetPendingLevel / UDemoPlayPendingLevel 构造与填充收尾
- **符号与地址**：UPendingLevel::UPendingLevel 0x0830bf90; UNetPendingLevel::UNetPendingLevel 0x0830c8b0; UDemoPlayPendingLevel::UDemoPlayPendingLevel 0x08302f10; UNetPendingLevel::InternalConstructor 0x0830df30; UNetPendingLevel::Tick 0x0830bde0; UNetPendingLevel::NotifyReceivedText 0x0830cb70; UNetPendingLevel::NotifyReceivedFile 0x0830c580; UNetPendingLevel::SendJoin 0x0830bc70
- **关联未决/子系统**：GUR：GUR-061; GUR-062；子系统：CORE_ENGINE; LEVEL_TRAVEL
- **深挖问题**：UPendingLevel/UNetPendingLevel 构造点、vtable/字段初始化、GPendingLevel 写入与字段 writer 是否穷尽。
- **预期产出**：构造/population 证据表（xcheck 既有 GUR-061 静态报告）+ 仅两处构造点与网络回调 writer 结论；指针身份/守恒边界保持在 GUR-061 未验证区。
- **当前证据等级**：反汇编推断（既有 GUR-061/PCE-WS-02/03 部分结论）；符号表实锤（地址）
- **优先级理由**：直接服务 GUR-061 关键未决；但已有部分结论，深挖应聚焦边界收尾而非重复宽泛 CFG。

### 3. T20-03 UObject 保存序列化链（SavePackage/Serialize/ExportProperties）
- **符号与地址**：UObject::SavePackage 0x0815c020; UObject::Serialize 0x08153250; UObject::ExportProperties 0x081575c0; UGameEngine::SaveGame 0x081d6420
- **关联未决/子系统**：GUR：GUR-001; GUR-006; GUR-007; GUR-008; GUR-047; GUR-050; GUR-051; GUR-052；子系统：SAVE_LOAD; INVENTORY; ECONOMY; PLAYER_STATE_PERSISTENCE
- **深挖问题**：每属性序列化路径、bTravel / SaveGame 属性标志处理、GameState/玩家/库存字段写入契约。
- **预期产出**：per-property serializer 调用图 + SaveGame 属性标志/字段路径表 + 与脚本 SaveGame 契约对账；.usa 实际内容仍归 C5 运行时授权。
- **当前证据等级**：符号表实锤（地址）；机制结论未验证
- **优先级理由**：解锁 8 个 GUR（save/load/持久化），静态可产出结构化契约，性价比最高之一。

### 4. T20-04 UObject 加载与对象身份解析（LoadPackage/IndexToObject）
- **符号与地址**：UObject::LoadPackage 0x0815b130; ULinkerLoad::IndexToObject 0x081786f0; ULinkerLoad::CreateExport 0x08178a60; UObject::StaticConstructObject 0x0815a6c0
- **关联未决/子系统**：GUR：GUR-003; GUR-041; GUR-046; GUR-067；子系统：SAVE_LOAD; OBJECT_IDENTITY
- **深挖问题**：IndexToObject 是否只按序列化索引/键匹配，是否存在超越 key match 的指针同一性保持；重复名/重复键行为。
- **预期产出**：IndexToObject/加载对象解析静态分析；明确 identity 保持边界（静态可证部分）；运行时对象身份保持仍未验证。
- **当前证据等级**：符号表实锤（地址）；机制结论未验证
- **优先级理由**：直击 4 个 OBJECT_IDENTITY 未决，且能回收 GUR-061 指针同一性边界的一部分静态判断。

### 5. T20-05 SaveGame 触发/删档与 SaveResult 语义
- **符号与地址**：UGameEngine::SaveGame 0x081d6420; AGameInfo::execDeleteSave 0x0827d0b0; AActor::execConsoleCommand 0x08280840; APlayerController::execConsoleCommand 0x081beca0; UInteraction::execConsoleCommand 0x081e8b00
- **关联未决/子系统**：GUR：GUR-047; GUR-050; GUR-009; GUR-010；子系统：SAVE_LOAD; GAMEINFO_MUTATOR
- **深挖问题**：SaveGame 调用入口与 autosave/day 交互；ConsoleCommand 返回值/Exec 语义（GUR-010 C1 SaveResult）；PreSaveGame 属性交换 (GUR-009)。
- **预期产出**：SaveGame/DeleteSave/ConsoleCommand 静态调用语义说明；关闭 C1 条目；.usa 文件行为仍保持 C5 边界。
- **当前证据等级**：符号表实锤（地址）；机制结论未验证
- **优先级理由**：同时覆盖 2 个 SAVE_LOAD 未决与 2 个 C1 可定向重读项，另有快速关闭价值。

### 6. T20-06 Actor 销毁链（Destroy/DestroyActor/CleanupDestroyed）
- **符号与地址**：AActor::Destroy 0x0818c2b0; ULevel::DestroyActor 0x081f0900; AActor::execDestroy 0x0827a0e0; ULevel::CleanupDestroyed 0x081eb610; AActor::PostScriptDestroyed 0x0817ba40
- **关联未决/子系统**：GUR：GUR-016; GUR-017; GUR-021; GUR-022; GUR-023; GUR-024; GUR-025; GUR-026; GUR-027; GUR-087；子系统：ACTOR_LIFECYCLE; PRI_GRI
- **深挖问题**：Destroy/Destroyed dispatch 触发条件/守卫分支、Pre/PostScriptDestroyed 时序、清理循环与重复销毁防护。
- **预期产出**：完整分支条件与 dispatch 路径表；逐条核对 30 native-lifecycle claims；GUR-025 清理循环边界收尾；运行时实际时序不升级。
- **当前证据等级**：符号表实锤（地址）；反汇编推断（GUR-025 既有部分结论）；运行时序未验证
- **优先级理由**：解锁 ACTOR_LIFECYCLE 大量 GUR；静态二进制符号最完整、分支可读性高。

### 7. T20-07 Spawn 内在桥接（execSpawn→SpawnActor）
- **符号与地址**：AActor::execSpawn 0x08281090; ULevel::SpawnActor 0x081f20a0; GNatives 0x085995c0
- **关联未决/子系统**：GUR：GUR-018; GUR-026; GUR-087；子系统：ACTOR_LIFECYCLE; CORE_ENGINE
- **深挖问题**：Script Spawn intrinsic 的 native index/operand 解码与其到 ULevel::SpawnActor 的桥接及 PostBeginPlay 关系。
- **预期产出**：execSpawn 解码与 SpawnActor 桥接静态说明；native table/操作数映射证据；运行时 spawn 结果未验证。
- **当前证据等级**：符号表实锤（地址）；机制结论未验证
- **优先级理由**：GUR-018 明确待解，symbol 齐备且范围单一。

### 8. T20-08 SpawnPlayActor 接受名单与 Travel 回调派发
- **符号与地址**：ULevel::SpawnPlayActor 0x081f2c20; UGameEngine::LoadMap 0x081d6b60; AActor::eventTravelPreAccept 0x081f3d70; AActor::eventTravelPostAccept 0x081f3d20
- **关联未决/子系统**：GUR：GUR-031; GUR-033; GUR-034; GUR-068；子系统：LEVEL_TRAVEL; WORLD_LEVEL; PLAYER_CONTROLLER
- **深挖问题**：TArray<FAcceptInfo> URL 选项解析、accepted-actor 成员规则与 TravelPreAccept/TravelPostAccept 派发调用图。
- **预期产出**：accepted-list membership 规则与回调派发静态证据；运行时派发顺序仍归 GUR-031 运行时。
- **当前证据等级**：符号表实锤（地址）；反汇编推断（GUR-061 report/PCE-WS-03 局部结论）
- **优先级理由**：解锁 accepted-list 与 travel dispatch 多个未决；已有局部确认可继续。

### 9. T20-09 SetOwner 与 native 272 注册链确认（__NFUN_272__）
- **符号与地址**：AActor::execSetOwner 0x082799f0; AActor::execDestroy 0x0827a0e0; GNatives 0x085995c0
- **关联未决/子系统**：GUR：GUR-061; PCE-WS-03 OWN-010（GUR-061 相关）；子系统：INVENTORY; PAWN; LEVEL_TRAVEL
- **深挖问题**：确认 native(272) 是否注册到 AActor::execSetOwner，补齐 PCE-WS-03 标记 NOT_VERIFIABLE 的 token↔ELF 注册链，并审计 SetOwner 主体。
- **预期产出**：native index 272→execSetOwner 注册证据（或明确无法确认）+ SetOwner 主体语义；不改封存 PCE-WS-03 文件。
- **当前证据等级**：符号表实锤（execSetOwner 存在/地址）；注册对应未验证
- **优先级理由**：一个函数直接关闭 PCE-WS-03 遗留边界，解锁库存所有权 native 链。

### 10. T20-10 ExportTravel 的 bTravel 属性导出边界
- **符号与地址**：ExportTravel(FOutputDevice&, AActor*) 0x081d6860; UGameEngine::Tick 0x081dd270; AActor::Serialize 0x0818bde0
- **关联未决/子系统**：GUR：GUR-043; GUR-061；子系统：INVENTORY; LEVEL_TRAVEL
- **深挖问题**：ExportTravel 是否仅文本导出 bTravel 属性/对象引用；与 AActor::Serialize 的 bTravel 二进制处理是否有交集；Health/Armor 携带路径边界。
- **预期产出**：ExportTravel 完整属性/对象引用导出语义 + bTravel 处理结论；明确静态不可证的跨层状态/指针身份边界。
- **当前证据等级**：符号表实锤（地址）；反汇编推断（PCE-WS-03 已述文本导出结论）
- **优先级理由**：直接关系 GUR-043（Health/Armor 携带）与 GUR-061 Q2；边界清晰。

### 11. T20-11 GNatives/G*Natives 全量注册表与 helper token 映射
- **符号与地址**：_GLOBAL__sub_I_GNatives 0x0810f0e0; GRegisterNative 0x0813cff0; GNatives 0x085995c0; GCoreUObjectNatives 0x08558900 (3372B=281×12); 40×G*Natives 类注册表
- **关联未决/子系统**：GUR：GUR-018; GUR-036; GUR-056; GUR-057; GUR-066; GUR-086；子系统：CORE_ENGINE; WEAPONS_COMBAT; NPC_AI
- **深挖问题**：完整解析 283 次 GRegisterNative 调用与 40 个类注册表（int<Class>exec<Name> + 宽字符串名 + handler），形成 index→handler→script token 全量映射。
- **预期产出**：结构化全量 native 注册表 + `__NFUN_*` token 映射扩展（超出 PCE-WS-02 14-token 边界）；为 WEAPONS_COMBAT 9631 / NPC_AI 191 项提供基础。
- **当前证据等级**：符号表实锤（表/符号存在）；反汇编推断（已解析 100 条算子注册交叉验证、0 不一致）
- **优先级理由**：全项目最高横向解锁价值；纯静态、可重复脚本化产出。

### 12. T20-12 5 条算子声明的注册/配对收尾
- **符号与地址**：AActor::execSubtract_ColorColor 0x0827d5d0; AActor::execMultiply_FloatColor 0x0827d360; AActor::execAdd_ColorColor 0x0827d4d0; AActor::execMultiply_ColorFloat 0x0827d1f0; UObject::execClockwiseFrom_IntInt 0x081358e0
- **关联未决/子系统**：GUR：GUR-066; GUR-086（helper/operator dispatch 一般问题）；子系统：CORE_ENGINE; WEAPONS_COMBAT
- **深挖问题**：4 条 Actor color 算子 (native 549–552) 及无索引的 ClockwiseFrom 的注册/实际派发证明；本次解析片段未命中不等同于未注册。
- **预期产出**：补证 5 条配对（或标注只能按命名约定推断）；使 105 条算子映射全部有明确证据等级。
- **当前证据等级**：符号表实锤（handler 存在/地址）；配对未验证（5 条）
- **优先级理由**：小范围收尾 105 算子对账的最后 5 条不确定项；成本低。

### 13. T20-13 ClientTravel/URL 原生路径与 PlayerController 销毁
- **符号与地址**：APlayerController::execClientTravel 0x0827e5c0; APlayerController::execGetDefaultURL 0x081bee90; APlayerController::execUpdateURL 0x081bf190; APlayerController::execGetEntryLevel 0x081b9e50; APlayerController::PostScriptDestroyed 0x081bec00
- **关联未决/子系统**：GUR：GUR-059; GUR-017; GUR-023; GUR-027；子系统：PLAYER_CONTROLLER; LEVEL_TRAVEL
- **深挖问题**：ClientTravel URL 构造/传播、GetDefaultURL/GetEntryLevel 映射与远程客户端交付机制；PostScriptDestroyed 在 PC 生命周期的位置。
- **预期产出**：静态 URL/ClientTravel 路径与 PC 清理调用点；远程客户端交付 (GUR-059) 需运行时/网络测试，不升级。
- **当前证据等级**：符号表实锤（地址）；机制结论未验证
- **优先级理由**：覆盖 PLAYER_CONTROLLER 与远程 travel；静态可缩小 GUR-059 范围。

### 14. T20-14 PostLoad/PostLoadGame 链与运行时时序边界
- **符号与地址**：UObject::PostLoad 0x0814fff0; AActor::PostLoad 0x0818c970; ULevel::PostLoad 0x081f5e90; UGameEngine::LoadMap 0x081d6b60
- **关联未决/子系统**：GUR：GUR-004; GUR-032; GUR-058; GUR-071; GUR-085；子系统：SAVE_LOAD; ACTOR_LIFECYCLE; LEVEL_TRAVEL
- **深挖问题**：静态梳理 PostLoad 调用点/条件与 LoadMap guard；区分哪些顺序关系可由静态确定、哪些必须运行时观测（PostLoadGame vs PostTravel/TravelPostAccept）。
- **预期产出**：静态调用图 + 运行时实验设计输入（明确不可静态断言项）；不将运行时顺序升级为已证。
- **当前证据等级**：符号表实锤（地址）；运行时序未验证
- **优先级理由**：5 个 runtime-only GUR 的静态边界整理，帮助避免无效静态深挖并指导后续运行时授权。

### 15. T20-15 引擎级序列化（UEngine/UGameEngine::Serialize）
- **符号与地址**：UEngine::Serialize 0x081c1800; UGameEngine::Serialize 0x081d19d0; UObject::Serialize 0x08153250; UGameEngine::SaveGame 0x081d6420
- **关联未决/子系统**：GUR：GUR-001; GUR-047; GUR-051；子系统：SAVE_LOAD; CORE_ENGINE
- **深挖问题**：引擎与游戏引擎层序列化字段/顺序，是否包含 GameState/玩家/库存状态，或仅配置/URL/视口状态。
- **预期产出**：引擎序列化字段与调用链静态清单，明确与脚本 SaveGame 的分工；.usa 内容仍需运行时授权。
- **当前证据等级**：符号表实锤（地址）；机制结论未验证
- **优先级理由**：补全 save serialization contract；与 T20-03 互补。

### 16. T20-16 FName 表与 index 0x13d 恢复
- **符号与地址**：FName::StaticInit 0x0814c4b0; FName::FName 0x0814f780; FName::Names 0x0862e56c; FName::NameHash 0x0862e580
- **关联未决/子系统**：GUR：GUR-016；子系统：ACTOR_LIFECYCLE
- **深挖问题**：FName 表布局与 index 0x13d 对应名称，确认销毁前事件名。
- **预期产出**：index 0x13d→名称映射（或说明索引空间/动态表限制）；单一 GUR 关闭。
- **当前证据等级**：符号表实锤（符号地址）；映射未验证
- **优先级理由**：范围小、目标明确，可关闭 GUR-016 并服务销毁事件理解。

### 17. T20-17 NPC/AI native bodies 抽样恢复（AAIController/AController）
- **符号与地址**：AAIController::execWaitToSeeEnemy 0x081bbc70; AAIController::execPollWaitToSeeEnemy 0x081b8e10; AController::execFindBestInventoryPath 0x081be440
- **关联未决/子系统**：GUR：子系统 NPC_AI 191 unresolved；关联 helper GUR-066/GUR-086；子系统：NPC_AI
- **深挖问题**：抽取源码缺失的 AI/Controller native bodies 可用反汇编恢复的程度与代表性方法语义。
- **预期产出**：有界样本（3–5 个 exec 方法）反汇编语义 + 191 项分类（native 可答/脚本静态/需运行时）；不尝试一次全解 191 项。
- **当前证据等级**：符号表实锤（符号地址）；方法语义未验证
- **优先级理由**：NPC_AI 是 14 子系统中规模最大的未决域之一，先做高价值抽样。

### 18. T20-18 Weapons/Combat 的 helper token 扩展映射
- **符号与地址**：AWeapon::execGetAssistedAimTarget 0x08281dc0; GNatives 0x085995c0; 105 operator handlers 清单（见 01 CSV）
- **关联未决/子系统**：GUR：GUR-036; GUR-056; GUR-057; GUR-061; GUR-066; GUR-086；子系统：WEAPONS_COMBAT; CORE_ENGINE
- **深挖问题**：在 14-token family 之外扩展武器/战斗相关 `__NFUN_*` token 与 exec handler 对应，优先高频 placeholder。
- **预期产出**：WEAPONS_COMBAT token→handler 映射扩充 + 9631 未决项分类口径；依赖 T20-11 注册表全量结果。
- **当前证据等级**：符号表实锤（符号地址）；反汇编推断（PCE-WS-02 14-token 映射）；其余未验证
- **优先级理由**：WEAPONS_COMBAT 有 9631 unresolved，横向收益大但依赖注册表全量映射。

### 19. T20-19 GameInfo/Mutator 子类行为静态追踪
- **符号与地址**：AMutator::StaticClass 0x081debc0; AMutator::InternalConstructor 0x081c6240; AGameInfo::eventInitGame 0x081e0720; AGameInfo::execDeleteSave 0x0827d0b0
- **关联未决/子系统**：GUR：GUR-045（weekend mode 相关）; GUR-050（autosave/day 交互）；子系统：GAMEINFO_MUTATOR; DAY_TRANSITION
- **深挖问题**：Mutator 子类 hook/初始化是否 native 或脚本驱动；AWPGameInfo/TWPGameInfo weekend mode 对 day/errand/travel 的影响。
- **预期产出**：静态类/脚本 hook 清单 + weekend mode 差异表；运行时模式选择与回调执行未验证。
- **当前证据等级**：符号表实锤（类/方法存在）；行为未验证
- **优先级理由**：覆盖 GAMEINFO_MUTATOR 子系统未决，但 native 方法少、以静态脚本为主，收益低于前序目标。

### 20. T20-20 Pawn 死亡掉落/销毁库存链（脚本+native 锚点）
- **符号与地址**：AActor::execDestroy 0x0827a0e0; AActor::execSetOwner 0x082799f0; AInventory::StaticClass 0x081a3940; APickup::StaticClass 0x081df140; APawn::StaticClass 0x081a3760
- **关联未决/子系统**：GUR：GUR-026; GUR-061; GUR-087；子系统：PAWN; INVENTORY; ACTOR_LIFECYCLE
- **深挖问题**：Pawn 死亡时库存掉落 vs 销毁的判定路径与所有权/链表变化；哪些调用点 native、哪些为脚本。
- **预期产出**：死亡→掉落/销毁静态分支图 + SetOwner/链表更新说明；跨层/运行时库存守恒与指针身份保持未验证。
- **当前证据等级**：符号表实锤（类/函数地址）；脚本机制部分未验证
- **优先级理由**：覆盖 PAWN 子系统“Death drops/destroys inventory”未决，但以脚本为主、直接 native 锚点有限，排末位。

## 8. 交付物、验证与限制

### 8.1 交付物清单

| 文件 | 内容 | 数据行数 |
|---|---|---|
| `native/NATIVE_INVENTORY_REPORT.md` | 本报告 | — |
| `native/01_NATIVE_DECL_RECONCILIATION_490.csv` | 490 条准确 native 声明逐条对账（含 exec handler/地址、状态、证据等级、备注） | 490 |
| `native/02_NATIVE_MISSING_19.csv` | 19 条符号表 MISSING 清单与边界 | 19 |
| `native/03_LEGACY_378_RECONCILIATION.csv` | 旧 378 条声明到 490 准确集合的桥接与二进制对账（含注释误收/旧 name 缺陷标注） | 378 |
| `native/04_GUR89_NATIVE_TRIAGE_MAP.csv` | 89 条未决登记三分类映射（含 GUR-061 专节边界、C2 分析面 subtype、档案类字面「非机制结论/记录类」、锚点证据等级） | 89 |
| `native/05_SUBSYSTEM14_NATIVE_TRIAGE_MAP.csv` | 14 个子系统三分类映射与锚点/下一步 | 14 |
| `native/06_TOP20_DEEP_DIVE_TARGETS.csv` | 前 20 个待深挖目标（符号地址、关联 GUR、问题、预期产出、证据等级） | 20 |
| `native/07_SUMMARY_COUNTS.csv` | 关键统计计数与口径汇总 | 61 |

### 8.2 自动校验结果

- 490 对账：`FOUND 471 + MISSING 19 = 490`；按类型 `function 381 = 362+19`、`event 4`、`operator 92`、`preoperator 9`、`postoperator 4`；按包 BaseFX 12 / Core 180 / Editor 0 found+14 missing / Engine 239+5 / FPSGame 6 / IpDrv 23 / UWeb 11。
- 旧 378 对账：`355 FOUND + 19 active MISSING + 4 comment-only = 378`；桥接 `374 active + 4 comment-only`；`490 = 374 + 116`。
- 算子：`105 = 100 注册交叉核验(pairing 反汇编推断) + 5 未验证`；`0` 不一致；5 条未验证 = 4 条 Actor color (index 549–552) + 1 条 ClockwiseFrom 无 index。
- 89 GUR：`31（C2 分析面 11/13/7） + 17（C4 12/C5 3/C6 1/C7 1） + 41（C1 8 + PCE-WS-02 11 + PARTIAL 2 + 档案类 20） = 89`；20 条档案类均含字面 `非机制结论/记录类`。
- 14 子系统：`8 + 1 + 5 = 14`；每个子系统一行，原登记字段保留；`anchor_evidence_level` = 符号表实锤 13 + 未验证 1（`ERRAND_DAY` 无直接 native 符号）。
- 证据等级分布：`01` = 符号表实锤 385（366 found 直接 exec + 19 missing 符号表缺失）/ 反汇编推断 100 / 未验证 5；`04` evidence_level = 未验证 68 / 反汇编推断 21，anchor_evidence_level = 符号表实锤 51 / 未验证 37 / 反汇编推断 1（`GUR-062` 栈槽）；`06` 每行均含当前证据等级。
- 地址核验：`01` 中 471 条 FOUND 的 handler 地址与 `nm` 定义符号一致；`04`/`05`/`06` 中所有作为符号锚点的地址均匹配 `nm` 定义符号地址；仅 `04` 中明确标注的 callsite/栈槽地址为非 `nm` 地址（证据等级反汇编推断）。

### 8.3 限制与未闭环项

- 本步为只读静态清单/优先级，不深挖单函数；所有“原生层静态能答”仅表示静态路径可推进，机制结论仍为**未验证**（除既有的部分静态研究结论外）。
- 未运行游戏、未访问 `.usa`、未做运行时/网络测试：存档格式、运行时分支选择、实际调用时序、跨层指针同一性/守恒等保持**未验证**。
- `nm` 符号表未见 19 条声明的类/exec 符号，不证明运行时/其他构建不实现；`GRegisterNative` 283 次调用中 66 次未解析为直接 index，105 条算子中 5 条配对未验证；未宣称全 ELF 不存在 native inventory-transfer helper（仅范围受限阴性发现）。
- 20 条档案类（C3/C8）为**非机制结论/记录类**，不是技术机制证据；37 条 GUR 行无直接 native 符号锚点（anchor_evidence_level=未验证），其静态脚本/数据面已按 subtype 标明。
- 本步未下载/缺失工具；未修改 `game/`、`ref/`、`rebuild/` 本体、封存证据或权威登记；新增仅 `native/` 交付物。

