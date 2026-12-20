# native/NATIVE_REGISTRY_REPORT.md

**项目：** POSTAL 2 v5100 反编译 / 原生层静态研究  
**步骤：** 第 15 步（基于第 14 步分支 `rebuild/stp-ucc-trial`，父提交 `ff058f24`）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`，SHA-256 `324c3916be1a7f315b830b9c88cac65ef7a326de7012d4b8586f58f17294bb29`，只读）  
**产出：** `native/NATIVE_REGISTRY_REPORT.md` + `native/08_NATIVE_REGISTRY_MAP.csv`  
**证据等级约定：** 符号表实锤（nm/readelf 地址与符号）/ 反汇编推断（调用点/覆盖语义，非符号表地址）/ 未验证。  
**只读声明：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；所有新增产出仅位于 `native/`。

---

## 1. 执行概要

第 15 步对 `postal2-bin` 进行了全量原生注册表解析：

- 解析全部 **41 个 `G*Natives` 表**（全局 `GNatives` + 40 个按类表），共 **612 个 12-byte 槽位**（572 已填充 + 40 尾部零哨兵）。
- 扫描全 ELF `.text`，定位全部 **586 个 `GRegisterNative(0x0813cff0)` 调用点**，分布在 15 个初始化函数。
- 解析 **308 个非 -1 index 注册**（全部唯一，无重复），范围 0–3971；区分 **278 个 `-1` no-op 调用**。
- 与 587 个 exec handler 符号、490 个准确声明 三方对账：471 FOUND / 19 MISSING。
- 逐条判定 19 MISSING 与 5 条未验证算子（Actor color 549–552、ClockwiseFrom）在注册表中的登记情况。
- 重新核查 `__NFUN_272__` / native 272 (`AActor::execSetOwner`)，**ELF 注册链现已确认**（index 272 → `0x082799f0`）。
- 产出映射 CSV `native/08_NATIVE_REGISTRY_MAP.csv`（586 行，每个 handler 唯一，含 index/handler 地址/类.函数/证据等级）。
- 列出 89 未决条目与 Top20 解锁清单，特别 T20-11（本步）、T20-09、T20-12、T20-07、T20-18。

> **口径更正（与第 14 步区别）：** 第 14 步“283 次 GRegisterNative 调用、217 个 index（0–543）”仅为 `_GLOBAL__sub_I_GNatives` 单一函数的局部口径。第 15 步全 ELF 实为 **586 次调用、308 个非 -1 index（0–3971）**，报告中均采用全量口径，不再沿用旧总数。

---

## 2. GRegisterNative 调用全景（任务 1）

### 2.1 函数 `GRegisterNative` 语义（反汇编推断，地址 0x0813cff0）

```
0x0813cff0 <GRegisterNative(int, const member-function-pointer&)>:
  813cff0: mov  edx, ds:0x85a15c4      ; Initialized flag
  813cff6: mov  ecx, [esp+0x4]          ; arg1 = native index
  813cffa: test edx,edx
  813cffc: jne  0x0813d027              ; 已初始化则跳过全局数组清零
  813cffe: mov  ds:0x85a15c4, 1
  813d008: mov  eax, 0x085995c0         ; GNatives 基址
  813d010: mov  [eax], 0x08136ff0       ; 写入 execUndefined
  813d016: add  eax, 8
  813d019: mov  [eax-0x4], 0            ; adj=0
  813d020: cmp  eax, 0x085a15c0         ; 结束边界
  813d025: jne  0x0813d010
  813d027: cmp  ecx, 0xffffffff         ; index == -1 ?
  813d02a: je   0x0813d051              ; -1 直接返回（no-op）
  813d02c: cmp  ecx, 0x1000             ; index <= 0x1000 (4096) ?
  813d032: jbe  0x0813d054
  813d034: mov  ds:0x85995b8, ecx       ; 记录最大 index（>0x1000 路径）
  813d03a: mov  eax, [esp+0x8]          ; arg2 = member-function pointer 对象
  813d03e: mov  edx, [eax+0x4]          ; handler 高 4 字节（代码地址）
  813d041: mov  eax, [eax]              ; handler 低 4 字节（调整值，恒 0）
  813d043: mov  [ecx*8+0x085995c4], edx ; GNatives[index].handler = handler
  813d04a: mov  [ecx*8+0x085995c0], eax ; GNatives[index].adj = 0
  813d051: xor  eax,eax; ret
  813d054: cmp  [ecx*8+0x085995c0], 0x08136ff0  ; 空槽检查（仍是 execUndefined？）
  813d05f: jne  0x0813d034              ; 非默认槽则覆盖写入
  813d061: mov  eax, [ecx*8+0x085995c4]
  813d068: test eax,eax
  813d06a: je   0x0813d03a              ; adj==0 则继续写入
  813d06c: jmp  0x0813d034
```

关键语义：
- 首次调用时将全局 `GNatives`（4096 项 × 8 字节，bss `0x085995c0`–`0x085a15c0`）全部初始化为 `execUndefined 0x08136ff0` / adj 0。
- `index == -1`（0xffffffff）直接返回，不写入（no-op，共 278 次）。
- `index <= 0x1000` 时检查空槽（当前值仍是 `execUndefined`），若非默认则覆盖写入；`index > 0x1000` 直接写入 `GNatives[index*8]`。
- `arg2` 指向 `.data` 中的 8 字节 member-function-pointer 对象（handler 代码地址 + adj=0），如 `0x0855a88c -> 0x082799f0`。

**初始化标志：** `0x085a15c4`；**最大 index 记录：** `0x085995b8`。

### 2.2 调用点分布（15 个初始化函数）

| 初始化函数 | 总调用 | 非 -1 index | -1 noop | index 范围（非 -1） |
|---|---:|---:|---:|---|
| `_GLOBAL__sub_I_GNatives` | 283 | 217 | 66 | 0–543 |
| `_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE` | 218 | 70 | 148 | 233–3971 |
| `_GLOBAL__sub_I__ZN7UCanvas8DrawTileEP9UMaterialfffffffff6FPlaneS2_` | 12 | 9 | 3 | 464–483 |
| `_GLOBAL__sub_I__ZN13UCheatManager18PrivateStaticClassE` | 5 | 5 | 0 | 501–528 |
| `_GLOBAL__sub_I__ZN6AMover15physMovingBrushEf` | 3 | 3 | 0 | 302–385 |
| `_GLOBAL__sub_I_GFPSGamePackage` | 6 | 2 | 4 | 0x4fb, 0x4fd (1275, 1277) |
| `_GLOBAL__sub_I__ZN13UCheatManager18PrivateStaticClassE` | 5 | 5 | 0 | 0x1f5–0x210 |
| `_GLOBAL__sub_I__ZN6AMover15physMovingBrushEf` | 3 | 3 | 0 | 0x12e, 0x180, 0x181 |
| `_GLOBAL__sub_I__ZN14AFPSController18PrivateStaticClassE` | 2 | 2 | 0 | 0x4fc, 0x4fe (1276, 1278) |
| 其余 6 个函数（全 -1） | 51 | 0 | 51 | — |
| **总计** | **586** | **308** | **278** | **0–3971** |

> 其余 6 个全 -1 函数：`_GLOBAL__sub_I_GIpDrvPackage` (23)、`_GLOBAL__sub_I_WebRootRealPath` (11)、`_GLOBAL__sub_I__ZN6UMovie18PrivateStaticClassE` (8)、`_GLOBAL__sub_I_GBaseFXUSuperSpriteEmitterNatives` (5)、`_GLOBAL__sub_I__ZN13UStripEmitter10InitializeEi` (4)、`_GLOBAL__sub_I__ZN10AP2Emitter24ThickLineCylinderCollideE7FVectorS0_ffS0_ff` (4)、`_GLOBAL__sub_I__ZN17AFluidSurfaceInfo18PrivateStaticClassE` (1)、`_GLOBAL__sub_I__ZN7UObject15GObjInitializedE` (1)。

### 2.3 Index 统计

| 指标 | 数值 |
|---|---|
| 非 -1 注册调用数 | 308 |
| 唯一 index 数 | 308（无重复） |
| 重复 index 数 | 0 |
| index 最小值 | 0 |
| index 最大值 | 3971 (0xF83) |
| GNatives 容量 | 4096 项（0–4095） |
| 已填充 GNatives 项 | 308 |
| GNatives 空槽 | 3788 |
| 空洞（0–3971 内未命中 index） | 3664（35 个连续区间） |
| 未被引用尾段（3972–4095） | 124 项 |

**空洞区间（0–3971，共 35 段）：**
`[3,4] [12,12] [21,21] [24,24] [43,43] [48,49] [53,53] [58,63] [70,95] [197,202] [204,209] [228,228] [238,241] [253,253] [257,257] [265,265] [268,271] [273,274] [285,286] [292,293] [295,295] [322,383] [386,463] [471,479] [481,482] [484,499] [504,507] [513,513] [515,516] [519,519] [535,535] [537,538] [541,542] [553,1274] [1279,3968]`

**已占用连续区间（43 段）：** `0–2`、`5–11`、`13–20`、`22–23`、`25–42`、`44–47`、`50–52`、`54–57`、`64–69`、`96–196`、`203,203`、`210–227`、`229–237`、`242–252`、`254–256`、`258–264`、`266–267`、`272`、`275–284`、`287–291`、`294`、`296–321`、`384–385`、`464–470`、`480`、`483`、`500–503`、`508–512`、`514`、`517–518`、`520–534`、`536`、`539–540`、`543–552`、`1275–1278`、`3969–3971`。

> 索引空间极度稀疏：308 个注册分散于 0–3971，其中 553–1274 与 1279–3968 两大区间完全为空。`ScriptedTexture` 声明的 index 472–476 落在空洞 `[471,479]`，故未注册（见 §6 MISSING NM-15…NM-19）。

---

## 3. 41 个 G*Natives 按类表解析（任务 1）

| 表名 | VA | Size | 槽位 | 已填充 | 哨兵 | 唯一类 |
|---|---|---|---:|---:|---:|---|
| `GNatives` | `0x085995c0` | 32768 | 4096 | 308（由 GRegisterNative 写入） | 0 | —（全局索引分发表） |
| `GCoreUObjectNatives` | `0x08558900` | 3372 | 281 | 280 | 1 | UObject |
| `GEngineAActorNatives` | `0x08559f20` | 1500 | 125 | 124 | 1 | AActor |
| `GEngineAControllerNatives` | … | 288 | 24 | 23 | 1 | AController |
| `GEngineAPlayerControllerNatives` | … | 156 | 13 | 12 | 1 | APlayerController |
| `GEngineAAIControllerNatives` | … | 24 | 2 | 1 | 1 | AAIController |
| `GEngineUCanvasNatives` | … | 156 | 13 | 12 | 1 | UCanvas |
| `GEngineUInteractionNatives` | … | 60 | 5 | 4 | 1 | UInteraction |
| `GEngineUInteractionMasterNatives` | … | 48 | 4 | 3 | 1 | UInteractionMaster |
| `GEngineUMovieNatives` | … | 108 | 9 | 8 | 1 | UMovie |
| `GEngineUMovieTextureNatives` | … | 24 | 2 | 1 | 1 | UMovieTexture |
| `GEngineAEmitterNatives` | … | 24 | 2 | 1 | 1 | AEmitter |
| `GEngineAPawnNatives` | … | 36 | 3 | 2 | 1 | APawn |
| `GEngineAProjectorNatives` | … | 72 | 6 | 5 | 1 | AProjector |
| `GEngineASceneManagerNatives` | … | 24 | 2 | 1 | 1 | ASceneManager |
| `GEngineUParticleEmitterNatives` | … | 24 | 2 | 1 | 1 | UParticleEmitter |
| `GBaseFXAP2EmitterNatives` | … | 36 | 3 | 2 | 1 | AP2Emitter |
| `GBaseFXAFluidNatives` | … | 36 | 3 | 2 | 1 | AFluid |
| `GBaseFXUStripEmitterNatives` | … | 60 | 5 | 4 | 1 | UStripEmitter |
| `GBaseFXUSuperSpriteEmitterNatives` | … | 60 | 5 | 4 | 1 | USuperSpriteEmitter |
| `GFPSGameAFPSControllerNatives` | … | 48 | 4 | 3 | 1 | AFPSController |
| `GFPSGameAFPSGameInfoNatives` | … | 48 | 4 | 3 | 1 | AFPSGameInfo |
| `GIpDrvATcpLinkNatives` | … | 120 | 10 | 9 | 1 | ATcpLink |
| `GIpDrvAInternetLinkNatives` | … | 120 | 10 | 9 | 1 | AInternetLink |
| `GIpDrvAUdpLinkNatives` | … | 72 | 6 | 5 | 1 | AUdpLink |
| `GUWebUWebRequestNatives` | … | 72 | 6 | 5 | 1 | UWebRequest |
| `GUWebUWebResponseNatives` | … | 84 | 7 | 6 | 1 | UWebResponse |
| `GEngineAFileLogNatives` | … | 48 | 4 | 3 | 1 | AFileLog |
| `GEngineAGameStatsNatives` | … | 24 | 2 | 1 | 1 | AGameStats |
| `GEngineAKConstraintNatives` | … | 48 | 4 | 3 | 1 | AKConstraint |
| `GEngineAKVehicleNatives` | … | 24 | 2 | 1 | 1 | AKVehicle |
| `GEngineAWeaponNatives` | … | 24 | 2 | 1 | 1 | AWeapon |
| `GEngineALevelInfoNatives` | … | 276 | 23 | 22 | 1 | ALevelInfo |
| `GEngineAGameInfoNatives` | … | 48 | 4 | 3 | 1 | AGameInfo |
| `GEngineAZoneInfoNatives` | … | 24 | 2 | 1 | 1 | AZoneInfo |
| `GEngineAWarpZoneInfoNatives` | … | 36 | 3 | 2 | 1 | AWarpZoneInfo |
| `GEngineAHUDNatives` | … | 24 | 2 | 1 | 1 | AHUD |
| `GEngineASubtitleManagerNatives` | … | 24 | 2 | 1 | 1 | ASubtitleManager |
| `GEngineAVolumeNatives` | … | 24 | 2 | 1 | 1 | AVolume |
| `GCoreUCommandletNatives` | … | 24 | 2 | 1 | 1 | UCommandlet |
| **合计（40 按类表）** | — | **7344** | **612** | **572** | **40** | — |

- 每表项结构（DWARF `*NATIVE_INFO_STRUCT`，`byte_size` 12）：`Name`（偏移 0，UTF-16LE 宽字符串，如 `intAActorexecSetOwner`）、`Pointer`（偏移 4，member-function pointer：4 字节 handler 代码地址 + 4 字节调整值 0）、第 3 dword 恒 0。
- 每表恰有一个全零尾部哨兵槽（slot = size/12 − 1），共 40 个哨兵。
- 所有 572 个 handler 地址均命中 `nm` 定义符号（符号表实锤）；所有宽字符串成功解码；0 unknown handler / 0 unknown string。
- 按类表被 `Find<Class>Native(const wchar_t*)` 查找函数引用（如 `FindEngineAActorNative 0x081c28c0` 读取 `GEngineAActorNatives` 并按 `appStrcmp` 匹配），与 `GNatives` 的 index 分发表是两套结构：
  - **全局：** `index → handler`（由 `GRegisterNative` 写入 `GNatives`）
  - **按类：** `名称（宽字符串） → member-function pointer`（由 `Find<Class>Native` 查找）

---

## 4. 三方对账：注册表 vs 587 exec handler vs 490 声明（任务 2）

### 4.1 计数

| 集合 | 数量 | 说明 |
|---|---:|---|
| exec handler 符号（nm, `::exec*(FFrame&, void*)`） | 587 | 40 个类 |
| 在 `GRegisterNative` 调用中的 handler | 586 | 唯一 `UObject::execUndefined 0x08136ff0` 未出现在调用点（作为默认填充值存在于 GNatives） |
| 按类表中的 handler | 572 | 15 个 handler 仅出现在调用点/-1 noop，未在按类表槽位（poll/delegate/debug/undefined/spawnParticle 等） |
| 注册表映射唯一 handler（调用点合并） | 586 | 全部唯一，0 重复 |
| 490 准确声明 | 490 | FOUND 471 / MISSING 19 |
| 471 FOUND 皆在调用点中 | 471 | `foundset ⊆ callset`，且 `foundset ⊆ tabset` |
| 调用点中不在 471 FOUND 的 handler | 115 | 81 indexed + 34 -1 noop（UObject 104 / AController 4 / AActor 3 / AFPSController 2 / AAIController 1 / USuperSpriteEmitter 1） |

### 4.2 三方差集

| 差集 | 计数 | 示例 |
|---|---:|---|
| exec handler 但不在任何 `GRegisterNative` 调用 | 1 | `UObject::execUndefined 0x08136ff0`（仅作为 GNatives 默认填充值） |
| 在调用点但不在按类表 | 14 | `execDebugInfo`、`execDelegateFunction`、`execDelegateProperty`、`execPollSleep/FinishAnim/FinishInterpolation`、`execPollMoveTo/Toward/WaitForLanding/FinishRotation`、`execPollWaitToSeeEnemy`、`execPollMoveToWithRadius/TowardWithRadius`、`execSpawnParticle` |
| 在按类表但不在调用点 | 0 | 572 表中 handler 全部至少出现一次调用 |
| 490 声明 FOUND 但不在调用点 | 0 | 471 FOUND 均命中 `GRegisterNative` 调用 |
| 490 声明 MISSING | 19 | 见 §6 |

### 4.3 105 算子注册交叉核验

| 项 | 数 |
|---|---|
| 算子声明总数 | 105（UObject 101 + AActor 4） |
| 符号/地址符号表实锤 | 105 |
| `GRegisterNative` 索引↔handler 交叉核验一致 | 100 |
| 未验证配对 | 5（Actor color 549–552 ×4 + ClockwiseFrom ×1） |
| 交叉核验不一致 | 0 |

---

## 5. `__NFUN_272__` / native 272 注册链核查（任务 2）

| 证据层 | 结论 | 依据 |
|---|---|---|
| 源码语义 | `CONFIRMED` | `rebuild/Engine/Classes/Actor.uc:809` `native(272) final function SetOwner( actor NewOwner )` |
| v5100 token ↔ ELF 地址对应 | `PARTIALLY_CONFIRMED` → **现可升级为符号表实锤** | `AActor::execSetOwner 0x082799f0` 在 nm 符号表 |
| **ELF 注册链（本步新增）** | **`CONFIRMED`（符号表实锤 + 反汇编推断）** | `GRegisterNative(272, &AActor::execSetOwner)` 调用点 `0x08111ea1`（函数 `_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE`），`arg2_ptr = 0x0855a88c` 指向 member-pointer 对象，内容为 `handler=0x082799f0, adj=0`；按类表 `GEngineAActorNatives` slot 103，Name 字符串 `intAActorexecSetOwner` |
| 实际运行时调用 | 未验证（静态审计范围外） | — |

**结论：** `__NFUN_272__` 对应 `AActor::execSetOwner (0x082799f0)`，native index **272**，已在 `GRegisterNative` 中注册，按类表槽位 103 亦有登记。PCE-WS-03 此前标注的 `ELF 注册/实际地址 = NOT_VERIFIABLE` 现已由本步静态证据补全（注册链）；运行时实际调用仍未验证。

---

## 6. 19 MISSING 与 5 条未验证算子逐条结论（任务 2）

### 6.1 19 MISSING（全部不在 `GRegisterNative` 调用点，即注册表中无全局 index 登记）

| ID | 包.类.名称 | 声明索引 | 预期 exec 符号 | 注册表登记结论 | 证据等级 |
|---|---|---|---|---|---|
| NM-01 | Editor.BrushBuilder.BeginBrush | — | `execBeginBrush` | 未注册：类/符号均不在 nm 符号表，无 GRegisterNative 调用，无按类表槽位 | 符号表实锤（类符号缺失） |
| NM-02 | Editor.BrushBuilder.EndBrush | — | `execEndBrush` | 未注册 | 符号表实锤 |
| NM-03 | Editor.BrushBuilder.GetVertexCount | — | `execGetVertexCount` | 未注册（`GetVertexCount` 仅 ascii 字符串，无 exec 符号） | 符号表实锤 |
| NM-04 | Editor.BrushBuilder.GetVertex | — | `execGetVertex` | 未注册 | 符号表实锤 |
| NM-05 | Editor.BrushBuilder.GetPolyCount | — | `execGetPolyCount` | 未注册 | 符号表实锤 |
| NM-06 | Editor.BrushBuilder.BadParameters | — | `execBadParameters` | 未注册 | 符号表实锤 |
| NM-07 | Editor.BrushBuilder.Vertexv | — | `execVertexv` | 未注册 | 符号表实锤 |
| NM-08 | Editor.BrushBuilder.Vertex3f | — | `execVertex3f` | 未注册 | 符号表实锤 |
| NM-09 | Editor.BrushBuilder.Poly3i | — | `execPoly3i` | 未注册 | 符号表实锤 |
| NM-10 | Editor.BrushBuilder.Poly4i | — | `execPoly4i` | 未注册 | 符号表实锤 |
| NM-11 | Editor.BrushBuilder.PolyBegin | — | `execPolyBegin` | 未注册 | 符号表实锤 |
| NM-12 | Editor.BrushBuilder.Polyi | — | `execPolyi` | 未注册 | 符号表实锤 |
| NM-13 | Editor.BrushBuilder.PolyEnd | — | `execPolyEnd` | 未注册 | 符号表实锤 |
| NM-14 | Editor.MaterialFactory.ConsoleCommand | — | `execConsoleCommand` | 未注册：Editor 包/类无类符号，无 GRegisterNative 调用；虽二进制中有 ascii/utf16 字符串与表/调用命中，但非该声明对应的 exec 符号登记 | 符号表实锤（类符号缺失）+ 反汇编推断 |
| NM-15 | Engine.ScriptedTexture.DrawTile | 473 | `execDrawTile` | 未注册：index 473 落在空洞 `[471,479]`，无 GRegisterNative 调用 | 符号表实锤（index 空洞）+ 反汇编推断 |
| NM-16 | Engine.ScriptedTexture.DrawText | 472 | `execDrawText` | 未注册：index 472 空洞 | 符号表实锤 + 反汇编推断 |
| NM-17 | Engine.ScriptedTexture.DrawColoredText | 474 | `execDrawColoredText` | 未注册：index 474 空洞 | 符号表实锤 + 反汇编推断 |
| NM-18 | Engine.ScriptedTexture.ReplaceTexture | 475 | `execReplaceTexture` | 未注册：index 475 空洞 | 符号表实锤 + 反汇编推断 |
| NM-19 | Engine.ScriptedTexture.TextSize | 476 | `execTextSize` | 未注册：index 476 空洞 | 符号表实锤 + 反汇编推断 |

> 19 MISSING 分布：Editor.BrushBuilder 13 + Editor.MaterialFactory 1 + Engine.ScriptedTexture 5。全部 **无 GRegisterNative(index) 登记**；其中 ScriptedTexture 5 条的声明索引 472–476 均落在全局 index 空洞中，确认未注册。BrushBuilder/MaterialFactory 因类/符号缺失，注册表中亦无对应槽位。

### 6.2 5 条未验证算子逐条结论

| 算子 | 声明索引 | exec 符号/地址 | 按类表槽位 | GRegisterNative 调用 | 注册表登记结论 | 证据等级 |
|---|---|---|---|---|---|---|
| `AActor::execSubtract_ColorColor` | 549 | `0x0827d5d0` | `GEngineAActorNatives` slot 5 | index 549，callsite `0x0811150f` | **已注册**，index 549 → handler `0x0827d5d0` | 符号表实锤 |
| `AActor::execMultiply_FloatColor` | 550 | `0x0827d360` | slot 4 | index 550，callsite `0x081114f6` | **已注册**，index 550 → handler `0x0827d360` | 符号表实锤 |
| `AActor::execAdd_ColorColor` | 551 | `0x0827d4d0` | slot 3 | index 551，callsite `0x081114dd` | **已注册**，index 551 → handler `0x0827d4d0` | 符号表实锤 |
| `AActor::execMultiply_ColorFloat` | 552 | `0x0827d1f0` | slot 2 | index 552，callsite `0x081114c4` | **已注册**，index 552 → handler `0x0827d1f0` | 符号表实锤 |
| `UObject::execClockwiseFrom_IntInt` | 无索引 | `0x081358e0` | `GCoreUObjectNatives` slot 256 | `-1` no-op 调用，callsite `0x081107e5` | **无全局 index**（按类表有槽位，GNatives 未写入索引） | 符号表实锤（表/地址）+ 反汇编推断（-1 语义） |

> 第 14 步 5 条未验证现已明确：4 条 Actor color 算子（549–552）已在注册表登记对应 index（符号表实锤）；ClockwiseFrom 无 native index，仅存在于按类表 `GCoreUObjectNatives` slot 256 及 `-1` no-op 调用，全局 `GNatives` 未分配索引。本步不改变其“未验证”配对结论（声明↔handler 配对仍由 UE2 算子命名约定推断），但明确了注册表层面的登记状态。

---

## 7. 映射 CSV（`native/08_NATIVE_REGISTRY_MAP.csv`）

共 **586 行**，每个 handler 唯一（0 重复），列：

| 列 | 说明 |
|---|---|
| `kind` | `register`（非 -1 索引注册）/ `register_noop`（-1 无op）/ `table_only`（本表中为 0） |
| `index` | native index（十进制，-1 表示无op，空表示 table_only） |
| `handler_addr` | handler 代码地址（无 `0x`，8 位十六进制，与 `nm` 一致） |
| `handler` | 完整 C++ 符号 `Class::execName(FFrame&, void*)` |
| `cls` / `fn` | 类名 / 函数名 |
| `table` / `slot` | 按类表名 / 槽位（空表示未在按类表） |
| `callsite` | 调用点地址（无 `0x`） |
| `init` | 所属初始化函数 |
| `evidence` | 证据等级 |
| `note` | 注册/调用详情 |

关键行示例：

```
index,handler_addr,handler,table,slot,callsite,init
272,082799f0,AActor::execSetOwner(FFrame&, void*),GEngineAActorNatives,103,08111ea1,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
278,08281090,AActor::execSpawn(FFrame&, void*),GEngineAActorNatives,34,081117e4,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
279,0827a0e0,AActor::execDestroy(FFrame&, void*),GEngineAActorNatives,32,081117b2,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
549,0827d5d0,AActor::execSubtract_ColorColor(FFrame&, void*),GEngineAActorNatives,5,0811150f,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
550,0827d360,AActor::execMultiply_FloatColor(FFrame&, void*),GEngineAActorNatives,4,081114f6,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
551,0827d4d0,AActor::execAdd_ColorColor(FFrame&, void*),GEngineAActorNatives,3,081114dd,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
552,0827d1f0,AActor::execMultiply_ColorFloat(FFrame&, void*),GEngineAActorNatives,2,081114c4,_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE
-1,081358e0,UObject::execClockwiseFrom_IntInt(FFrame&, void*),GCoreUObjectNatives,256,081107e5,_GLOBAL__sub_I_GNatives
```

---

## 8. 89 未决条目与 Top20 解锁清单（任务 3）

### 8.1 89 未决三分类（保留第 14 步口径）

| 分类 | 计数 | 子分类 |
|---|---:|---|
| 原生层静态能答 | 31 | C2 新静态分析（原生二进制/ELF-DWARF）11 + 纯静态脚本/数据包 13 + 脚本+原生混合 7 |
| 必须运行时 | 17 | C4 运行时观测 12 + C5 存档文件访问 3 + C6 授权范围边界 1 + C7 外部环境/渲染器 1 |
| 已有部分证据 | 41 | 技术 21（C1 8 + PCE-WS-02 11 + PARTIAL 2）+ 档案 20（C3 7 + C8 13） |

完整 89 条映射见 `native/04_GUR89_NATIVE_TRIAGE_MAP.csv`。

### 8.2 Top20 中被本步注册表结果满足前置条件的目标

| Top20 | 目标 | 本步注册表结果 | 是否满足前置 | 解锁关联 GUR |
|---|---|---|---|---|
| T20-01 | 本地旅行分支与 ?load= 地图解析 | —（非注册表目标） | 否 | GUR-011/030/061/062/071 |
| T20-02 | UPendingLevel / UNetPendingLevel 构造与填充 | — | 否 | GUR-061/062 |
| T20-03 | UObject 保存序列化链 | — | 否 | GUR-001/006/007/008/047/050/051/052 |
| T20-04 | UObject 加载与对象身份解析 | — | 否 | GUR-003/041/046/067 |
| T20-05 | SaveGame 触发/删档与 SaveResult | — | 否 | GUR-047/050/009/010 |
| T20-06 | Actor 销毁链 | — | 否 | GUR-016/017/021/022/023/024/025/026/027/087 |
| T20-07 | Spawn 内在桥接（execSpawn→SpawnActor） | `execSpawn` index 278 → `0x08281090`，表 slot 34，**已注册** | **是** | GUR-018/026/087 |
| T20-08 | SpawnPlayActor 接受名单与 Travel 回调 | — | 否 | GUR-031/033/034/068 |
| **T20-09** | **SetOwner 与 native 272 注册链（`__NFUN_272__`）** | **index 272 → `0x082799f0`，表 slot 103，调用点 `0x08111ea1`，ELF 注册链已确认** | **是** | GUR-061 / PCE-WS-03 OWN-010 |
| T20-10 | ExportTravel 的 bTravel 属性导出边界 | — | 否 | GUR-043/061 |
| **T20-11** | **GNatives/G*Natives 全量注册表与 helper token 映射** | **本步完成：586 调用 / 308 index / 41 表 / 612 槽，映射 CSV 已产出** | **是（本步）** | GUR-018/036/056/057/066/086 |
| **T20-12** | **5 条算子声明的注册/配对收尾** | **color 549–552 已注册 index；ClockwiseFrom 无 index（按类表 slot 256）** | **部分（4/5 已登记）** | GUR-066/086 |
| T20-13 | ClientTravel/URL 原生路径与 PlayerController 销毁 | — | 否 | GUR-059/017/023/027 |
| T20-14 | PostLoad/PostLoadGame 链与运行时时序 | — | 否 | GUR-004/032/058/071/085 |
| T20-15 | 引擎级序列化（UEngine/UGameEngine::Serialize） | — | 否 | GUR-001/047/051 |
| T20-16 | FName 表与 index 0x13d 恢复 | — | 否 | GUR-016 |
| T20-17 | NPC/AI native bodies 抽样恢复 | — | 否 | 子系统 NPC_AI；GUR-066/086 |
| **T20-18** | **Weapons/Combat 的 helper token 扩展映射** | **注册表映射 CSV 已提供全部 586 handler→index，可作为 token→handler 基准** | **是（基准就绪）** | GUR-036/056/057/061/066/086 |
| T20-19 | GameInfo/Mutator 子类行为静态追踪 | — | 否 | GUR-045/050 |
| T20-20 | Pawn 死亡掉落/销毁库存链 | — | 否 | GUR-026/061/087 |

> **T20-11（本步，用户选定 2026-12-17，先挖 T20-11）：** 全量解析 41 个 G*Natives 表与全部 586 个 `GRegisterNative` 调用，已完成。T20-09、T20-12、T20-07、T20-18 的前置条件（注册表 index→handler 映射）现已就绪，可据此推进。

---

## 9. 核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| GRegisterNative 调用总数 | 586 | 586 | ✅ |
| 非 -1 index 注册 | 308 | 308 | ✅ |
| 唯一 index（无重复） | 308 | 308 | ✅ |
| index 范围 | 0–3971 | 0–3971 | ✅ |
| 重复 index | 0 | 0 | ✅ |
| -1 noop 调用 | 278 | 278 | ✅ |
| 41 个 G*Natives 表 | 41 | 41 | ✅ |
| 按类表槽位 | 612 | 612（572 填充 + 40 哨兵） | ✅ |
| exec handler 符号 | 587 | 587（586 在调用点 + execUndefined） | ✅ |
| 490 声明 FOUND | 471 | 471 | ✅ |
| 490 声明 MISSING | 19 | 19 | ✅ |
| 5 条未验证算子 | 5 | 5（color 549–552 + ClockwiseFrom） | ✅ |
| `__NFUN_272__` / native 272 注册 | index 272 → execSetOwner | 已确认（调用点 0x08111ea1，表 slot 103） | ✅ |
| 映射 CSV 行数 | 586 | 586 | ✅ |
| 证据等级标注 | 全行标注 | 全行标注 | ✅ |
| 仅 `native/` 新增 | 是 | `08_NATIVE_REGISTRY_MAP.csv`、`NATIVE_REGISTRY_REPORT.md` | ✅ |

---

## 10. 结论

1. **注册表全量可解析：** 586 个 `GRegisterNative` 调用中 308 个携带唯一非 -1 index（0–3971，无重复），278 个为 `-1` no-op；`GNatives` 数组（4096 项）已填充 308，空槽 3788；40 个按类表共 612 槽（572 填充 + 40 哨兵），所有 handler 命中 nm 符号。
2. **三方对账一致：** 471 FOUND 声明全部命中调用点与按类表；19 MISSING 全部无 GRegisterNative index 登记；587 exec handler 中 586 在调用点，唯一 `execUndefined` 仅作为默认填充。
3. **5 条未验证算子注册状态：** Actor color 549–552 已注册对应 index（符号表实锤）；ClockwiseFrom 无全局 index，仅按类表 slot 256 + -1 no-op 调用。
4. **`__NFUN_272__` / native 272：** `AActor::execSetOwner 0x082799f0` 已通过 `GRegisterNative(272, …)` 注册（调用点 `0x08111ea1`），按类表 `GEngineAActorNatives` slot 103，ELF 注册链由本步静态证据补全。
5. **解锁：** T20-11 本步完成；T20-09、T20-07、T20-12（4/5）、T20-18 的注册表前置条件已就绪；可据映射 CSV `native/08_NATIVE_REGISTRY_MAP.csv` 推进后续工作包。

---

**提交信息：** `Add native registry full reconciliation report and mapping CSV (step 15)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** 待 `git commit` 后填入  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
