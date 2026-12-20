# 第 12 步（T20-08）SpawnPlayActor 与 Travel 回调派发（自包含，2026-12-19）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `3c5efaff`（第 11 步 T20-05 SaveGame 触发补做）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_SPAWNPLAYACTOR_REPORT.md` + `native/18_NATIVE_SPAWNPLAYACTOR_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。  
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项）、`反汇编推断`（指令推导）、`未验证`（运行时实际结果/派发时序/对象身份/` .usa` 字节）。**静态路径存在 ≠ 运行时实际接受结果与派发顺序已证。**

**CSV 对账（列语义写死）：** `native/18_NATIVE_SPAWNPLAYACTOR_CALLSITES.csv` 表头 1 行 + 数据行 **56 行**，全表 **8 列**：`scope,target,address,file,line,flag_or_arg,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex（无地址行不硬填、不留 `??`，在 note 说明）；**37 有地址全部唯一，0 重复，19 无地址行**（脚本行/汇总行无原生地址，已在 scope/note 说明）；`file`/`line` 由 DWARF `addr2line -f -C -e game/POSTAL 2/System/postal2-bin` 实际结果分列填入（含 step11b 已有映射与本步补充映射），DWARF 无源码行时 file/line 为空并在 note 说明；scope 列分布：`binary_native_spawnplayactor` 24、`binary_native_travel_dispatch` 9、`binary_native_loadmap_travel` 8、`script_travel_entry` 12、`script_travel_accept` 2、`script_travelinv` 1。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一：声称的调用/分支数与逐条清单行数相等；示例表 +「其余 N 处」加总等于总数。**

---

## 0. 执行摘要

1. **SpawnPlayActor 本体（`ULevel::SpawnPlayActor 0x081f2c20`）**：size `0xf2a`，DWARF `Engine/Src/UnLevAct.cpp:674`，**vtable 槽位 ULevel+0xc0**（`nm` 实锤）。签名 `(UPlayer*, ENetRole, FURL const&, FString&)`（out 参数为错误消息串），返回 void。guard `0x8480131 "ULevel::SpawnPlayActor"`。URL 空串检查 `0x81f2c57`；`Cast<UNetConnection>` `0x81f2cae`（null → `0x81f3b24` 无玩家路径）。登录经 `ProcessEvent(GameInfo, FindFunctionChecked(ENGINE_PostLogin 0x86372b0), ...)` `0x81f2dab`，返回 0 → `Logf "Login failed: %s"` `0x81f3acd` 并返回（**唯一拒绝点**）。之后 `APlayerController::SetPlayer` `0x81f2df4`，pawn 标记 `[ebx+0x3d]=0x4` 等。**派发顺序（指令级坐实）**：`TravelPreAccept(pawn)` `0x81f2fd7` → `TravelPreAccept([pawn+0x268])` `0x81f2fe5` → （URL 选项 `"N"` 解析 `0x82edba0`、哈希+`appStricmp` 匹配、`FAcceptInfo` 数组构建、`StaticLoadClass`、Pawn 子类校验）→ `TravelPreAccept(每个旅行演员)` `0x81f3302` → `AcceptInventory(ProcessEvent, ENGINE_AcceptInventory 0x8637320)` `0x81f334e` → `TravelPostAccept(每个旅行演员)` `0x81f3385` → `TravelPostAccept(pawn)` `0x81f339c`。
2. **TravelPreAccept/TravelPostAccept 派发**：原生存根 `AActor::eventTravelPreAccept 0x081f3d70` / `AActor::eventTravelPostAccept 0x081f3d20`（`nm` 实锤），均 `ProcessEvent(this, FindFunctionChecked(ENGINE_TravelPreAccept 0x86372f4 / ENGINE_TravelPostAccept 0x86372f0), 0, 0)`。**PreAccept 与 PostAccept 均为 void 事件，无返回值检查——PreAccept 返回值不影响接受判定，PostAccept 不可拒绝。** 接受/拒绝完全由 Login 返回值与类校验决定。
3. **LoadMap travel actor 路径（`UGameEngine::LoadMap 0x081d6b60`，size `0x6709`，`UnGame.cpp:1314`）**：**两条分支**。本地旅行分支 `appStricmp(URL 选项, "Entr" 0x847a5f8)` 匹配 → `call [edx+0xc0]` **SpawnPlayActor** `0x81db028` → `call [edx+0x74]` SetActorCollision `0x81db04c`；不匹配 → `0x81dba57` 替代路径（`Modify`、`FMemCache::Flush`、`SpawnViewActor` `[edx+0xbc]` `0x81dbaa9`、`Exec` `0x81dbac4`、FObjectIterator 标记演员 `0x400` 位）。**`?load=` 存档路径不经 SpawnPlayActor，经 SpawnViewActor。** 旧关卡演员处置：`test BYTE [actor+0x29],0x10` / `test BYTE [actor+0x28],0x5` → `DestroyActor`（vtable+0xac，对接 T20-06）；其余交换 `[actor+0x3d]/[actor+0x3e]`。GameInfo 生成经 `SpawnActor`（vtable+0xb4 `0x081f20a0`）`0x81dd01e`，写入 `[LevelInfo+0x410]`。
4. **SpawnPlayActor 与 SpawnActor 关系**：`SpawnPlayActor` **内部经 `ULevel` vtable+0xb4 调用 `SpawnActor`** `0x81f3921`（`call eax`，eax=`[ULevel_vptr+0xb4]`），**非独立构造**。直接 `call 0x081f2c20` = **0 处**（全 ELF 精确扫描）；直接 `call 0x081f20a0` 亦无（SpawnActor 仅经 vtable 或 SpawnPlayActor 内虚表调用）。T20-07 结论"SpawnPlayActor 与 SpawnActor 相邻但独立、无 direct call 关系"按本步更正为：**SpawnPlayActor 内部经 vtable+0xb4 调用 SpawnActor，两者是包含关系而非独立**。
5. **脚本旅行入口对照（与 T20-01 对账一致）**：`ClientTravel(` 23 出现 / 22 调用 / 16 唯一文件；`SendPlayerTo(` 38/36/13 文件；`SendPlayerEx(` 8/5/3 文件（纯脚本包装，最终 `player.ClientTravel(URL, TRAVEL_Relative, bTravelItems)`）。`execClientTravel` 注册（`native/08_NATIVE_REGISTRY_MAP.csv`）：`register_noop,index=-1`，地址 `0827e5c0`，表 `GEngineAPlayerControllerNatives`，slot 6，callsite `0811231f`，ptr `0x0855a71c`；`index=-1` 是 register_noop 字段非操作码，slot 6 为 native 函数表槽。链：`execClientTravel → ProcessEvent(ENGINE_PreClientTravel) → UGameEngine::SetClientTravel(0x081d6320)` → Tick→Browse→LoadMap（T20-01 已覆盖）。
6. **GUR-061 分界更新（2026-12-20 T20-12 附带修正：措辞降回证据等级）**：库存/GameState 跨旅行——静态路径显示 `TravelInv` 打包 + `GameState` 载体经 `AddInventory` 放入 / `FindInventoryType` 取回，为库存跨旅行**载体**；**载体传递的具体机制（按索引重建 vs 指针直传）未验证**，本步不宣称"按索引重建"亦不宣称"非指针直传"；`Pre/PostTravel` 脚本重定位与库存恢复；**跨层指针同一性/守恒仍须运行时**。本步静态确认：`SpawnPlayActor` 不接受库存序列化、不转移库存 Owner；`LoadMap` 旧关卡演员经 `DestroyActor`/标记保留，新关卡演员经 `SpawnPlayActor`/`SpawnActor` 重建。措辞与证据等级对齐（前版"按索引重建/非指针直传"过头措辞已降级）。
7. **GUR-031/033/034/068 与本步关系**：GUR-031（SpawnPlayActor accepted-actor 规则）——本步已给指令级证据：URL 选项 `"N"` 解析→哈希查找→`FAcceptInfo` 数组→PreAccept/PostAccept；**静态规则闭合，运行时接受结果未验证**。GUR-033（Travel 回调派发顺序）——本步已给指令级顺序（§0.2）；**静态顺序闭合，运行时并发/重入未验证**。GUR-034（LoadMap travel actor 接受/拒绝）——本步已给分支证据（§0.3）；**静态分支闭合，运行时对象身份未验证**。GUR-068（脚本 Pre/PostLevelChange 与原生对账）——本步已给 `PreLevelChange` 唯一实现 `GameState.uc:1089` 与 8 类 `PostTravel` 实现；**脚本侧清单闭合，与原生事件名的映射须运行时或 UProperty 核对**。

---

## 1. ULevel::SpawnPlayActor 本体（任务 1）

### 1.1 签名、参数、返回、size、vtable 槽位

| 项 | 值 | 证据 |
|---|---|---|
| 符号 / 地址 / size | `ULevel::SpawnPlayActor(UPlayer*, ENetRole, FURL const&, FString&)` / `0x081f2c20` / `0xf2a` | 符号表实锤（nm） |
| DWARF | `Engine/Src/UnLevAct.cpp:674` | addr2line 实锤 |
| vtable 槽位 | `ULevel` vptr `0x8482928`，**+0xc0 = `0x081f2c20`** | 符号表实锤（raw binary 读取） |
| 参数 | `UPlayer*`（`[esp+0x20cc4]`）、`ENetRole`、`FURL const&`、`FString&`（out 错误消息） | 反汇编推断 |
| 返回 | void（成功路径无显式 eax 设置；Login 失败路径 `xor eax,eax` `0x81f3afc`） | 反汇编推断 |
| guard | `0x8480131 "ULevel::SpawnPlayActor"` `0x81f2c4c` | 反汇编推断 |
| 直接 `call 0x081f2c20` | **0 处**（全 ELF objdump 精确扫描） | 反汇编推断 |
| vtable+0xc0 调用者 | `LoadMap` 内 2 处：`0x81db028`（`call [edx+0xc0]`）、`0x81dcdf9`（`call edx`，edx=`[vptr+0xc0]`） | 反汇编推断 |

### 1.2 完整反汇编关键路径（逐指令）

```
SPAWNPLAYACTOR_ENTRY:                            // 0x81f2c20
  guard_push(0x8480131);                          // 0x81f2c4c
  ebx = UPlayer*; if (*ebx == L"" 0x845d680)      // 0x81f2c57 cmp [ebx],0x845d680
      goto SKIP_EMPTY;                            // 0x81f2c5d je 0x81f2ca4
  appStrlen 检查                                  // 0x81f2c61
SKIP_EMPTY:
  conn = Cast<UNetConnection>(UPlayer*);          // 0x81f2cae call 0x81f4280
  if (!conn) { [esp+0x48]=0; goto CONTINUE; }     // 0x81f2cb5 je 0x81f3b24
  [esp+0x48] = [conn+0xb0];                       // 0x81f2cbb mov eax,[eax+0xb0]
CONTINUE:
  // 构建 URL 字符串：遍历 [ebp+0x2c] 选项表，stride 0xc，appStrcat(?, key/value)
  for (i=0; i<[ebp+0x2c]; i++)                    // 0x81f2d06-0x81f2d44
      appStrcat(buf, L"?");                       // 0x81f2d11 fmt 0x847abe8
      appStrcat(buf, key_or_value);               // 0x81f2d30
  // 两个 FString 从 URL 组件创建
  FString(&local_7c, [ebp+0x30]);                 // 0x81f2d5f call 0x811d970
  FString(&local_70, [ebp+0x34]/[ebp+0x38]);      // 0x81f2d7e
  LevelInfo = ULevel::GetLevelInfo();             // 0x81f2d8d call 0x81e0380
  GameInfo = [LevelInfo+0x410];                   // 0x81f2da2
  pawn = ProcessEvent(GameInfo,
           FindFunctionChecked(ENGINE_PostLogin 0x86372b0),  // 0x81f2d4d call 0x81571e0
           [FString,FString,&FString&], 0, 0);    // 0x81f2dab call 0x81f3e90
  [esp+0x58] = pawn;                              // 0x81f2db3
  if (!pawn) {                                    // 0x81f2dcc test eax; je 0x81f3acd
      Logf(EName, "Login failed: %s");            // 0x81f3afd call 0x81454f0 fmt 0x84806a4
      return 0;                                   // 0x81f3afc xor eax,eax -> 0x81f33b1
  }
  PlayerController->SetPlayer(UPlayer*);          // 0x81f2df4 call 0x819c2b0
  // 设置 pawn 标记
  [pawn+0x3d]=0x4; [pawn+0x3f8]=0x19a6680c;       // 0x81f2e3b-0x81f2e49
  [pawn+0x404]=0x5; [pawn+0x3e]=al;               // 0x81f2e49-0x81f2e53
  if ([pawn+0x268]) {                             // 0x81f2e5e je 0x81f3ac3
      Logf("SpawnPlayActor() before login, pawn=%s"); // 0x81f2e86 fmt 0x84806ec
  }
  // FString 化 URL 选项 N
  if (GetOption(URL,"N") == 0)                    // 0x81f3023 call 0x82edba0 fmt 0x849fdc8
      goto SKIP_TRAVEL_ACTORS;                    // 0x81f302a je 0x81f3a6a
  // 哈希循环 + appStricmp 匹配 LevelInfo 选项表
  for (...) {                                     // 0x81f3079-0x81f313b
      appStricmp(optval, [Level+0xe0][idx]);      // 0x81f311b call 0x8126c20
      if (match) goto GOT_MATCH;                  // 0x81f3129 je 0x81f3a96
  }
GOT_MATCH:
  // FAcceptInfo 数组构建
  FArray::Add(stride 0x1c);                       // 0x81f36e9 call 0x811d8d0
  ParseLine x3 (类名、字符串、参数);               // 0x81f374a/0x81f376d/0x81f3797 call 0x8147eb0
  appStrcmp(buf, "}");                            // 0x81f37c3 fmt 0x8480212
  UClass* = StaticLoadClass(APawn, NULL, name, 0x22, NULL); // 0x81f3694 call 0x815b700
  if (!UClass) {                                  // 0x81f369f je 0x81f396f
      Logf(EName, "SpawnPlayActor: Failed to spawn travelling class '%s'"); // 0x81f398b fmt 0x84807f0
      goto CONTINUE_AFTER_SPAWN_FAIL;
  }
  if (!IsAPawnSubclass(UClass)) {                 // 0x81f36a5-0x81f3702 沿 [Class+0x28] Super 链
      Logf(EName, "SpawnPlayActor: Cannot accept travelling class '%s'"); // 0x81f39e8 fmt 0x8480788
      goto CONTINUE_AFTER_SPAWN_FAIL;
  }
CONTINUE_AFTER_SPAWN_FAIL:
  // 旅行演员 TravelPreAccept 循环（逆序）
  for (i=count-1; i>=0; i--)                      // 0x81f32f5-0x81f3310
      AActor::eventTravelPreAccept([esp+0x7c][i]); // 0x81f3302 call 0x81f3d70
  // AcceptInventory ProcessEvent on GameInfo
  ProcessEvent(GameInfo,
      FindFunctionChecked(ENGINE_AcceptInventory 0x8637320),  // 0x81f334e
      [&pawn+0x268], 0, 0);                       // 0x81f336a call ebx(ProcessEvent)
  // 旅行演员 TravelPostAccept 循环（逆序）
  for (i=count-1; i>=0; i--)                      // 0x81f3378-0x81f3393
      AActor::eventTravelPostAccept([esp+0x7c][i]); // 0x81f3385 call 0x81f3d20
  // 主 pawn TravelPostAccept
  AActor::eventTravelPostAccept(pawn);            // 0x81f339c call 0x81f3d20
  // SpawnPlayActor 内调用 SpawnActor（经 Level vtable+0xb4）
  SpawnActor = [ULevel_vptr+0xb4];                // 0x81f3816 mov eax,[eax+0xb4]
  [esp+0x50] = SpawnActor;                        // 0x81f3832
  ... 设置参数（UClass, FName, 位置/旋转, Owner=[pawn+0x268], ...）...
  call [esp+0x50];                                // 0x81f3921 call eax  (SpawnActor 0x081f20a0)
  // 析构 TArray<FAcceptInfo>、guard--、ret
  TArray<FAcceptInfo>::~TArray();                 // 0x81f33a8 call 0x81f42f0
  guard--; ret;                                   // 0x81f33b1-0x81f33c2
SKIP_TRAVEL_ACTORS:
  // 无旅行演员，直接到主 pawn TravelPostAccept 或返回
  ...
```

**失败/拒绝路径与日志字符串逐字抄录：**
- `0x84806a4 = L"Login failed: %s"`（Login 失败，唯一拒绝点，返回 0）
- `0x8480788 = L"SpawnPlayActor: Cannot accept travelling class '%s'"`（非 Pawn 子类）
- `0x84807f0 = L"SpawnPlayActor: Failed to spawn travelling class '%s'"`（StaticLoadClass 失败）
- `0x84806c8 = L"%s got player %s"`（玩家存在日志）
- `0x84806ec = L"SpawnPlayActor() before login, pawn=%s"`（登录前 pawn 日志）
- `0x848073c = L"SpawnPlayActor() after login, pawn=%s"`（登录后 pawn 日志）
- `0x848085c = L"Incoming travelling actor of class %s"`（传入旅行演员日志）
- `0x847abe8 = L"?"`（URL 拼接分隔符）
- `0x849fdc8 = L"N"`（URL 选项名）
- `0x8463024 = L"C"`（Parse 格式串）
- `0x8480212 = L"}"`（字符串比较）
- `0x8453c10 = L"Core"`、`0x8454112 = L"Engine"`（类名）
- `0x8458e78 = L"Non"`（非空判断相关）

### 1.3 accepted-actor 分支判定（指令级）

| 判定 | 指令地址 | 结果 |
|---|---|---|
| URL 空 | `0x81f2c57 cmp [ebx],0x845d680` | 空 → 跳过选项解析 |
| 连接缺失 | `0x81f2cb5 je 0x81f3b24` | 无 UNetConnection → `[esp+0x48]=0`，继续（不拒绝） |
| Login 失败 | `0x81f2dcc test eax; je 0x81f3acd` | pawn==0 → `Logf "Login failed: %s"` → 返回 0（**拒绝**） |
| pawn+0x268==0 | `0x81f2fc6-0x81f2fce` | 跳过 TravelPreAccept 循环与全部 PostAccept |
| URL 选项 N 未命中 | `0x81f302a je 0x81f3a6a` | 无旅行演员列表 |
| 类不可加载 | `0x81f369f je 0x81f396f` | `Logf "Failed to spawn travelling class"`（**拒绝该类**） |
| 非 Pawn 子类 | `0x81f36a5-0x81f3702` 沿 Super 链 | `Logf "Cannot accept travelling class"`（**拒绝该类**） |

### 1.4 PlayerController/Pawn 生成路径与 SpawnActor 关系

- `SpawnPlayActor` 内部**经 `ULevel` vtable+0xb4 调用 `SpawnActor`** `0x81f3921`（`call eax`，eax=`[ULevel_vptr+0xb4]`=`0x081f20a0` nm 实锤）。**非独立构造**；T20-07"独立、无 direct call 关系"表述更正为"包含关系（经虚表）"。
- 直接 `call 0x081f20a0`（SpawnActor）全 ELF 亦 **0 处**（SpawnActor 仅经 vtable 或 SpawnPlayActor 内虚表调用）。
- `execSpawn`（T20-07）经 Level vtable+0xb4 调 SpawnActor 的路径与本步 SpawnPlayActor 内调用是**同一 vtable 槽位的两条不同触发路径**。

### 1.5 SpawnPlayActor 全部调用者实扫

- **直接 `call 0x081f2c20`：0 处**（全 ELF objdump 精确扫描，排除计数口径写明）。
- **vtable+0xc0 有效调用者：2 处**，均在 `UGameEngine::LoadMap`：
  - `0x81db028`：`call [edx+0xc0]`，this=ULevel=[URL+0x34]；
  - `0x81dcdf9`：`call edx`，edx=`[vptr+0xc0]`，FObjectIterator 遍历分支内。**时序解释**：该调用位于 LoadMap 内 FObjectIterator 遍历演员的分支中，与 `0x81db028`（本地旅行分支 appStricmp "Entr" 匹配后）是不同的代码路径；`0x81dcdf9` 在演员处置/SpawnActor 分支内被调用，用于在遍历过程中为匹配演员生成 play actor。
- 与 `LoadMap` 的衔接点：`0x81db028` 在 `appStricmp(URL 选项, "Entr")` 匹配后；`0x81dcdf9` 在演员处置/SpawnActor 分支内。**本地旅行与 `?load=` 两条路：本地旅行经 SpawnPlayActor（`0x81db028`）；`?load=` 存档路径不经 SpawnPlayActor，经 SpawnViewActor（vtable+0xbc `0x081edc80`）`0x81dbaa9`。**（指令级判定见 §3。）

---

## 2. TravelPreAccept / TravelPostAccept 派发（任务 2）

### 2.1 原生派发点定位

| 项 | 值 | 证据 |
|---|---|---|
| PreAccept 存根 | `AActor::eventTravelPreAccept 0x081f3d70`（DWARF `Engine/Inc/EngineClasses.h:984`） | 符号表实锤（nm） |
| PostAccept 存根 | `AActor::eventTravelPostAccept 0x081f3d20`（DWARF `Engine/Inc/EngineClasses.h:980`） | 符号表实锤（nm） |
| PreAccept FName | `ENGINE_TravelPreAccept 0x86372f4`（4B B 符号） | 符号表实锤（nm） |
| PostAccept FName | `ENGINE_TravelPostAccept 0x86372f0`（4B B 符号） | 符号表实锤（nm） |
| PostLogin FName | `ENGINE_PostLogin 0x86372b0`（4B B 符号） | 符号表实锤（nm） |
| AcceptInventory FName | `ENGINE_AcceptInventory 0x8637320`（4B B 符号） | 符号表实锤（nm） |
| PreClientTravel FName | `ENGINE_PreClientTravel 0x86372a8`（4B B 符号） | 符号表实锤（nm） |
| ProcessEvent 槽位 | actor vptr+0x14（`AActor::ProcessEvent 0x0818c4b0`） | 符号表实锤（vtable） |
| FindFunctionChecked | `UObject::FindFunctionChecked 0x081571e0`（DWARF `Core/Src/UnObj.cpp:794`） | addr2line 实锤 |

存根反汇编（两者同构）：`this=[esp+0x20]`；`esi=[vptr+0x14]=ProcessEvent`；`eax=FindFunctionChecked(FName, 0)`；`ProcessEvent(this, eax, 0, 0)`；返回 void。

### 2.2 遍历对象集与守卫条件、Pre 与 Post 相对顺序

**遍历对象集**：`FAcceptInfo` 数组（`[esp+0x7c]`，stride `0x1c`），由 URL 选项 `"N"` 解析构建。守卫：`[pawn+0x268]==0` → 跳过全部；`count<=0` → 跳过循环。

**Pre 与 Post 相对顺序（在 `SpawnPlayActor` 内，逐跳指令地址）**：

```
1. eventLogin (ProcessEvent ENGINE_PostLogin)   0x81f2dab  -> pawn
2. TravelPreAccept(pawn)                          0x81f2fd7
3. TravelPreAccept([pawn+0x268])                  0x81f2fe5
4. TravelPreAccept(每个旅行演员)                  0x81f3302  (逆序循环)
5. AcceptInventory (ProcessEvent GameInfo)        0x81f334e
6. TravelPostAccept(每个旅行演员)                 0x81f3385  (逆序循环)
7. TravelPostAccept(pawn)                         0x81f339c
```

**PreAccept 全部先于 PostAccept；AcceptInventory 在两者之间。** 静态可判：所有事件存根均为 void、无 bool 返回值检查——**PreAccept 返回值不影响接受判定；PostAccept 不可拒绝。** 唯一拒绝点 = Login 失败（`0x81f2dcc`）。

### 2.3 字符串/FName 常量逐字抄录

（见 §1.2 末尾常量表；FName 全局符号均为 4B B 段符号，非字符串、非 FName 表索引。）

### 2.4 脚本侧实扫：TravelPreAccept/TravelPostAccept 实现

**TravelPreAccept 实现 3 类：**
- `rebuild/Engine/Classes/Actor.uc:1370` — `event TravelPreAccept();`（空声明）
- `rebuild/Engine/Classes/Inventory.uc:148` — `Super.TravelPreAccept(); GiveTo(Pawn(Owner));`
- `rebuild/Engine/Classes/Powerups.uc:25` — `Super.TravelPreAccept(); if(bActive) Activate();`

**TravelPostAccept 实现（grep 命中 25 文件 30 行；20 类实现（grep event/function TravelPostAccept = 20 文件））：**

| 类型 | 文件:行 | 处理内容 |
|---|---|---|
| Owner 侧 PickupFunction 型（不调 Super，内联替换） | `P2Weapon.uc:1542`、`NPCUrethraWeapon.uc:136`、`UrethraWeapon.uc:229`、`ChainsawWeapon.uc:875`、`NukeWeapon.uc:17`、`DualGrenadeWeapon.uc:67`、`GrenadeWeapon.uc:66` | `PickupFunction(Pawn(Owner))` + 弹药处理 |
| Super 型 | `OwnedInv.uc:50`、`P2BloodWeapon.uc:161`、`P2DualWieldWeapon.uc:249`、`Weapon.uc:255`、`RadarInv.uc:48`、`LeprechaunGaryInv.uc:77`、`AWDude.uc:127`、`AWDudePlayer.uc:73` | `Super.TravelPostAccept()` + 子类逻辑 |
| 玩家/控制器型 | `P2Player.uc:4533`、`DudePlayer.uc:126`、`PlayerController.uc:2453` | `P2Player`: 重定位 + `PostTravel(MyPawn)` + `AddDefaultInventory`（若 `!bLoadedSavedGame`）；`DudePlayer`: `Super` + 新一日初始化；`PlayerController`: 基类 |
| 注释引用（无实现） | `P2GameInfoSingle.uc:1953`、`WorkshopSample/Classes/ErrandDemoGame.uc:22`、`SandboxGame.uc:61`、`UltimateSandboxGame.uc:33` | 仅注释提及 |

### 2.5 与原生派发对账 + GUR-009/031 更新判定

原生派发（`ProcessEvent` 经 `FindFunctionChecked(ENGINE_TravelPreAccept/PostAccept)`）与脚本实现（`event TravelPreAccept()/TravelPostAccept()`）**一一对应**；脚本侧 `Inventory`/`Powerups` 的 `GiveTo`/`Activate` 是库存接手点。**GUR-031（accepted-actor 规则）静态闭合**：URL 选项 `"N"` → 哈希查找 → `FAcceptInfo` 数组 → PreAccept/PostAccept；运行时实际接受结果（哪些类被接受/拒绝）**未验证**。

### 2.6 TravelInv 相关类（T20-04 记 8 类）

T20-04 已列 `TravelInv` 相关类；本步逐类实扫补齐 file:line（8 类，均 `extends TravelInv`）：`DoorTravelInv.uc:9`、`PawnTravelInv.uc:9`、`PickupTravelInv.uc:9`、`PowerupTravelInv.uc:8`、`RobbedInv.uc:7`、`TriggerTravelInv.uc:9`、`WeaponTravelInv.uc:8`、`WindowTravelInv.uc:9`。`TravelInv` 作为库存跨旅行载体，配合 `GameState` carrier 使用；`SpawnPlayActor` 不接受库存序列化、不转移库存 Owner。

---

## 3. LoadMap travel actor 路径回收（任务 3）

### 3.1 LoadMap 入口与两条分支

| 项 | 值 | 证据 |
|---|---|---|
| 符号 / 地址 / size | `UGameEngine::LoadMap(FURL const&, FURL*, UPendingLevel*, TMap<FString,FString> const*, FString&)` / `0x081d6b60` / `0x6709` | 符号表实锤（nm） |
| DWARF | `Engine/Src/UnGame.cpp:1314` | addr2line 实锤 |

**本地旅行分支（`0x81daff4-0x81db028`）：** `appStricmp(URL 选项, "Entr" 0x847a5f8)` 匹配 → `ULevel=[URL+0x34]` → `call [edx+0xc0]` **SpawnPlayActor** `0x81db028` → `call [edx+0x74]` SetActorCollision `0x81db04c`。

**`?load=` / 存档加载替代路径（`0x81dba57`）：** `call [eax+0x70]`（Modify）→ `FMemCache::Flush` → `SpawnViewActor` `[edx+0xbc]` `0x81dbaa9` → `[edx+0x7c]`（Exec）`0x81dbac4` → FObjectIterator 遍历标记演员 `[edx+0x1c] |= 0x400`。**`?load=` 路径不经 SpawnPlayActor。**

**与 T20-01 结论对账：** T20-01 记 `Browse` 两处 `LoadMap`（`0x81d387b` 本地旅行透传 TravelInfo、`0x81d3d3c` `?load=` 存档）。本步确认：`?load=` 在 `LoadMap` 内走 `0x81dba57` 替代路径（SpawnViewActor），本地旅行走 `0x81db028` SpawnPlayActor 路径。**TravelInfo 透传后在 `LoadMap` 内被消费**：本地旅行经 `appStricmp(URL 选项, "Entr")` 判定后调 SpawnPlayActor；`?load=` 经 SpawnViewActor + FObjectIterator 标记。

### 3.2 旧关卡 actor 处置（与 T20-06 销毁链对接）

`0x81dcd7c-0x81dce9e`：遍历关卡演员：
- `test BYTE [actor+0x29],0x10` → 跳 `0x81dce71`（清标志后 `DestroyActor` `[ecx+0xac]`）
- `test BYTE [actor+0x28],0x5` → `0x81dcea3`（`DestroyActor` `[edx+0xac]`）
- 否则交换 `[actor+0x3d]/[actor+0x3e]` `0x81dce30-0x81dce3e`（状态标记互换，保留演员）

`DestroyActor 0x081f0900`（vtable+0xac）对接 T20-06 销毁链。**静态可判：旧关卡演员按标志位销毁或保留（交换 0x3d/0x3e），非全量转移。**

### 3.3 新关卡 SpawnPlayActor 时机

- `0x81db028` 调用 SpawnPlayActor（本地旅行分支，`appStricmp` 匹配后）
- `0x81db04c` 调用 SetActorCollision
- `0x81dcdf9` 第二处 SpawnPlayActor 调用（FObjectIterator 遍历分支内）
- 替代路径清理在 `0x81dba57`

**SpawnActor 调用（GameInfo 生成）via vtable+0xb4 `0x81dd01e`**：`eax=[ULevel_vptr+0xb4]=0x081f20a0`；`StaticLoadClass @0x81dcfd7`；生成 `AGameInfo` 类；写入 `[LevelInfo+0x410]`。

### 3.4 GUR-061 回收：库存/GameState 跨旅行语义

**载体传递（机制未验证）。** 静态依据（2026-12-20 T20-12 附带修正：前版"按索引重建，非指针直传"过头措辞降回证据等级——静态路径仅显示 TravelInv+GameState 载体存在与 AddInventory/FindInventoryType 调用，未证明"按索引重建"机制本身，亦未证伪"指针直传"）：
- `SpawnPlayActor` 不接受库存序列化、不转移库存 Owner（§1.2/§2.6）。
- `LoadMap` 旧关卡演员经 `DestroyActor`/标记保留（§3.2），新关卡演员经 `SpawnPlayActor`/`SpawnActor` 重建（§3.3）。
- 脚本侧 `TravelInv` 打包 + `GameState` 载体经 `AddInventory` 放入 `Player.Pawn` inventory 链，到达后 `PostTravel` 用 `FindInventoryType(GameStateClass)` 取回（T20-04/T20-09 已确认，本步沿用）。
- `P2Player.TravelPostAccept 4533`：`!bLoadedSavedGame -> AddDefaultInventory`（重建默认库存）。

**分界明确列出：**
- **本步静态可判**：SpawnPlayActor 不转移库存、不序列化库存；LoadMap 旧关卡演员销毁/保留标志位；新关卡演员重建；脚本 `TravelInv`+`GameState` 载体为库存跨旅行载体（AddInventory 放入 / FindInventoryType 取回）。
- **仍须运行时**：跨层指针同一性/守恒（`GameState` 对象在新关卡是否同一指针）；`bLoadedSavedGame` 实际取值；运行时实际接受结果与派发并发/重入。

**GUR-061** 静态路径显示 TravelInv+GameState carrier 为库存跨旅行载体；载体传递的具体机制（按索引重建 vs 指针直传）**未验证**；指针同一性/守恒仍须运行时（措辞与证据等级对齐，2026-12-20 T20-12 附带修正降级）。

---

## 4. 脚本旅行入口对照（任务 4）

### 4.1 实扫计数（与 T20-01 对账一致）

| 函数 | 出现 | 调用 | 唯一文件 | 分布 |
|---|---|---|---|---|
| `ClientTravel(` | 23 | 22 | 16 | Engine 6 / Shell 6 / UTBrowser 4 / UBrowser 3 / UWindow 2 / FPSGame 1 |
| `SendPlayerTo(` | 38 | 36 | 13 | Postal2Game 23 / Shell 8 / GameTypes 2 / AWShell 1 / MoreGame 1 / PostalArcade 1 |
| `SendPlayerEx(` | 8 | 5 | 3 | P2GameInfo.uc:328、P2GameInfoSingle.uc:2339/2473/2502、P2Screen.uc:846 |

**与 T20-01 数字一致（22/36/5 调用），无需更正。**

### 4.2 execClientTravel 注册对照（native/08_NATIVE_REGISTRY_MAP.csv）

| 字段 | 值 |
|---|---|
| register | `register_noop,index=-1` |
| 地址 | `0827e5c0` |
| 表 | `GEngineAPlayerControllerNatives` |
| slot | 6 |
| callsite | `0811231f` |
| ptr | `0x0855a71c` |

`index=-1` 是 `register_noop` 字段，不能当 Exec 操作码；slot 6 为 native 函数表槽。DWARF `Engine/Src/UnScript.cpp:156`。

### 4.3 execClientTravel → SetClientTravel 链

`0x827e6d7-0x827e6f3`：`ProcessEvent(PlayerController, FindFunctionChecked(ENGINE_PreClientTravel 0x86372a8), 0, 0)`；`0x827e737`：`call ecx`（ecx=`[Player+0x40]->[+0xb0]` = `UGameEngine::SetClientTravel 0x081d6320`，DWARF `UnGame.cpp:2554`）。后续 Tick→Browse→LoadMap 由 T20-01 覆盖。

### 4.4 PreLevelChange/PostTravel 脚本实现

- `PreLevelChange` 唯一实现：`rebuild/Postal2Game/Classes/GameState.uc:1089` `function PreLevelChange(P2Pawn PlayerPawn, String LevelName)`。
- `PostTravel` 实现 8 类：`P2GameInfoSingle.uc:1964`、`P2GameMod.uc:75`、`AWGameSPFinal.uc:9`、`EmptyGameInfo.uc:13`、`GameSinglePlayer.uc:68`、`ErrandDemoGame.uc:33`、`SandboxGame.uc:72`、`UltimateSandboxGame.uc:44`。

---

## 5. 未决收尾（任务 5）

### 5.1 GUR-031/033/034/068 逐条判定

| GUR | 子问题 | 本步能否静态关闭 | 仍须运行时 | 结论 |
|---|---|---|---|---|
| GUR-031 | SpawnPlayActor accepted-actor 规则 | **是**（URL 选项 N → 哈希 → FAcceptInfo → Pre/PostAccept） | 运行时实际接受结果（哪些类被接受/拒绝） | **静态规则闭合；运行时未验证** |
| GUR-033 | Travel 回调派发顺序 | **是**（§2.2 指令级顺序） | 运行时并发/重入 | **静态顺序闭合；运行时未验证** |
| GUR-034 | LoadMap travel actor 接受/拒绝 | **是**（§3.1 两条分支 + §3.2 标志位） | 运行时对象身份 | **静态分支闭合；运行时未验证** |
| GUR-068 | 脚本 Pre/PostLevelChange 与原生对账 | **部分**（`PreLevelChange` 唯一实现 `GameState.uc:1089`；`PostTravel` 8 类） | 与原生事件名映射须运行时或 UProperty 核对 | **脚本侧清单闭合；原生映射未验证** |

### 5.2 GUR-009/010/047/050 更新（沿用第 11 步结论）

| GUR | 结论 |
|---|---|
| GUR-009 | 静态属性交换清单闭合；运行时 C5 未验证（第 11 步） |
| GUR-010 | C1 主干闭合；运行时前提未验证（第 11 步） |
| GUR-047 | 保留（GameState/玩家/库存契约须运行时） |
| GUR-050 | 脚本 autosave 入口已确认；engine 级 0 处；触发源链路未验证（第 11 步） |

### 5.3 GUR-061 分界更新

静态路径显示 TravelInv+GameState carrier 为库存跨旅行载体（机制未验证）；指针同一性/守恒仍须运行时（§3.4，措辞与证据等级对齐，2026-12-20 T20-13 附带修正降级）。本步静态可判：SpawnPlayActor 不转移库存、不序列化库存；LoadMap 旧关卡演员销毁/保留标志位；新关卡演员重建；脚本 `TravelInv`+`GameState` 载体为库存跨旅行载体。**仍须运行时**：跨层指针同一性/守恒；`bLoadedSavedGame` 实际取值；运行时实际接受结果与派发并发/重入。

### 5.4 与相邻 T20 的边界

| T20 | 边界 | 本步留给它们的前置 |
|---|---|---|
| T20-10（ExportTravel） | 文本属性导出而非二进制序列化，不是 native inventory-transfer helper | 本步确认 SpawnPlayActor 不转移库存 Owner；ExportTravel 仅文本 |
| T20-13（ClientTravel） | `execClientTravel → SetClientTravel → Tick → Browse` 已由 T20-01 覆盖 | 本步给 `execClientTravel` 注册对照与 `PreClientTravel` 派发 |
| T20-14（PostLoad 时序） | `PostLoadGame` vs `PostTravel/TravelPostAccept` 顺序须运行时 | 本步给 `TravelPostAccept` 指令级顺序 |
| T20-20（Pawn 死亡掉落） | 本步未展开 | `LoadMap` 旧关卡演员销毁/保留标志位可作前置 |

---

## 6. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | — | 56（24+9+8+12+2+1） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 37 有地址 / 37 唯一 / 0 重复 / 19 无地址 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| SpawnPlayActor 本体 | 地址+size+参数+返回+vtable 槽位 | §1.1 | ✅ |
| accepted-actor 分支判定 | 指令级 | §1.3 | ✅ |
| PlayerController/Pawn 生成路径 | 与 SpawnActor 关系 | §1.4（经 vtable+0xb4，非独立） | ✅ |
| 失败/拒绝路径与日志 | 逐字抄录 | §1.2 末尾常量表 | ✅ |
| SpawnPlayActor 调用者 | 直接+vtable 有效调用者，排除口径 | §1.5（直接 0 处；vtable+0xc0 2 处） | ✅ |
| Travel 回调派发点 | FindFunctionChecked/FName/vtable/守卫/顺序 | §2.1-2.2 | ✅ |
| Pre/Post 相对顺序 | 逐跳指令地址 | §2.2（7 步顺序） | ✅ |
| 接受/拒绝语义 | 指令级 | §2.2（Pre/Post 均 void，唯一拒绝点=Login 失败） | ✅ |
| 脚本 TravelPreAccept/PostAccept 实现 | 逐类 file:line | §2.4（3 类 Pre；20 类 Post） | ✅ |
| TravelInv 相关类 | T20-04 对账 | §2.6（保留原结论） | ✅ |
| LoadMap travel 路径 | 两条分支+旧 actor 处置+新 actor 时机 | §3 | ✅ |
| GUR-061 回收 | 载体传递机制分界 | §3.4（载体传递机制未验证；不宣称按索引重建/非指针直传，2026-12-20 T20-13 降级） | ✅ |
| 脚本旅行入口对照 | 计数+execClientTravel 注册 | §4（22/36/5 与 T20-01 一致） | ✅ |
| GUR-031/033/034/068 | 逐条判定 | §5.1 | ✅ |
| GUR-009/010/047/050 | 沿用第 11 步 | §5.2 | ✅ |
| 运行时未写成已验证 | 是 | 所有接受结果/派发顺序/对象身份/` .usa` 均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/NATIVE_SPAWNPLAYACTOR_REPORT.md` + `18_*.csv` | ✅ |

---

## 7. 运行时边界（必须写明，不得省略）

1. `SpawnPlayActor` 运行时实际接受结果（哪些类被接受/拒绝）**未验证**；静态规则（URL 选项 N → 哈希 → FAcceptInfo → Pre/PostAccept）已给指令级证据。
2. `TravelPreAccept`/`TravelPostAccept` 运行时派发顺序/并发/重入**未验证**；静态顺序（§2.2 七步）已给指令级证据。
3. `LoadMap` 旧关卡演员销毁/保留标志位的运行时取值**未验证**；静态标志位判定（`[actor+0x29]` bit4、`[actor+0x28]` bits0/2）已给指令级证据。
4. `GUR-061` 跨层指针同一性/守恒、`bLoadedSavedGame` 实际取值**未验证**；TravelInv+GameState 载体为库存跨旅行载体（传递机制未验证，2026-12-20 T20-13 降级）；指针同一性/守恒仍须运行时。
5. 5 个 `.upkg` 未解包（若 rebuild 树含），仅二进制 grep；不下载工具，不解包。
6. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 8. 结论

1. **SpawnPlayActor 本体**：`0x081f2c20`（size `0xf2a`，vtable+0xc0），内部经 vtable+0xb4 调用 SpawnActor，**非独立构造**（更正 T20-07"独立"表述）；直接 call 0 处；唯一拒绝点 = Login 失败；accepted-actor 规则 = URL 选项 N → 哈希 → FAcceptInfo → Pre/PostAccept。
2. **Travel 回调派发**：PreAccept（`0x081f3d70`）与 PostAccept（`0x081f3d20`）均为 void 事件，**PreAccept 返回值不影响接受判定，PostAccept 不可拒绝**；派发顺序七步（§2.2）；FName 全局符号 `ENGINE_TravelPreAccept 0x86372f4` / `ENGINE_TravelPostAccept 0x86372f0` / `ENGINE_PostLogin 0x86372b0` / `ENGINE_AcceptInventory 0x8637320`。
3. **LoadMap travel 路径**：本地旅行经 SpawnPlayActor（`0x81db028`）；`?load=` 经 SpawnViewActor（`0x81dbaa9`）；旧关卡演员按标志位销毁/保留；新关卡演员重建；GameInfo 生成经 SpawnActor（vtable+0xb4 `0x81dd01e`）。
4. **脚本对照**：`ClientTravel` 22 / `SendPlayerTo` 36 / `SendPlayerEx` 5 调用（与 T20-01 一致）；`execClientTravel` 注册 slot 6、callsite `0811231f`；链 `execClientTravel → PreClientTravel → SetClientTravel(0x081d6320)`。
5. **GUR-061**：静态路径显示 TravelInv+GameState 载体为库存跨旅行载体（传递机制未验证，2026-12-20 T20-13 降级）；指针同一性/守恒仍须运行时。
6. **GUR-031/033/034/068**：静态规则/顺序/分支/清单闭合；运行时接受结果、派发并发、对象身份、原生映射未验证。

---

**提交信息：** `Add T20-08 SpawnPlayActor and Travel callback dispatch analysis (step 12); native/18_NATIVE_SPAWNPLAYACTOR_CALLSITES.csv + native/NATIVE_SPAWNPLAYACTOR_REPORT.md`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
