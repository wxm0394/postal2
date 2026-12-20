# 第 6 步（T20-18）Weapons/Combat helper token 扩展映射报告

**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info，BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**基线提交：** `2694d537`（父 `7f633343`，分支 `rebuild/stp-ucc-trial`）  
**分析日期：** 2026-12-17  
**只读边界：** 未修改 `game/`、`ref/`、`rebuild/` 与封存证据；新增产出仅在 `native/`。  
**证据等级图例：** `符号表实锤`（nm/符号名/注册表立即数直接给出）／`反汇编推断`（指令序列语义推断）／`未验证`（须运行时确认，不得写成已验证）。**token→handler 映射成立不等于运行时行为已证。**

**CSV 对账：** `native/12_NATIVE_WEAPONS_TOKEN_MAP.csv` 表头 1 行 + 数据行 **188 行**（125 行武器/战斗子集 + 62 行仅全量 + 1 行锚点 `AWeapon::execGetAssistedAimTarget`），全表 12 列，共 189 行，无 BOM，含逗号字段加引号，地址列只放无 `0x` 的 8 位十六进制地址，文件路径单列、行号单列。  
列语义（写死，全表照用）：`scope,index,handler_addr,handler,table,slot,count_total,count_weapon,representative_file,representative_line,evidence_level,note`。

---

## 1. `__NFUN_*` token 全量普查（任务 1）

### 1.1 扫描范围

| 范围 | 文件/条目 | 说明 |
|---|---|---|
| `decompiled_functions/` | **18,965 文件**（46 个顶层目录、1,723 个类目录） | 正则 `__NFUN_(\d+)__` 逐行扫描 |
| `database/` | 3 文件（`postal2_reverse.sqlite3`、`postal_reverse.sqlite3`、`schema.sql`） | 文本/sqlite 文本列扫描，`__NFUN_` 出现 0 次 |
| 合计扫描 | **18,968 文件** | 含 token 文件 **10,847** 个（与 PCE-WS-02/GUR-086 记载的 10,847 个 `__NFUN_` 文件数一致） |
| `rebuild/` | `*.uc` 源码 0 处 | 仅 3 个 `.md` 报告文档出现 6 处 `__NFUN_` 字样（`rebuild/PILOT_REPORT.md`、`rebuild/LINT_REPORT.md`、`rebuild/ERROR_FIX_REPORT.md`），非源码 token |

- 统计口径：`decompiled_functions/` 下的 `.uc` 反编译文本 + `database/` 的 2 个 sqlite3 与 1 个 `schema.sql`；sqlite 内 `__NFUN_` 文本出现 0 次，不与 `.uc` 文件重复计数。`ParadiseLost` 在包分布中为 9 个 `paradise_lost__*` 目录的聚合（`PLBase`/`PLFX`/`PLGame`/`PLInventory`/`PLPawns`/`PLShell`/`RevSkr01`/`RevSkr02`/`name_conflict_PLGame`）。证据等级：反汇编推断（静态文本扫描实测，非运行时）。

### 1.2 总量与高频 token

| 指标 | 数值 |
|---|---:|
| `__NFUN_<数字>__` 出现总次数 | **80,584** |
| distinct index 数 | **187** |
| index 范围 | **112 – 3971** |

全量高频前 10（index：次数）—— 符号表实锤（token 与注册表均直接可见）：

| index | 次数 | 注册 handler（T20-11 注册表） |
|---:|---:|---|
| 119 | 9,317 | `UObject::execNotEqual_ObjectObject` @ `08137d20` |
| 130 | 7,183 | `UObject::execAndAnd_BoolBool` @ `0812ffc0` |
| 171 | 4,630 | `UObject::execMultiply_FloatFloat` @ `08132810` |
| 114 | 3,598 | `UObject::execEqualEqual_ObjectObject` @ `08137b80` |
| 129 | 3,521 | `UObject::execNot_PreBool` @ `0812fd10` |
| 112 | 3,353 | `UObject::execConcat_StringString` @ `08141000` |
| 132 | 2,689 | `UObject::execOrOr_BoolBool` @ `081301b0` |
| 154 | 2,621 | `UObject::execEqualEqual_IntInt` @ `081316b0` |
| 174 | 2,510 | `UObject::execAdd_FloatFloat` @ `08132900` |
| 175 | 2,466 | `UObject::execSubtract_FloatFloat` @ `081329f0` |

### 1.3 按包分布（38 个包，合计 80,584 次 / 187 distinct）

| 包 | 出现次数 | distinct index |
|---|---:|---:|
| Postal2Game | 15,334 | 146 |
| ParadiseLost（9 目录聚合） | 10,870 | 131 |
| Engine | 5,869 | 146 |
| Inventory | 4,090 | 93 |
| Shell | 4,071 | 81 |
| AIPack | 3,965 | 83 |
| MultiBase | 3,914 | 114 |
| GameTypes | 3,517 | 100 |
| UWindow | 3,257 | 74 |
| BasePeople | 3,022 | 96 |
| FX | 2,638 | 82 |
| AWPawns | 1,936 | 86 |
| FPSGame | 1,914 | 104 |
| UBrowser | 1,806 | 61 |
| Postal2Holidays | 1,760 | 84 |
| Postal2Extras | 1,523 | 92 |
| AWInventory | 1,423 | 62 |
| EDStuff | 1,301 | 71 |
| AWPStuff | 1,295 | 78 |
| People | 1,014 | 71 |
| MultiGame | 964 | 69 |
| Editor | 847 | 40 |
| UTBrowser | 727 | 39 |
| UTServerAdmin | 669 | 40 |
| MoreGame | 571 | 61 |
| BaseFX | 416 | 50 |
| UDebugMenu | 413 | 38 |
| MultiStuff | 326 | 39 |
| IpDrv | 313 | 33 |
| PostalArcade | 241 | 49 |
| UWeb | 210 | 33 |
| P2R | 150 | 31 |
| AWEffects | 83 | 22 |
| AWShell | 46 | 17 |
| Core | 45 | 19 |
| FX2 | 36 | 21 |
| ReopeningJune2016Scr | 7 | 4 |
| AWPStuffToo | 1 | 1 |
| **总计** | **80,584** | **187** |

### 1.4 武器/战斗（WEAPONS_COMBAT）子集口径与统计

**口径（写死，全文与 CSV 全程照用）：**

1. **整包纳入**（4 个纯武器/物品内容包）：`Inventory`、`AWInventory`、`EDStuff`、`AWPStuff` 的全部类。
2. **其余包按类名正则纳入**：类名匹配 `(?i)(weapon|projectile|ammo|grenade|melee|damage|bullet|shellcase|magazine|holster|crosshair|pickup|inventory|inv$|attachment|muzzleflash)` 的类（含 `Postal2Game` 武器类、`Engine` 武器基类、Paradise Lost 的 `PL_PLInventory`/`PL_PLFX`/`PL_PLPawns` 等匹配类、`GameTypes` 武器选择器/动作等）。
3. **排除**：前端菜单包 `Shell` 命中项（`MenuControlsEditInv`、`MenuControlsEditWeapons`、`xWeapon*` 等 9 个 UI 控件/配置类，非战斗逻辑）不纳入。

**子集实测：**

| 指标 | 数值 |
|---|---:|
| 纳入类数 | **358 个**（24 个包） |
| 扫描文件数 | **2,927**（含 token 文件 1,944） |
| 出现次数 | **14,723**（占全量 80,584 的 18.27%） |
| distinct index 数 | **125**（占全量 187 的 66.84%） |
| index 范围 | **112 – 3970** |

武器/战斗子集按包分布（24 包，合计 14,723 次 / 125 distinct）：

| 包 | 出现次数 | distinct index |
|---|---:|---:|
| Inventory | 4,090 | 93 |
| Postal2Game（匹配类） | 1,887 | 86 |
| AWInventory | 1,423 | 62 |
| EDStuff | 1,301 | 71 |
| AWPStuff | 1,295 | 78 |
| PL_PLInventory | 1,074 | 75 |
| GameTypes | 851 | 45 |
| Engine | 606 | 76 |
| PL_PLGame | 319 | 51 |
| PL_name_conflict_PLGame | 319 | 51 |
| PL_PLPawns | 272 | 58 |
| Postal2Extras | 262 | 44 |
| PL_PLFX | 245 | 46 |
| Postal2Holidays | 227 | 41 |
| MoreGame | 117 | 28 |
| P2R | 116 | 26 |
| BasePeople | 84 | 28 |
| People | 70 | 23 |
| BaseFX | 45 | 19 |
| PostalArcade | 41 | 16 |
| FPSGame | 35 | 14 |
| AWPawns | 21 | 16 |
| FX2 | 16 | 10 |
| FX | 7 | 6 |
| **总计** | **14,723** | **125** |

武器/战斗子集 125 个 distinct index 的 handler 类分布（查 T20-11 注册表）：`UObject` 91、`AActor` 25、`UCanvas` 8、`AController` 1（合计 125）。 —— 符号表实锤。

### 1.5 9631 未决项口径与覆盖

**来源：** `analysis/phase2e/weapons_combat/14_unresolved_items.csv`（1,213,859 B，8 列，无 BOM，9,631 数据行；对应 `native/05_SUBSYSTEM14_NATIVE_TRIAGE_MAP.csv` 的 WEAPONS_COMBAT「9631 unresolved items」；1,778 个唯一 `(class_name,function)` 对）。该 9,631 为 Phase 2E 武器/战斗的**未决项寄存器**，构成如下：

| item_kind | 行数 | 占比 | status | 未决原因 | 本步覆盖 |
|---|---:|---:|---|---|---|
| `nfun_macro` | **8,036** | 83.44% | UNKNOWN | 原因列 `__NFUN_NNN__`: target unresolved and excluded from counts | **已覆盖（token 身份层）**：涉 119 个 distinct token，119/119 在 T20-11 注册表有 index→handler |
| `receiver` | **1,509** | 15.67% | RECEIVER_UNRESOLVED | 成员调用接收者类未证明（`member call ...: receiver class not proven`） | 未覆盖：非 `__NFUN_*` token，属接收者类型推断问题，不在本步 token→handler 映射范围 |
| `call_token` | **86** | 0.89% | UNRESOLVED | 标识符 token 无声明（如 `rot`、`vect`、`Viewport`） | 未覆盖：非 `__NFUN_*`，属脚本标识符声明缺失，不在本步范围 |
| **合计** | **9,631** | **100%** | — | — | **行级覆盖 8,036 / 9,631 = 83.44%** |

- **覆盖口径（写死）：** 「已覆盖」= 该未决行的 `nfun_macro` token（`__NFUN_<index>__`）在 `native/08_NATIVE_REGISTRY_MAP.csv` 中存在 `kind=register` 的 index→handler 映射。按此行级口径覆盖 **8,036 / 9,631 行（83.44%）**；剩余 **1,595 行（16.56%，= 1,509 receiver + 86 call_token）** 不在本步映射范围。distinct token 覆盖：9631 中出现的 119 个 distinct `__NFUN_` index 全部包含于全量 187 个 census index，119/119 已注册（无未注册）。
- **口径澄清：** `05_SUBSYSTEM14_NATIVE_TRIAGE_MAP.csv` 备注「`__NFUN_*` placeholders excluded」指 Phase 2E 的已解析计数排除了这些 placeholder（因此它们留在 9,631 未决寄存器中），并非 9,631 行中不含 `__NFUN_*`（实际 8,036 行即 `nfun_macro`）。
- **边界：** token→handler 身份解决不等于 9,631 行所涉函数行为/分支可达性已证；`nfun_macro` 行的宿主函数语义、`receiver`/`call_token` 两类仍未决。证据等级：文件统计实测（反汇编推断）+ 符号表实锤（注册表映射）。

---

## 2. token→handler 映射（任务 2）

### 2.1 全量 / 武器子集映射覆盖率

直接复用 T20-11 产出 `native/08_NATIVE_REGISTRY_MAP.csv`（586 行：308 条 `register` 唯一 index + 278 条 `register_noop` index=-1），未重扫注册表。

| 范围 | distinct index | 已注册 | 未注册 | 出现次数覆盖 |
|---|---:|---:|---:|---:|
| 全量 `__NFUN_*` | **187** | **187（100%）** | **0** | 80,584 / 80,584（100%） |
| 武器/战斗子集 | **125** | **125（100%）** | **0** | 14,723 / 14,723（100%） |

- 未注册清单：**空**（0 个 index 落入 index 空洞或超范围；187 个全部命中 `kind=register` 行，非 `register_noop`）。
- 全量 187 个 index 逐条映射已一并进入 CSV（`scope=weapon_subset` 125 行，`scope=full_only` 62 行）—— 来源 `native/08_NATIVE_REGISTRY_MAP.csv`，证据等级：符号表实锤。

### 2.2 PCE-WS-02 14-token family 逐条复核

对 PCE-WS-02 `05_HELPER_IDENTITY_DECISIONS.csv`（HELP-001..014）的 14 个 token 与 `native/08_NATIVE_REGISTRY_MAP.csv` 逐条对照：

| token | PCE-WS-02 identity | 注册表 index | handler 地址 | table / slot | 结论 |
|---:|---|---:|---|---|---|
| 114 | `UObject::execEqualEqual_ObjectObject` | 114 | `08137b80` | GCoreUObjectNatives / 218 | 一致，无冲突 |
| 119 | `UObject::execNotEqual_ObjectObject` | 119 | `08137d20` | GCoreUObjectNatives / 219 | 一致，无冲突 |
| 123 | `UObject::execNotEqual_StringString` | 123 | `0813ed20` | GCoreUObjectNatives / 206 | 一致，无冲突 |
| 124 | `UObject::execComplementEqual_StringString` | 124 | `0813ee90` | GCoreUObjectNatives / 207 | 一致，无冲突 |
| 129 | `UObject::execNot_PreBool` | 129 | `0812fd10` | GCoreUObjectNatives / 71 | 一致，无冲突 |
| 130 | `UObject::execAndAnd_BoolBool` | 130 | `0812ffc0` | GCoreUObjectNatives / 74 | 一致，无冲突 |
| 132 | `UObject::execOrOr_BoolBool` | 132 | `081301b0` | GCoreUObjectNatives / 76 | 一致，无冲突 |
| 150 | `UObject::execLess_IntInt` | 150 | `081312b0` | GCoreUObjectNatives / 94 | 一致，无冲突 |
| 153 | `UObject::execGreaterEqual_IntInt` | 153 | `081315b0` | GCoreUObjectNatives / 97 | 一致，无冲突 |
| 154 | `UObject::execEqualEqual_IntInt` | 154 | `081316b0` | GCoreUObjectNatives / 98 | 一致，无冲突 |
| 279 | `AActor::execDestroy` | 279 | `0827a0e0` | GEngineAActorNatives / 32 | 一致，无冲突 |
| 281 | `UObject::execIsInState` | 281 | `08136220` | GCoreUObjectNatives / 235 | 一致，无冲突 |
| 313 | `AActor::execDynamicActors` | 313 | `0827ad70` | GEngineAActorNatives / 14 | 一致，无冲突 |
| 530 | `AController::execRemoveController` | 530 | `081badd0` | GEngineAControllerNatives / 5 | 一致，无冲突 |

**复核结果：14/14 一致，0 不一致。** PCE-WS-02 各条注册调用点与 08 注册表 callsite 对照亦一致（如 129/130/132/150/153/154 对应 `0810fa84`/`0810facf`/`0810fb01`/`0810fcc3`/`0810fd0e`/`0810fd27`）。证据等级：符号表实锤 + 反汇编推断（注册表映射已由 T20-11 复核）。

### 2.3 锚点抽查：`AWeapon::execGetAssistedAimTarget` (`0x08281dc0`)

| 核对项 | 实测 | 证据等级 |
|---|---|---|
| 符号 | `nm`：`08281dc0 T _ZN7AWeapon24execGetAssistedAimTargetER6FFramePv`；数据符号 `0855a53c D intAWeaponexecGetAssistedAimTarget` | 符号表实锤 |
| 注册表（08 行） | `kind=register_noop`、**index = -1**、handler_addr `08281dc0`、table `GEngineAWeaponNatives`、**slot 0**、callsite `081128fb`、init `_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE` | 符号表实锤 |
| 脚本声明 | `rebuild/Engine/Classes/Weapon.uc:131`：`native function Actor GetAssistedAimTarget(Vector StartTrace, Float TraceDist);`（**无 `native(N)` 索引声明**）；反编译原件 `decompiled_functions/postal2__Engine__892b95e71d76/Weapon/GetAssistedAimTarget.uc:9-10`（`// Export UWeapon::execGetAssistedAimTarget(FFrame&, void* const)` + `native function GetAssistedAimTarget()`） | 符号表实锤（符号/声明原文） |
| 脚本调用 | `rebuild/Postal2Game/Classes/P2Weapon.uc:1081` `AimAssistHit = GetAssistedAimTarget(StartTrace, TraceDist);`（反编译原件另见 `P2Weapon/TraceFire.uc:25`、`PLInventory/LeverActionShotgunWeapon/TraceAltFire.uc:51`） | 反汇编推断（源码原文） |
| 二进制直接调用 | 全 ELF `call/jmp 0x08281dc0` = **0 处**（`full_disasm_noRaw.txt` 全文实扫） | 符号表实锤 + 反汇编推断（扫描实测） |
| VM 分发 | GRegisterNative 以 index=-1 注册 → T20-11 判定为 no-op；**无 index→handler 表项**，脚本侧亦无 native(N) 索引；运行时是否/如何分发：**未验证** | 符号表实锤（-1 注册）+ 反汇编推断 |

**差异逐条：**
1. **索引差异：** 脚本 `native function` 声明未写 `native(<index>)`；二进制注册的 index 为 `-1`（no-op 哨兵），未分配 0–3971 的 GNatives 索引。
2. **槽位差异：** `GEngineAWeaponNatives` slot 0 的 member pointer 指向 `0x08281dc0`，但该表槽位没有对应的 GNatives 索引绑定，故不能经 `GNatives[<index>]` 到达。
3. **可达性：** 全 ELF 无直接 `call/jmp 0x08281dc0`；除注册引用（`0x0855a53c` 成员指针）外静态无调用路径。VM 运行时对该脚本声明的实际处理方式未验证（不得推断为可运行或不可运行）。

---

## 3. 高频 placeholder 优先清单（任务 3）

### 3.1 武器/战斗子集 Top 20 token

| # | index | 次数 | handler 地址 | handler | table / slot | 主要包（前 3） | 代表性文件:行 | 语义状态 |
|---:|---:|---:|---|---|---|---|---|---|
| 1 | 119 | 2,252 | `08137d20` | `UObject::execNotEqual_ObjectObject` | GCoreUObjectNatives / 219 | Inventory 643, Postal2Game 339, AWInventory 248 | `decompiled_functions/Postal2Game/BulletTracer/PostBeginPlay.uc:16` | 已解（!= 对象） |
| 2 | 130 | 1,671 | `0812ffc0` | `UObject::execAndAnd_BoolBool` | GCoreUObjectNatives / 74 | Inventory 449, Postal2Game 313, AWPStuff 170 | `decompiled_functions/Postal2Game/MuzzleFlashAttachment/PostBeginPlay.uc:13` | 已解（&&） |
| 3 | 114 | 781 | `08137b80` | `UObject::execEqualEqual_ObjectObject` | GCoreUObjectNatives / 218 | Inventory 229, Postal2Game 133, AWPStuff 83 | `decompiled_functions/Postal2Game/BulletTracer/PostBeginPlay.uc:13` | 已解（== 对象） |
| 4 | 171 | 759 | `08132810` | `UObject::execMultiply_FloatFloat` | GCoreUObjectNatives / 117 | Inventory 212, GameTypes 97, PL_PLInventory 73 | `decompiled_functions/Postal2Game/BulletTracer/PostBeginPlay.uc:18` | 已解（float *） |
| 5 | 129 | 749 | `0812fd10` | `UObject::execNot_PreBool` | GCoreUObjectNatives / 71 | Inventory 214, Postal2Game 132, AWInventory 97 | `decompiled_functions/Postal2Game/BulletTracer/PostBeginPlay.uc:13` | 已解（!） |
| 6 | 132 | 568 | `081301b0` | `UObject::execOrOr_BoolBool` | GCoreUObjectNatives / 76 | Inventory 155, Postal2Game 80, AWPStuff 68 | `decompiled_functions/Postal2Game/BulletTracer/PostBeginPlay.uc:13` | 已解（||） |
| 7 | 154 | 442 | `081316b0` | `UObject::execEqualEqual_IntInt` | GCoreUObjectNatives / 98 | Inventory 106, EDStuff 60, GameTypes 55 | `decompiled_functions/Postal2Game/OwnedPickup/TransferOwnershipBack.uc:17` | 已解（int ==） |
| 8 | 278 | 402 | `08281090` | `AActor::execSpawn` | GEngineAActorNatives / 34 | Inventory 141, AWInventory 55, AWPStuff 49 | `decompiled_functions/Postal2Game/P2AmmoPickup/HandleBounceEffects.uc:16` | 已解（T20-07 深挖） |
| 9 | 113 | 399 | `08137f60` | `UObject::execGotoState` | GCoreUObjectNatives / 225 | Inventory 94, AWInventory 64, EDStuff 59 | `decompiled_functions/Postal2Game/MuzzleFlashAttachment/Flash.uc:11` | 身份已定；浅反汇编（见 §3.2） |
| 10 | 213 | 380 | `08134060` | `UObject::execMultiply_FloatVector` | GCoreUObjectNatives / 161 | Inventory 125, AWPStuff 52, AWInventory 44 | `decompiled_functions/Postal2Game/P2AmmoPickup/CheapBounce.uc:21` | 已解（float * vector） |
| 11 | 174 | 379 | `08132900` | `UObject::execAdd_FloatFloat` | GCoreUObjectNatives / 120 | Inventory 112, EDStuff 49, GameTypes 44 | `decompiled_functions/Postal2Game/P2AmmoInv/GetRandPitch.uc:13` | 已解（float +） |
| 12 | 195 | 332 | `08138a20` | `UObject::execFRand` | GCoreUObjectNatives / 143 | Inventory 109, EDStuff 48, PL_PLInventory 47 | `decompiled_functions/Postal2Game/MuzzleFlashAttachment/BeginState.uc:18` | 已解（浅反汇编，见 §3.2） |
| 13 | 264 | 300 | `08278710` | `AActor::execPlaySound` | GEngineAActorNatives / 30 | Inventory 94, AWInventory 55, EDStuff 54 | `decompiled_functions/Postal2Game/P2AmmoPickup/HandleBounceEffects.uc:17` | 部分未解（浅反汇编，见 §3.2） |
| 14 | 215 | 251 | `08134260` | `UObject::execAdd_VectorVector` | GCoreUObjectNatives / 164 | Inventory 50, AWPStuff 30, AWInventory 29 | `decompiled_functions/Postal2Game/P2BloodWeapon/SendSwingAlert.uc:16` | 已解（vector +） |
| 15 | 150 | 222 | `081312b0` | `UObject::execLess_IntInt` | GCoreUObjectNatives / 94 | GameTypes 52, Inventory 43, Postal2Game 21 | `decompiled_functions/Postal2Game/P2AmmoInv/PostBeginPlay.uc:31` | 已解（int <） |
| 16 | 112 | 216 | `08141000` | `UObject::execConcat_StringString` | GCoreUObjectNatives / 199 | Postal2Game 62, Engine 25, GameTypes 22 | `decompiled_functions/Postal2Game/OwnedInv/CashierGetHints.uc:29` | 已解（字符串连接） |
| 17 | 175 | 213 | `081329f0` | `UObject::execSubtract_FloatFloat` | GCoreUObjectNatives / 121 | Inventory 47, GameTypes 39, PL_PLInventory 32 | `decompiled_functions/Postal2Game/MuzzleFlashAttachment/BeginState.uc:18` | 已解（float -） |
| 18 | 216 | 207 | `08134360` | `UObject::execSubtract_VectorVector` | GCoreUObjectNatives / 165 | Inventory 51, AWInventory 31, AWPStuff 23 | `decompiled_functions/Postal2Game/BulletTracer/PostBeginPlay.uc:18` | 已解（vector -） |
| 19 | 172 | 201 | `08137020` | `UObject::execDivide_FloatFloat` | GCoreUObjectNatives / 118 | Inventory 52, GameTypes 43, PL_PLInventory 21 | `decompiled_functions/Postal2Game/P2DualWieldWeapon/RenderOverlays.uc:48` | 已解（float /） |
| 20 | 151 | 196 | `081313b0` | `UObject::execGreater_IntInt` | GCoreUObjectNatives / 95 | Inventory 38, Postal2Game 34, GameTypes 25 | `decompiled_functions/Postal2Game/BulletTracer/SetDirection.uc:14` | 已解（int >） |

- **placeholder 统计：** 武器/战斗子集 125 个 distinct index 中，未注册（落空洞/超范围）= **0**；全部 125 个均有 `GRegisterNative` 注册的命名 handler（符号表实锤）。Top 20 中：16 个为标准 UObject 算子（handler 名即语义，符号表实锤）；1 个 `execSpawn` 已由 T20-07 深挖；3 个（113/195/264）经本步浅反汇编（§3.2）——**Top 20 中无未注册 placeholder**。运行时行为均未验证。

### 3.2 Top 中语义需核实 handler 的浅反汇编（3 个）

函数 size 由 `nm -n` 相邻符号差取得。

| index | handler | 地址 | size | 参数拆箱 | 直接 call 目标（非间接） | 浅结论 | 证据等级 |
|---:|---|---|---|---|---|---|---|
| 113 | `UObject::execGotoState` | `08137f60` | `0x210`（528 B） | GNatives 拆箱引用 3 处（`[edx*8+0x85995c0]` + `test al,0x1`） | `UObject::GetFullName` `08150920`（2 处）、`FOutputDevice::Logf` `081454f0`（2 处）；间接 `call [eax+0x40]`、`call edx`、`call eax`（VM 分派） | 读 `[esi+0xc]`/`[ebx+0xc]` 字节码指针，检查 `0x42` 结束标记（`08138012`），经 `vtable+0x40` 查询/切换状态并记日志；状态切换算子身份已定，完整副作用未逐条追踪 → **部分未解** | 符号表实锤（符号/调用目标）+ 反汇编推断（指令） |
| 195 | `UObject::execFRand` | `08138a20` | `0x80`（128 B） | GNatives 拆箱引用 1 处 | `rand@plt` `0810a8d0`；间接 `call edx`（嵌套 VM handler） | 读 FFrame 字节码，遇 `0x42`（`08138a31`）直接走随机数路径，否则先执行 1 个嵌套 GNatives handler 后回随机路径；`call rand` → `fild` → `fmul [0x8459700]`（常量 `0x30000000` = 2⁻³¹ = 4.656612873077393e-10）→ `fstp [result]` → **返回 [0,1) 的随机 float** → **语义已定** | 符号表实锤（符号/rand@plt/常量值）+ 反汇编推断 |
| 264 | `AActor::execPlaySound` | `08278710` | `0x620`（1,568 B） | GNatives 拆箱引用 10 处 | `UObject::FindFunctionChecked` `081571e0`；`UFunction::GetPrivateStaticClassUFunction` `08129910` + `InitializePrivateStaticClassUFunction` `08129a20`（懒初始化）；间接 `call [edx+0xe4]`、`call [edx+0x160]`、`call [edi]`（vtable+0x14 ProcessEvent） | 拆箱 10 个参数后，以 FName 全局 `ds:0x86372ac`（`nm` 符号 **`ENGINE_DemoPlaySound`**，符号表实锤）调用 `FindFunctionChecked`，再经 `vtable+0x14` 派发 `ProcessEvent`；另有 vtable+0xe4/+0x160 间接调用。定位为向 `ENGINE_DemoPlaySound` 事件委托的 PlaySound 算子；引擎侧实际发声副作用未追踪 → **部分未解** | 符号表实锤（符号/ENGINE_DemoPlaySound/vtable 调用点）+ 反汇编推断 |

---

## 4. 未决收尾（任务 4）

### 4.1 GUR 逐条（GUR-036 / 056 / 057 / 066 / 086；GUR-061 仅作边界）

| GUR | 问题 | 本步结论 | 本步能否静态关闭 | 剩余边界 |
|---|---|---|---|---|
| **GUR-036** | `__NFUN_130__/114__/119__/129__/154__/279__/281__` 的真实目标 | PCE-WS-02 已确认；本步 14-token 逐条复核 7 个全部与 08 注册表一致（0 冲突）；扩展普查 187/187 一致 | **已闭（复核维持）** | 分支可达性/运行时顺序未验证（NO_BRANCH_REACHABILITY_CLAIM 维持） |
| **GUR-056** | `__NFUN_129__` 的极性 | 129 = `UObject::execNot_PreBool`（`!`，`0812fd10` / slot 71），与 PCE-WS-02 一致 | **已闭（复核维持）** | 运行时分支/IsWeekend 变体求值未验证 |
| **GUR-057** | DudePlayer.TravelPostAccept line 16 复合谓词 | 涉 114/119/129/130/132/153/154 全部在 14-token 复核中一致；PCE 的源码级谓词重建维持 | **已闭（静态，复核维持）** | 运行时分支未验证 |
| **GUR-066** | decompiler helper token 一般性映射 | 全量普查：187 distinct index / 80,584 次 / 10,847 文件全部映射到 308 个已注册 handler 之一（187/187，100%）；无 index 空洞命中；武器子集 125/125 | **静态可闭（仓库反编译产出范围）** | 运行时行为/分派未验证；仓外内容不在范围 |
| **GUR-086** | `__NFUN_*` 家族通用身份映射 | 同 GUR-066：PCE-WS-02 所述「10,847 个 `__NFUN_*` 文件未盘点」在本步已全量盘点（10,847 文件含 token），且无需后缀推断——每个 index 直接由 GRegisterNative 立即数→handler 映射确认（187/187） | **静态可闭（仓库范围）** | 运行时实际调用/行为未验证；非仓库内容不在范围 |
| **GUR-061**（边界） | UPendingLevel 构造/填充与原生库存转移 | 不重开，维持 PCE-WS-02 的 PARTIALLY_RESOLVED；本步仅将其作为 `native/` 基线引用，不纳入 token 映射 | 不在本步范围 | 维持原边界 |

### 4.2 与 T20-12 / T20-17 的边界及本步前置

- **T20-12（算子/操作符映射，4/5 前置已就绪）：** 本步给出全部观测到的算子 handler 的 index→handler 身份映射（武器子集 UObject 算子 91 个；14-token 中 150/153/154 等比较算子复核一致），并浅反汇编了 113/195；**未做**的是操作数拆箱语义/类型签名逐算子核对、栈/类型推导、优先级与运行时求值验证——留给 T20-12。本步前置：`native/08_NATIVE_REGISTRY_MAP.csv`（index→handler）+ `native/12_NATIVE_WEAPONS_TOKEN_MAP.csv`（全量 index 逐条 + 计数/代表文件）。
- **T20-17（NPC/AI native 抽样）：** 本步全量包分布已给出 NPC/AI 相关包的 token 面：AIPack 3,965 次/83 distinct、BasePeople 3,022/96、ParadiseLost 10,870/131（含 PL_Pawns/PL_PLPawns）、AWPawns 1,936/86、People 1,014/71；handler 身份可直接查 08 表复用（如 AController::execRemoveController 530 @ `081badd0`）。本步**未做**任何 NPC/AI handler 本体深挖与行为分析（武器/战斗类口径不含 NPC Controller/Pawn，除类名匹配的控制器包装类）；锚点 `AWeapon::execGetAssistedAimTarget` 属武器侧。留给 T20-17 逐 handler 抽样。本步前置：全量 187 index 映射 + 包分布基线；9631 与 NPC/AI 191 项不混用（`11_UNRESOLVED_UNIT_RECONCILIATION.csv` 口径）。
- 其余相邻：T20-20（Pawn 死亡/掉落库存）与 T20-08（SpawnPlayActor/旅行回调）边界不变；T20-16（事件名）与锚点脚本声明不作重开。

---

## 5. 核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| 扫描文件（decompiled_functions + database） | 18,965 + 3 = 18,968 | 18,968（含 token 文件 10,847） | ✅ |
| `__NFUN_*` 总出现次数 / distinct / 范围 | — | 80,584 / 187 / 112–3971 | ✅ |
| `rebuild/` 源码中 `__NFUN_` | 0 | 0（6 处仅在 .md 文档） | ✅ |
| 武器/战斗类数 / 文件 / 次数 / distinct | — | 358 类 / 2,927 文件 / 14,723 次 / 125 distinct | ✅ |
| 全量映射覆盖 | 已注册 + 未注册 = 187 | 187 已注册 + 0 未注册（100%） | ✅ |
| 武器子集映射覆盖 | 已注册 + 未注册 = 125 | 125 已注册 + 0 未注册（100%） | ✅ |
| 14-token family 复核 | 14/14 一致 | 14/14 一致，0 冲突 | ✅ |
| 锚点 0x08281dc0 直接 call/jmp | 0 处 | 0 处（全 ELF 实扫）；注册 index=-1 no-op | ✅ |
| Top 20 武器 token | 20 行 | 20 行；未注册 placeholder 0 | ✅ |
| 浅反汇编 handler | ≤ 3 个 | 3 个（113/195/264），size/拆箱/call 目标齐 | ✅ |
| 9631 未决构成 | 8,036 + 1,509 + 86 = 9,631 | 9,631；覆盖 8,036/9,631 = 83.44% | ✅ |
| CSV 数据行 | 188 = 125 + 62 + 1 | 188（125 武器子集 + 62 仅全量 + 1 锚点） | ✅ |
| CSV 列数 / 总行 / BOM | 12 列 / 189 行 / 无 BOM | 12 列 / 189 行 / 无 BOM，逗号字段已引号 | ✅ |
| 地址列仅地址 | 8 位十六进制 | 全部 8 位小写十六进制（脚本行不适用） | ✅ |
| 仅 `native/` 新增/修改 | 是 | `native/NATIVE_WEAPONS_TOKEN_REPORT.md`、`native/12_NATIVE_WEAPONS_TOKEN_MAP.csv`；另同推送修正 T20-06 两文件 | ✅ |
| 运行时未写成已验证 | 是 | 全文标注 符号表实锤/反汇编推断/未验证 | ✅ |

---

## 6. 结论

1. **全量普查：** 仓库反编译产出（`decompiled_functions/` 18,965 文件 + `database/` 3 文件，共 18,968 文件，10,847 文件含 token，与 GUR-086 的 10,847 吻合）共 **80,584 次** `__NFUN_<数字>__`，**187 个 distinct index**，范围 **112–3971**；`rebuild/` `.uc` 源码 0 处。
2. **武器/战斗子集：** 口径 = 4 个整包（Inventory/AWInventory/EDStuff/AWPStuff）+ 其余包类名正则匹配、排除 Shell 前端菜单；结果 **358 类 / 24 包 / 2,927 文件 / 14,723 次 / 125 distinct index**（范围 112–3970）。
3. **映射覆盖：** 187/187 全量 index 已注册（0 未注册、0 空洞命中），125/125 武器子集 index 已注册；14-token family 14/14 与注册表一致、0 冲突；映射全部来自 T20-11 注册表（符号表实锤）。
4. **锚点：** `AWeapon::execGetAssistedAimTarget` `0x08281dc0` 在 `GEngineAWeaponNatives` slot 0，但以 `GRegisterNative(index=-1)` no-op 注册，无 GNatives 索引；脚本 `Weapon.uc:131` 无 `native(N)` 声明；全 ELF 直接 `call/jmp` 0 处；运行时如何分发：未验证。
5. **Top 20 与浅反汇编：** 武器子集 Top 20 全部有命名 handler，无未注册 placeholder；16 个标准算子语义由注册名确定，278 execSpawn 由 T20-07 深挖，113 execGotoState（size 0x210）部分未解、195 execFRand（size 0x80，`rand()*2⁻³¹` → [0,1) float）语义已定、264 execPlaySound（size 0x620，委托 `ENGINE_DemoPlaySound`）部分未解。
6. **9631 未决口径：** 来源 `analysis/phase2e/weapons_combat/14_unresolved_items.csv`；构成 8,036 `nfun_macro` + 1,509 `receiver` + 86 `call_token` = 9,631（1,778 唯一 class/function 对）；本步按「`nfun_macro` token 有 index→handler 映射」口径覆盖 **8,036/9,631 = 83.44%**（涉 119 distinct token，119/119 已注册），剩余 1,595 行（receiver/call_token）不在本步范围。
7. **GUR 关闭清单：** GUR-036/056/057 复核维持已闭（静态）；GUR-066/086 在仓库反编译产出范围内静态可闭（187/187 直接注册映射，无需后缀推断），运行时行为边界保留；GUR-061 仅边界、不重开、维持 PARTIALLY_RESOLVED。
8. **边界前置：** 算子语义/操作数解码留给 T20-12；NPC/AI handler 本体深挖留给 T20-17；本步交付全量 187 index 映射 + 武器子集 Top20 + 3 个浅反汇编 handler + 包分布基线。

---

**提交信息：** `Add T20-18 Weapons/Combat __NFUN_* token census, registry mapping, Top20 and shallow handler peeks (step 6)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** `929b0736`（`git commit --amend` 前 HEAD；报告文件自包含 SHA，amend 会改写提交内容，故记载值与最终 HEAD 可能不同，实际以 `git log -1 --oneline` 为准）  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
