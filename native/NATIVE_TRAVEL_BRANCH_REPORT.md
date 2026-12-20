# 第 7 步（T20-01）本地旅行分支与 `?load=` 地图解析（自包含）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `060bfb3f`（第 6 步 T20-18 Weapons/Combat token）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_TRAVEL_BRANCH_REPORT.md` + `native/13_NATIVE_TRAVEL_BRANCH_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；所有新增仅位于 `native/`。未运行游戏、未触碰 `.usa` 存档内容、未下载新工具。  
**证据等级：** `符号表实锤`（符号/地址/DWARF 类型与偏移直接给出）、`反汇编推断`（从 `.text` 指令序列推导）、`未验证`（须运行时观测，不得写成已验证）。**静态分支路径存在 ≠ 运行时实际选择。**

**CSV 对账（列语义写死，全表照用）：** `native/13_NATIVE_TRAVEL_BRANCH_CALLSITES.csv` 表头 1 行 + 数据行 **316 行**（272 行二进制（全部有地址）+ 44 行脚本分布/代表行），全表 **9 列**：`scope,target,address,file,line,argument,travel_inventory_relevant,evidence_level,note`。`address` 仅放无 `0x` 的 8 位小写十六进制地址（脚本行为空）；`file`/`line` 分列；含逗号字段已加引号；无 BOM；每个非空地址唯一且在 scope 内按执行顺序（地址升序）排列。

---

## 1. 执行摘要

1. **`UGameEngine::Browse`**（`0x081d31a0`，size `0xfc5`，至 `0x81d4165`，`UnGame.cpp:1079-1250`）四参 `(this, FURL URL, const TMap* TravelInfo, FString& Error)`，返回 bool（`ebx`）。全 ELF **直接 `call/jmp 0x081d31a0` = 0 处**；经 `UGameEngine` vtable `+0xd8` 间接调用的有效调用者 **8 处**（Init 2、Exec 4、Tick 2）。
2. Browse 内有**两处 `LoadMap` vcall**（engine vtable `+0xdc`，符号 `0x847cd84` → `0x081d6b60`）：`0x81d387b`（`IsLocalInternal()==true` 的本地旅行分支）与 `0x81d3d3c`（URL 带 `?load=` 的存档恢复分支）。两处传参不同、Error 处理不同，逐项核对见 §2.5。
3. **`FURL::IsInternal`**（`0x082ed720`，size `0x75`）只比较 `Protocol` 与 `FURL::DefaultProtocol`（`appStricmp`，大小写不敏感），不读 Host/Map/Port/Op/Portal/Valid；`FURL::IsLocalInternal`（`0x082ed7a0`，size `0x5b`）先调 IsInternal，为真再要求 `Host` FString count `<=1`（空或单字符）。`DefaultProtocol` 由 `FURL::StaticInit 0x082ed380` 从 `GConfig` 节 `"URL"` 键 `"Protocol"` 读取，**非硬编码**。
4. **`UGameEngine::LoadMap`**（`0x081d6b60`，size `0x6709`，至 `0x81dd269`，`UnGame.cpp:1314-2380`）六参 `(this, const FURL& URL, FURL* OutURL, UPendingLevel* Pending, const TMap* TravelInfo, FString& Error)`，返回 bool。直接 `call/jmp 0x081d6b60` = **0 处**，有效 vtable 调用者 **4 处**（Browse 2、Init 1、Tick 1）。
5. **URL→package 解析三条路径已核清**：① `Pending!=0`：`GetPackageLinker(entry+0x10,...)` + `VerifyLinker`，`StaticLoadObject(..., "MyLevel", filename=URL.Map, flags=0x1a)`；② URL 直载：`StaticLoadObject(..., filename=URL.Map, flags=1)`；③ `?load=` + `GRunningOS<6 || GRunningOS==10`：`Copy(URL.Map路径 -> LoadMe_%i.usa)` 后以 `LoadMe` 文件名加载（flags=1）。`?load=` 分支本身在 Browse 内，不在脚本 `SendPlayerEx`。
6. **PostLoadGame guard**：`[ebp-0x48bc]` 非零才遍历 GLevel actors 派发 `ENGINE_PostLoadGame`（`0x86371b4`）；随后统一调用的是 **`ULevel::DetailChange(int)` `0x081f5400`**（Level vtable `+0xe4`），**不是** engine vtable。guard 语义已定，精确 local 名 `NOT_VERIFIABLE`（GUR-062 边界维持）。
7. **脚本入口**（`rebuild/` 2331 个 `.uc`，剥离注释、声明与字符串外代码）：`ClientTravel(` 23 处/调用 22；`SendPlayerTo(` 38/36；`SendPlayerEx(` 8/5；`PreTravel(` 33/17；`PostTravel(` 25/13；`Travel(` 3/2；`Browse(` 2/1（UBrowser 脚本函数，与原生无关）；`LoadMap(` 0；`?load=` 2。`?load=` 链为纯脚本包装 + 原生 `execClientTravel → SetClientTravel → Tick → Browse → LoadMap`。
8. **GUR**：GUR-011、GUR-030 静态可闭；GUR-061 仅补构造点（inventory transfer 边界维持）；GUR-062 条件已定、local 名仍 `NOT_VERIFIABLE`；GUR-071 仍 runtime-only `PRESERVED`。

> **运行时边界：** 所有“实际选择哪条分支/是否成功/各事件运行时先后顺序”均为静态推断或未验证，不写成已验证。

---

## 2. `UGameEngine::Browse` 完整分支图

### 2.1 签名、参数、返回、守卫

| 项 | 值 | 证据 |
|---|---|---|
| 符号 / 地址 / 大小 | `_ZN11UGameEngine6BrowseE4FURLPK4TMapI7FStringS2_ERS2_` / `0x081d31a0` / `0xfc5` | 符号表实锤 |
| 参数 | `this [ebp+8]`；`FURL URL [ebp+0xc]`（值参）；`const TMap<FString,FString>* TravelInfo [ebp+0x10]`；`FString& Error [ebp+0x14]` | 反汇编推断（栈偏移来自 prologue 与调用点） |
| 返回 | bool，`ebx`；成功路径 `ebx=1` @`0x81d36b2`/`0x81d3f0d`，失败路径 `ebx=0` @`0x81d3376` | 反汇编推断 |
| 入口守卫 | `Error=""`（FArray 清为 `0x845d680` 空串，`0x81d31ce-0x81d3225`）；Unwind guard 压 `0x8479252`，计数 `0x85a9dc0`、数组 `0x85a1dc0` | 反汇编推断 |
| 全局对象 | `GLevel=[this+0x110]`、`GEntry=[this+0x114]`、`GPendingLevel=[this+0x118]`、`LastURL=[this+0x11c]`、`Client=[this+0x30]`、`[this+0x34]`（进度接口）、`GConfig=0x8598c44`、`GSys=0x8598c34`、`GFileManager=0x8557fe0`、`GIsClient=0x85941d8`、`GLog=0x8557ff4` | 符号表实锤 + 反汇编推断 |

### 2.2 伪代码（每条分支均给出目标地址）

```c
// UGameEngine::Browse(this, URL, TravelInfo, Error)  -- 0x081d31a0
LABEL_ENTRY:                                   // 0x81d31a0
  Error = ""; guard_push(0x8479252);
  if (suffix(URL.Map, ".unreal")) goto LABEL_LINK;   // 0x81d3236 -> 0x81d33c0
  // 非 .unreal：0x81d324b/0x81d3276 落入 LABEL_BROWSELOG
LABEL_BROWSELOG:                               // 0x81d327c
  Logf(GLog, "Browse: %s", URL.String(0));      // 0x81d3291 / 0x81d32c1
  if (URL.Valid == 0) goto LABEL_INVALIDURL;     // 0x81d32ce -> 0x81d32f1
  goto LABEL_OPTIONS;
LABEL_INVALIDURL:                              // 0x81d32f1
  Error = LocalizeError("InvalidUrl","Engine",0) + URL.String(0); // 0x81d3339
  goto LABEL_FALSE;                              // 0x81d3376
LABEL_LINK:                                    // 0x81d33c0
  Logf(GLog, "Link: %s", URL.Map);              // 0x81d33e3
  ok = GConfig->GetStr("Link","Server",&local,URL.Map); // vtable+0x14 @0x81d3440
  if (!ok) goto LABEL_INVALIDLINK;              // 0x81d3444 -> 0x81d34b8
  FURL parent(0,local,TRAVEL_Unknown) @0x81d3477; URL = parent @0x81d3483;
  goto LABEL_BROWSELOG;                          // 0x81d3498 -> 0x81d327c
LABEL_INVALIDLINK:                             // 0x81d34b8
  Error = LocalizeError("InvalidLink","Engine",0); // 0x81d34fe
  goto LABEL_FALSE;
LABEL_OPTIONS:
  if (URL.HasOption("failed"))  goto LABEL_ABORT; // 0x81d355b -> 0x81d3568
  if (URL.HasOption("entry"))   goto LABEL_ABORT; // 0x81d36e3 -> 0x81d3568
  if (URL.HasOption("disconnect")) goto LABEL_ABORT; // 0x81d36fb -> 0x81d3568
  if (URL.HasOption("pop"))     goto LABEL_POP;  // 0x81d3713 -> 0x81d3720
  if (URL.HasOption("restart")) goto LABEL_RESTART; // 0x81d3981 -> 0x81d398e
  if (URL.GetOption("load=","") != "") goto LABEL_LOADSAVE; // 0x81d3c3e -> 0x81d3c44
  goto LABEL_LOCAL;                              // 0x81d3823
LABEL_ABORT:                                   // 0x81d3568 (UnGame.cpp:1121-1143)
  Error = LocalizeError("AbortToEntry","Engine",0); Logf(...);
  if (GLevel != 0 && GLevel != GEntry) ResetLoaders(GLevel+0x18,1,0); // 0x81d35be / 0x81d35e3
  engine->vcall[+0xf4](this);                    // 0x81d35f3 (NotifyLevelChange)
  GLevel = GEntry; GLevelInfo->bPending = 0;     // 0x81d3605 / 0x81d3613
  assert(Client && Client->Client);               // 0x81d3642 -> pass 0x81d364d
  MatchViewportsToActors(Client, GLevel, URL);    // 0x81d3658
  if ([this+0x34] != 0) {                        // 0x81d3663
     p = engine->vcall[+0xbc](this); p->vcall[+0x7c]([this+0x34], p); // 0x81d366f / 0x81d3682
  }
  if (URL.HasOption("failed")) {                 // 0x81d368f
     if (GPendingLevel == 0) goto LABEL_CONNFAIL;  // 0x81d36a7 -> 0x81d39c8
     goto LABEL_TRUE;                             // 0x81d36ad
  }
  if (URL.HasOption("disconnect")) {             // 0x81d38a3
     if (GPendingLevel != 0) goto LABEL_TRUE;     // 0x81d38b9 -> 0x81d36ad
     Error = LocalizeError("Disconnected","Engine",0)
           + LocalizeError("ConnectLost","Engine",0);
     engine->vcall[+0xbc](this, Error.Printf("menu:error")); // 0x81d3952
  }
  goto LABEL_TRUE;
LABEL_CONNFAIL:                                 // 0x81d39c8
  Error = LocalizeError("ConnectionFailed","Engine",0);
  engine->vcall[+0xbc](this, Error.Printf("menu:error")); // 0x81d3a39
  goto LABEL_TRUE;
LABEL_POP:                                      // 0x81d3720 (UnGame.cpp:1145-1155)
  if (GLevel == 0 || GLevelInfo->SlotCount[+0x3d0] <= 0) goto LABEL_FALSE; // 0x81d3748 -> 0x81d396c/0x81d3967
  appSprintf(path, "%s/Game%i.usa", GSys->Path, SlotCount-1); // 0x81d37ad
  savedPortal = URL.Portal;                      // 0x81d37b5 (FString operator=)
  FURL popURL(&URL, path, TRAVEL_Relative) @0x81d37f4; URL = popURL @0x81d3800;
  URL.Portal = savedPortal;                      // 0x81d3817
  goto LABEL_LOCAL;
LABEL_RESTART:                                  // 0x81d398e
  URL = LastURL;                                // operator= @0x81d39bc ([this+0x11c] -> URL)
  goto LABEL_EPILOGUE_TRUE;                      // 0x81d39c1 -> 0x81d381c
LABEL_LOADSAVE:                                 // 0x81d3c44 (UnGame.cpp:1167-1202)
  n = appAtoi(load=); appSprintf(buf,"%s\\Save%i.usa?load",GSys->Path,n); // 0x81d3ca5
  FURL tmp(&LastURL, buf, TRAVEL_Relative) @0x81d3cf3;
  FURL copy(tmp) @0x81d3d0d;
  if (!engine->vcall[+0xdc](this,tmp,&copy,0,0,Error)) goto LABEL_FALSE; // 0x81d3d3c / 0x81d3d42 -> 0x81d3fda
  URL = copy @0x81d3d51;
  for (i=0; i<GLevelInfo->SlotCount; i++)            // 0x81d3e24 / 0x81d3e2a
      Copy(Save%i%i.usa, Game%i.usa)              // 0x81d3e0d
  for (i=SlotCount; FileSize(Game%i.usa)>0; i++)   // 0x81d3ee5 / 0x81d3ee9
      Delete(Game%i.usa);                        // 0x81d3e6e
  LastURL = GLevel->URL;                          // 0x81d3f08
  goto LABEL_TRUE;                               // 0x81d3f0d
LABEL_LOCAL:                                    // 0x81d3823
  if (URL.IsLocalInternal())                      // 0x81d3826
      goto LABEL_LOCAL_LOADMAP;                   // true -> 0x81d3833
  goto LABEL_ISINTERNAL_1;                       // false -> 0x81d3a48
LABEL_LOCAL_LOADMAP:                            // 0x81d3833 (UnGame.cpp:1213)
  ebx = engine->vcall[+0xdc](this,URL,&URL,0,TravelInfo,Error) ? 1 : 0; // 0x81d387b / 0x81d3888
  goto LABEL_EPILOGUE;
LABEL_ISINTERNAL_1:                            // 0x81d3a48
  bool in = URL.IsInternal();                     // 0x81d3a4b
  if (in && GIsClient != 0) goto LABEL_PENDING;   // 0x81d3a52 / 0x81d3a60
  goto LABEL_ISINTERNAL_2;                       // 0x81d3bbf
LABEL_PENDING:                                  // 0x81d3a66 (UnGame.cpp:1220-1227)
  if (GPendingLevel != 0) engine->vcall[+0xe4](this); // 0x81d3a9d
  GetTransientPackage(); lazy UNetPendingLevel::StaticClass @0x81d3fe8/0x81d3ff2;
  obj = StaticAllocateObject(...) @0x81d3af0;
  pending = new UNetPendingLevel(this,URL) @0x81d3b05; GPendingLevel = pending @0x81d3b0d;
  // T20-02 指令级更正：0x81d3b13 读 [pending+0x3c](Driver)，0x81d3b16 test，0x81d3b18 jne -> 0x81d3376
  // Driver!=0 -> 直接返回 false（不销毁 pending）；Driver==0 才继续构造 Error 文本
  if (pending->Driver != 0) goto LABEL_FALSE;       // 0x81d3b13/0x81d3b16 -> 0x81d3b18 -> 0x81d3376
  // Error FString.data=[pending+0x9c]/count=[pending+0xa0]；count==0 用空串 0x845d680 (0x81d3b2b/33/35)
  Error = FString::Printf("menu:error", pending->Error);
  engine->vcall[+0xbc](this,"Networking Failed",Error); // 0x81d3b8e
  if (GPendingLevel != 0) { pending->vcall[+0x10](); GPendingLevel = 0; } // 0x81d3baa / 0x81d3bba
  goto LABEL_FALSE;
LABEL_ISINTERNAL_2:                             // 0x81d3bbf
  if (!URL.IsInternal()) goto LABEL_EXTERNAL;     // 0x81d3bc2 -> false 0x81d3f41
  Error = LocalizeError("ServerOpen","Engine",0);  // 0x81d3c05
  goto LABEL_FALSE;
LABEL_EXTERNAL:                                 // 0x81d3f41
  Client->Viewport[0]->vcall[+0x6c]("ENDFULLSCREEN"); // 0x81d3f82
  appLaunchURL(URL.String(0), "", Error);        // 0x81d3fc8
  goto LABEL_FALSE;
LABEL_TRUE:   ebx=1; goto LABEL_EPILOGUE;         // 0x81d36b2 / 0x81d3f0d
LABEL_FALSE:  ebx=0; goto LABEL_EPILOGUE;         // 0x81d337b
LABEL_EPILOGUE: guard_pop; return ebx;           // 0x81d3380 -> 0x81d3391 ret
// 异常清理 0x81d4001-0x81d4160：仅 FString/FURL 析构、guard 递减、_Unwind_Resume(0x810aed0)
```

分支目标逐条对照见 CSV `binary_native_Browse_branch` scope（28 行，地址升序）。`failed`/`entry`/`disconnect` 三个 `HasOption` 调用点（CSV `binary_native_FURL_HasOption` scope）汇合到同一 `0x81d3568`，**同一检查不重复计数**。

### 2.3 错误路径与结果汇总

| 错误情形 | 触发条件 | 处理 | 返回 | 地址 |
|---|---|---|---|---|
| `InvalidUrl` | `URL.Valid==0` | LocalizeError + Printf 写 Error | false | `0x81d32f1`→`0x81d3376` |
| `InvalidLink` | `.unreal` 后缀但 `GConfig("Link","Server")` 失败 | LocalizeError 写 Error | false | `0x81d34b8`→`0x81d3376` |
| `AbortToEntry` + `ConnectionFailed` | failed/entry/disconnect 且 pending==0 | LocalizeError + engine `+0xbc` 报 `menu:error`；**返回 true**（`ebx=1` @`0x81d36b2`） | **true** | `0x81d3568`/`0x81d39c8`/`0x81d36b2` |
| `Disconnected`+`ConnectLost` | disconnect 且 pending==0 | 同上 | false | `0x81d38e0` |
| `Networking Failed` | pending 创建后 **`pending->Driver([pending+0x3c])==0`**（`0x81d3b13`-`0x81d3b18` 实扫；非 0 则直接返回 false 不销毁） | Error 文本非空取 `[pending+0x9c]`、空取 `0x845d680`；LocalizeError + engine `+0xbc`；销毁 pending | false | `0x81d3b73`/`0x81d3baa` |
| `ServerOpen` | 第二次 `IsInternal()==true` | LocalizeError 写 Error | false | `0x81d3c05` |
| 外部 URL | `!IsInternal()` | `ENDFULLSCREEN` + `appLaunchURL` | false | `0x81d3f41`-`0x81d3fd0` |
| `?load=` LoadMap 失败 | vtable `+0xdc` 返回 0 | 直接返回 | false | `0x81d3d42`→`0x81d3fda` |

> **T20-02 修正：** AbortToEntry/ConnectionFailed 分支在 `0x81d36b2` 设 `ebx=1` 后跳 `0x81d3380` 返回 **true**（与 §2.2 伪代码 `LABEL_TRUE` 一致）；上表原写 false 已更正。
| pending 已存在/失败已有 pending | failed/disconnect 且 pending!=0 | 不改 Error | true | `0x81d36ad` |

### 2.4 Pending-level 全部构造点（与本步相关）

| 对象 | 构造函数（地址） | 调用点 | 计数 | 前置/写入 |
|---|---|---|---|---|
| `UNetPendingLevel` | `0x0830c8b0` | Browse `0x81d3b05` | **1** | `StaticAllocateObject @0x81d3af0`；`GPendingLevel=[this+0x118] @0x81d3b0d`；懒初始化 `GetPrivateStaticClassUNetPendingLevel @0x81d3fe8`/`InitializePrivateStaticClass @0x81d3ff2` 写 `ds:0x8741d44` |
| `UDemoPlayPendingLevel` | `0x08302f10` | `ULevel::Exec 0x81f7a87` | **1** | demo 播放路径，非本地旅行 |
| `UPendingLevel`（基类） | `0x0830bf90` | `UDemoPlayPendingLevel` ctor 内 `0x08302f2c` | **1** | 同上 demo 路径；**T20-02 实扫更正**：`UPendingLevel`/`UNetPendingLevel` ctor 均调 `ULevelBase::ULevelBase @0x81f7330`，仅 `UDemoPlayPendingLevel` ctor 调 `UPendingLevel::UPendingLevel` |
| `UNetPendingLevel::InternalConstructor 0x0830df30` | — | 仅函数指针立即数 `0x0830df30 @0x0830c361` | **0 直接 call** | 未验证其运行时调用方式 |
| `UDemoPlayPendingLevel::InternalConstructor 0x08303700` | — | 仅函数指针立即数 `0x08303700 @0x08302cf1` | **0 直接 call** | 同上 |

> 因此 **pending-level 构造点仅两处**（Browse 的 `UNetPendingLevel`；`ULevel::Exec` demo 链的 `UDemoPlayPendingLevel`→`UPendingLevel`）。`Vtable` 槽 `UNetPendingLevel +0x10 D0=0x830e170`、`+0x74 GetDriver=0x830dee0`、`+0x84 NotifyAcceptedConnection=0x830bb30`、`+0xf0` 空；`UDemoPlayPendingLevel +0x10=0x8303670`、`+0x74=0x83034e0`、`+0x84=0x8303460`；`UPendingLevel +0x10=0x8303570`、`+0xf0=0x81f45c0`（符号表实锤）。

### 2.5 两处 `LoadMap` callsite 核对（核心）

| # | 地址 | 所在分支 | 参数（`this,URL,OutURL,Pending,TravelInfo,Error`） | 成功后 | 失败后 | 证据 |
|---|---|---|---|---|---|
| 1 | `0x81d387b` | `URL.IsLocalInternal()==true`（本地内部 URL） | `this, URL（原 FURL）, &URL（原地回写）, 0, [ebp+0x10]（TravelInfo）, [ebp+0x14]（Error）` | `test eax,eax; setne bl` @`0x81d3888` 作返回值 | `ebx=0`，继续 epilogue | 反汇编推断 |
| 2 | `0x81d3d3c` | `GetOption("load=","")` 非空（存档恢复） | `this, tmp（Save%i.usa?load 构造的 FURL @0x81d3cf3）, &copy（copy-ctor @0x81d3d0d）, 0, 0, Error` | `URL=copy` @`0x81d3d51`，随后复制/清理 `.usa` 文件、`LastURL=GLevel+0x44` @`0x81d3f08`，返回 true @`0x81d3f0d` | `ebx=0` 直接返回 false @`0x81d3fda` | 反汇编推断 |

- 两处均通过 **engine vtable `+0xdc`** 调用；slot 项地址 `0x847cd84`（`UGameEngine` vtable `0x847cca0`，vptr=符号+8，槽地址=符号+8+slot），槽值 `0x081d6b60`（符号表实锤）。
- 两处的 **Pending 均为 0**，因此走 LoadMap 的 URL 直载路径；`TravelInfo` 只在本地旅行分支透传。
- **未验证：** 运行时到底进入哪一处取决于会话 URL 的 `IsLocalInternal()`/`?load=` 选项；不能静态断言某次会话选哪条（GUR-071 边界）。

---

## 3. `FURL::IsInternal` / `IsLocalInternal` 逐条差异

### 3.1 两函数对照

| 维度 | `IsInternal 0x082ed720`（size `0x75`） | `IsLocalInternal 0x082ed7a0`（size `0x5b`） |
|---|---|---|
| 入口 guard 串 | `0x84990ba` "FURL::IsInternal"（压入 `0x85a1dc0`）@`0x82ed73b` | `0x84990cb` "FURL::IsLocalInternal" @`0x82ed7bc` |
| 第一步 | 读 `this->Protocol`（data `[this]`，count `[this+4]`；count==0 用空串 `0x845d680`）@`0x82ed746`-`0x82ed765` | `call IsInternal` @`0x82ed7ca`；假 → `return 0`（`je 0x82ed7e0` @`0x82ed7d5`） |
| 核心判定 | `appStricmp(Protocol.data, FURL::DefaultProtocol.data)` @`0x82ed76e`；`test eax,eax; sete al` @`0x82ed77a` | 真时 `cmp DWORD [ebx+0x10],1; setbe al` @`0x82ed7d9`（Host FString count ≤1） |
| 读取字段 | 仅 `Protocol` | `Protocol`（经 IsInternal）+ `Host.count`（`[this+0x10]`） |
| 不读字段 | Host / Map / Port / Op / Portal / Valid | Map / Port / Op / Portal / Valid；Host **只检查长度**，不比较内容 |
| 返回 | bool（相等为真） | bool（IsInternal 真且 Host 空或单字符） |
| Unwind | `0x82ed786` | `0x82ed7ec` |

直接调用点计数（全 ELF，符号表实锤 + 反汇编推断）：`IsInternal` **5 处** = Browse `0x81d3a4b`、`0x81d3bc2`；IsLocalInternal 内 `0x82ed7ca`；FURL ctor 内 `0x82eed0f`、`0x82ef006`。`IsLocalInternal` **1 处** = Browse `0x81d3826`。

### 3.2 FURL 字段偏移（DWARF 实锤，`byte_size=68`）

| 字段 | 偏移 | 类型 | 指令中的用法 |
|---|---:|---|---|
| `Protocol` | `0x0` | FString（data+0/count+4/max+8，12B） | IsInternal `[this]`/`[this+4]` |
| `Host` | `0xc` | FString | IsLocalInternal `[this+0x10]` = Host.count |
| `Port` | `0x18` | int | URL 构造/字符串化 |
| `Map` | `0x1c` | FString | `[URL+0x1c]` data、`[URL+0x20]` count（Browse `.unreal` 检查、LoadMap filename） |
| `Op` | `0x28` | **`TArray<FString>`（12B，DWARF `0x361f`）**：data `[+0x28]`、count `[+0x2c]`、max `[+0x30]`，元素 stride `0xc` | HasOption/GetOption/AddOption 遍历；LoadMap `GAME=` 拼接同样遍历此数组 |
| `Portal` | `0x34` | FString | `[URL+0x34]` data、`[URL+0x38]` count（Browse `pop` 保存/恢复） |
| `Valid` | `0x40` | bool | Browse `[URL+0x40]==0` → `InvalidUrl` |

### 3.3 字符串常量与 DefaultProtocol 来源

| 地址 | 值 | 用途 |
|---|---|---|
| `0x847312e` | `"URL"` | GConfig 节名（`FURL::StaticInit`） |
| `0x8498fa4` / `0x8499174` | `"Protocol"` / `"ProtocolDescription"` | GConfig 键名（`call [vtable+0x14]` @`0x82ed3c4`/`0x82ed3f9`） |
| `0x8741c8c` / `0x8741c90` | `FURL::DefaultProtocol` data/count | IsInternal 比较对象（非硬编码） |
| `0x8741c80` | `FURL::DefaultProtocolDescription` | 配置读取 |
| `0x84990ba` / `0x84990cb` | `"FURL::IsInternal"` / `"FURL::IsLocalInternal"` | guard 串（窄串） |
| `0x845d680` | 空 FString | count==0 时的替代 data |

---

## 4. `UGameEngine::LoadMap` 本体与 URL→package 解析

### 4.1 签名与关键全局

`(this [ebp+8], const FURL& URL [ebp+0xc], FURL* OutURL [ebp+0x10], UPendingLevel* Pending [ebp+0x14], const TMap* TravelInfo [ebp+0x18], FString& Error [ebp+0x1c])`，返回 bool（`ebx`）。`UnGame.cpp:1314-2380`。

关键栈槽（**多次复用，禁写单一 local 名**）：`[ebp-0x48bc]`（Pending 包计数→首个 linker/outer→诊断计数→`0x81dcf3a` 置 1 / `0x81dc717` 清 0→PostLoadGame guard）；`[ebp-0x48c8]` = `ALevelInfo*`；`[ebp-0x48cc]` = Pending 宿主对象；`[ebp-0x4018]` = URL.Map 复制目标；`[ebp-0x2018]` = `LoadMe_%i.usa` 缓冲。

### 4.2 URL→package 三条解析路径（核心）

| 路径 | 条件 | package/linker 解析 | `StaticLoadObject` 参数 | 证据 |
|---|---|---|---|---|
| **A. Pending 约束加载** | `Pending!=0`（非本地/网络，`0x81d6ddc`） | 遍历 `[Pending+0x28]`（stride `0x44`）：`entry+0x10` 包名、`entry+0x14` FGuid*；`GetPackageLinker(entry+0x10,0,0x9a,0,entry+0x14)` @`0x81d6e75` → `entry+0xc`；`VerifyLinker` @`0x81d6eb0`；`[array+0x10]` → `[ebp-0x48bc]` outer | `StaticLoadObject(ULevel::StaticClass(), outer=[ebp-0x48bc], "MyLevel", filename=URL.Map, flags=**0x1a**)` @`0x81d6f2a` | 反汇编推断 |
| **B. URL 直载** | `Pending==0` 且（非 `?load=` 或 `GRunningOS∉{<6,10}`） | 不查 linker；`ebx=URL.Map`（空用 `0x845d680`） | `StaticLoadObject(..., outer=[URL+0x20]（URL.Map.count 位置作 outer，异常；粗细未定，标未验证）, "MyLevel", filename=URL.Map, flags=**1**)` @`0x81d732d` | 反汇编推断 |
| **C. `?load=` OS 复制加载** | `Pending==0` 且 `URL.HasOption("load")` 且 `GRunningOS<6 || ==10`（`cmp eax,0xa` + CF @`0x81d7147`） | `appSprintf(URL.Map路径)` @`0x81d7199`；`appSprintf("LoadMe_%i.usa")` @`0x81d71ad`；`FileSize`(vptr+0xc)/`Delete`(+0x10) 重试；`Copy`(vptr+0x14) @`0x81d7219`；`Logf("Copying '%s' to '%s'")` @`0x81d71f6` | `StaticLoadObject(..., filename=LoadMe, flags=**1**)` @`0x81d7294`；成功后 `0x85640f0=0`、`GLevel=eax` @`0x81d7346` | 反汇编推断 |

- `FFileManagerUnix` vtable `0x8456820`：`+0xc` = `FFileManagerGeneric::FileSize 0x811bf10`、`+0x10` = `FFileManagerUnix::Delete 0x811ffa0`、`+0x14` = `FFileManagerGeneric::Copy 0x811bfa0`（符号表实锤）。
- 其余 `GRunningOS` 值走 B 路径（直接 URL），不做文件复制；运行时实际 OS 值未验证。
- **失败/异常路径：** `BeginLoad @0x81d6e18`；catch `0x81da41b-0x81da5a0` 内 `EndLoad @0x81da425`、写 `*Error=异常文本`、按 Pending 状态条件 `engine +0xbc` 报 `LocalizeError("UrlFailed","Core",0)`、`ResetLoaders @0x81da50b`，最终 `ebx=0` @`0x81da51f` 返回 false。

### 4.3 `GAME=` 选项串与进度/游戏类

- `0x81db356-0x81db3a7` 初始化缓冲；`line 1933` 遍历 `URL.Op`（TArray<FString>，data `[URL+0x28]`/count `[URL+0x2c]`/stride `0xc`）：`appStrcat(out,"?" 0x847abe8)` @`0x81db3ee`，两次 `appStrcat(option key/data)` @`0x81db416`/`0x81db44e` 前；循环尾 `0x81db453`。
- 每次迭代 `Parse("GAME=" 0x847abec, out, 0x100)` @`0x81db44e`（全 ELF `appParse 0x8146c10` 共 23 处，LoadMap 仅此 1 处）。
- `IsServer()` + `LevelInfo[+0x410]==0` → `StaticLoadClass("ini:Engine.Engine.DefaultGame"/DefaultServerGame)` @`0x81dcfd7`/`0x81dd255`；否则复用已有 GameInfo。
- `HasOption("Listen")` + pending!=0 → assert + 销毁 pending @`0x81db517-0x81db53b`；`ULevel::Listen` @`0x81db57b`（调用点 `0x81db5c5` 为错误处理），失败写 `ServerListen` 错误。

### 4.4 PostLoadGame guard 与 `ULevel::DetailChange`

1. **前置对称事件**：`URL.HasOption("load")` 真 → 遍历 GLevel actors 调 `FindFunctionChecked(ENGINE_PreLoadGame 0x86371a8)` + `ProcessEvent` @`0x81d6bed-0x81d6c09`，进度表改 `ProgressBarPhases_LoadSaved 0x855abe0`；假 → `ProgressBarPhases_LoadMap 0x855ac40` @`0x81d6c26`。
2. **guard 设置**：`test BYTE [LevelInfo+0x36c],0x4` @`0x81db676`。置位 → `0x81dcf20`：`GLevel=[engine+0x110]`、把 `LevelInfo[+0x2c4]` 以 `fld/fstp` 拷到 `GLevel+0xd0`、`[ebp-0x48bc]=1` @`0x81dcf3a`、`jmp 0x81dc728`（跳过 FixUpLevel）。未置位 → `FixUpLevel` 流程，末尾 `[ebp-0x48bc]=0` @`0x81dc717`，同时 `LevelInfo[+0x36c] &= 0x7f` @`0x81dc721`，汇入 `0x81dc728`。
3. **guard 读取**：`ecx=[ebp-0x48bc]` @`0x81dca8d`，`test ecx,ecx` @`0x81dca9e`；为 0 → `0x81dcbc4`（`eax=GLevel`，跳过 sweep）；非 0 → `0x81dcaa6` 遍历 GLevel actors（`[GLevel+0x2c]`/`[+0x30]`），跳 null，对每 actor 取 vptr `+0x14` = `ProcessEvent`，`FindFunctionChecked(ENGINE_PostLoadGame 0x86371b4,0)` @`0x81dcada`，`call actor->vtable[+0x14](actor, fn, 0, 0)` @`0x81dcaf6`。
4. **统一后续（line 2353）**：`GLevel` → `edx=(BYTE[LevelInfo+0x36c]>>4)&1` @`0x81dcb13`；`call [ecx+0xe4](GLevel, edx)` @`0x81dcb27`。该槽属于 **`ULevel` vtable `0x8482920`，`+0xe4` = `ULevel::DetailChange(int) 0x081f5400`**，不是 engine vtable（符号表实锤）。
5. **收尾**：`LastURL=URL` @`0x81dcb5e`；`GIsClient==0` → 返回 true @`0x81dcb73`；非 0 → 7 次 `FURL::SaveURLConfig(URL, "DefaultPlayer", key, "User")`，key 依次 `Name 0x8464aa2`、`Team 0x846b60a`、`Class 0x84571b2`、`Skin 0x846ae1e`、`Face 0x847ac12`、`Voice 0x847ac1c`、`OverrideClass 0x847ac28`（`0x81dcc32`-`0x81dcd04`），再返回 true。
6. **GUR-062 边界**：guard 条件与语义已定；`[ebp-0x48bc]` 在 DWARF 中 `bLoadedSavedGame`/`MapParent` location 重叠，精确 local 名 `NOT_VERIFIABLE`（未验证），权威登记不改。

---

## 5. Browse / LoadMap 调用者计数与 slot 扫描排除

### 5.1 计数总表（全表统一口径）

| 目标 | 直接 `call/jmp` | 有效 vtable 间接调用者 | 分布 | 证据 |
|---|---:|---:|---|---|
| `UGameEngine::Browse 0x081d31a0` | **0** | **8** | Init 2 / Exec 4 / Tick 2 | 符号表实锤 + 反汇编推断 |
| `UGameEngine::LoadMap 0x081d6b60` | **0** | **4** | Browse 2 / Init 1 / Tick 1 | 同上 |

### 5.2 Browse 有效调用者（8 处）

| # | 调用点 | 所在函数 | 槽加载 |
|---:|---|---|---|
| 1 | `0x81d4517` | `UGameEngine::Init()` | `mov ebp,[eax+0xd8]` @`0x81d44e7` |
| 2 | `0x81d495d` | `UGameEngine::Init()` | `mov edi,[eax+0xd8]` @`0x81d491d` |
| 3 | `0x81d51f2` | `UGameEngine::Exec()` | `mov eax,[eax+0xd8]`（engine vptr in ebx） |
| 4 | `0x81d538d` | `UGameEngine::Exec()` | 同上 |
| 其余 4 处 | `0x81d5682`、`0x81d58f7`（Exec 另 2）；`0x81dd631`、`0x81ddb25`（Tick 2） | 见 CSV |

> 示例表 4 处 + 其余 4 处 = **8 处**（与 §5.1 一致）。

### 5.3 LoadMap 有效调用者（4 处）

| # | 调用点 | 所在函数 / 分支 |
|---:|---|---|
| 1 | `0x81d387b` | Browse / `IsLocalInternal` 真分支 |
| 2 | `0x81d3d3c` | Browse / `?load=` 分支 |
| 3 | `0x81d438b` | `UGameEngine::Init()`（`mov edi,[eax+0xdc]` @`0x81d4342` → `call edi`） |
| 4 | `0x81ddc52` | `UGameEngine::Tick(float)`（`call [edx+0xdc]`） |

### 5.4 slot 原始扫描与排除（防止把别的类槽算进来）

- `UGameEngine` vtable `0x847cca0`：`+0xd8` → Browse `0x081d31a0`（项 `0x847cd80`）；`+0xdc` → LoadMap `0x081d6b60`（项 `0x847cd84`）。vptr=符号+8，槽地址=符号+8+slot（符号表实锤）。
- **slot `+0xdc` 全扫 15 处**：有效 engine 对象调用 **4**（即 §5.3），其余 **11 处排除**（CSV `binary_native_slot_dc_excluded` scope 逐条列出）：`ULevel::SinglePointCheck 0x81ed2db`、`ULevel::EncroachingWorldGeometry 0x81ed4de`、`APawn::SetZone 0x81f1963`、`AActor::Tick 0x81fc485`、`APawn::physLadder` 4 处（`0x8242b6f`/`0x8242f12`/`0x824338b`/`0x8243420`）、`UReachSpec::PlaceScout 0x824a761`、`USkeletalMeshInstance::IsAnimTweening 0x8285819`、`AFPSPawn::Tick 0x8355485`。**4 + 11 = 15。**
- **slot `+0xd8` 全扫 127 处**：有效 engine 对象调用 **8**（即 §5.2），其余 **119 处排除**（其它类 vtable/结构字段）。示例表：

| 排除类别（非 engine 对象） | 原始命中数 |
|---|---:|
| `APawn::CheckForLedges` | 13 |
| `APawn::Pick3DWallAdjust` | 12 |
| `APawn::PickWallAdjust` | 8 |
| `FPathBuilder::createPaths` | 7 |
| `APlayerController::execFindStairRotation` | 5 |
| `ADecoration::processLanded` | 5 |
| `AController::execPickTarget` | 4 |
| `AController::LineOfSightTo` | 4 |
| 示例合计 | **58** |
| 其余 61 处（`ULevel::CheckSlice`、`IsAudibleAt`、`UParticleEmitter::UpdateParticles`、`FPathBuilder::*` 等，见 scan_results.json） | **61** |
| 排除总数 | **119** |

> 示例 58 + 其余 61 = **119**；有效 8 + 排除 119 = 原始 **127**（与全扫一致）。

- 直接调用（无 direct call/jmp，仅 vtable 间接）的另有：`ULevel::DetailChange 0x81f5400`（`+0xe4`）、`IsServer 0x81f4580`（`+0xa0`）、`Listen 0x81f7fa0`（`+0x9c`）、`CleanupDestroyed 0x81eb610`（`+0xb0`）、`DestroyActor 0x81f0900`（`+0xac`）、`AActor::ProcessEvent 0x818c4b0`（`+0x14`）、`ULevel::SpawnPlayActor 0x81f2c20`——各 **0 处**（符号表实锤 + 全文扫描）。

### 5.5 其它 helper callsite 计数（LoadMap/Browse 相关摘录）

| helper | 全 ELF 直接 call 数 | 其中 LoadMap / Browse | 证据 |
|---|---:|---|---|
| `FURL` ctor `0x082ee500` | 17 | Browse 3 | 符号表实锤 + 反汇编推断 |
| `FURL` copy-ctor `0x081e0820` | 6 | Browse 1 / LoadMap 1 | 同上 |
| `FURL::operator=` `0x081e0590` | 13 | Browse 5 / LoadMap 2 | 同上 |
| `FURL::SaveURLConfig 0x082ed9e0` | 8 | LoadMap 7（另 execUpdateURL 1） | 同上 |
| `FURL::HasOption 0x082edaf0` | 23 | Browse 7 / LoadMap 9 / 其它 7 | 同上 |
| `FURL::GetOption 0x082edba0` | 5 | Browse 1 / LoadMap 1 | 同上 |
| `FURL::AddOption 0x082ed800` | 5 | LoadMap 1 | 同上 |
| `FURL::LoadURLConfig 0x082ed930` | 2 | 0（Init 1 / execGetDefaultURL 1） | 同上 |
| `FURL(wchar_t*) ctor 0x082ee340` | 18 | 0 | 同上 |
| `StaticLoadObject 0x0815b270` | 11 | LoadMap 3 | 同上 |
| `GetPackageLinker 0x815a8a0` | 5 | LoadMap 1 | 同上 |
| `VerifyLinker 0x8151a40` | 1 | LoadMap 1（唯一调用点 `0x81d6eb0`） | 同上 |
| `BeginLoad 0x8151a90` | 6 | LoadMap 1 | 同上 |
| `EndLoad 0x8151b70` | 9 | LoadMap 2 | 同上 |
| `ResetLoaders 0x81573e0` | 5 | Browse 1 / LoadMap 2 | 同上 |
| `appParse 0x8146c10` | 23 | LoadMap 1（`GAME=`） | 同上 |

> `HasOption` 正式口径为 **Browse 7**（`0x81d355b`、`0x81d368f`、`0x81d36e3`、`0x81d36fb`、`0x81d3713`、`0x81d38a3`、`0x81d3981`）+ **LoadMap 9**（`0x81d6bab`、`0x81d6d34`、`0x81d70de`、`0x81d7121`、`0x81dada4`、`0x81db4c0`、`0x81dc183`、`0x81dc1a1`、`0x81dc1d4`）+ 其它 7（UViewport 2、UNetConnection 1、UDemoRecDriver 4）= **23**，与全表一致。

---

## 6. 脚本入口 grep 分布与代表 `file:line`

口径：`rebuild/` 下 `*.uc`（2,331 文件），剥离 `//` 注释、函数/事件声明与字符串外文本；结果保存于 `/tmp/opencode/step7/script_details.json`。证据等级：脚本源码（行为未动态验证）。

| 入口 | all | 可执行 calls | 声明 | 调用文件数 | 按包分布（calls） | 代表 `file:line` |
|---|---:|---:|---:|---:|---|---|
| `ClientTravel(` | 23 | 22 | 1 | 16 | Engine 6、Shell 6、UTBrowser 4、UBrowser 3、UWindow 2、FPSGame 1 | `Engine/Classes/Admin.uc:43`、`Engine/Classes/GameInfo.uc:616/1359`、`Engine/Classes/PlayerController.uc:1935/1941/1974`（1974 = `"?load=9"`） |
| `SendPlayerTo(` | 38 | 36 | 2 | 13 | Postal2Game 23、Shell 8、GameTypes 2、AWShell 1、MoreGame 1、PostalArcade 1 | `Postal2Game/Classes/P2GameInfoSingle.uc:1125`（`LOADGAME_URL$Slot`）、`Shell/Classes/MenuStart.uc:410`、`GameTypes/Classes/EmptyGameInfo.uc:56` |
| `SendPlayerEx(` | 8 | 5 | 3 | 3 | Postal2Game 5 | `Postal2Game/Classes/P2GameInfo.uc:328`、`P2GameInfoSingle.uc:2339/2473/2502`、`P2Screen.uc:846` |
| `PreLevelChange(` | 2 | 1 | 1 | 1 | Postal2Game 1 | 声明 `Postal2Game/Classes/GameState.uc:1089`；调用 `P2GameInfoSingle.uc:2457` |
| `PostLevelChange(` | 2 | 1 | 1 | 1 | Postal2Game 1 | 声明 `GameState.uc:1421`；调用 `P2GameInfoSingle.uc:2176` |
| `PreTravel(` | 33 | 17 | 16 | 13 | Postal2Game 13、Inventory 2、WorkshopSample 2 | `Inventory/Classes/LauncherWeapon.uc:618/754`、`Postal2Game/Classes/P2GameMod.uc:66/207`、`WorkshopSample/Classes/SampleWorkshopMod.uc:118` |
| `PostTravel(` | 25 | 13 | 12 | 12 | Postal2Game 6、WorkshopSample 4、GameTypes 3 | `GameTypes/Classes/EmptyGameInfo.uc:20`、`Postal2Game/Classes/P2Player.uc:4558/4579`、`WorkshopSample/Classes/ErrandDemoGame.uc:38` |
| `Travel(` | 3 | 2 | 1 | 1 | UDebugMenu 2 | 声明 `Engine/Classes/InteractionMaster.uc:32`；调用 `UDebugMenu/Classes/UDebugSmallLoadMapButton.uc:36/38` |
| `LoadMap(` | 0 | 0 | 0 | 0 | — | 无（`rebuild/` `.uc` 中 0 处） |
| `Browse(` | 2 | 1 | 1 | 1 | UBrowser 1 | 声明 `UBrowser/Classes/UBrowserHTTPClient.uc:27`；调用 `UBrowserUpdateServerLink.uc:34`（脚本函数，与原生 `UGameEngine::Browse` **无关**） |
| `?load=` | 2 | 2 | 0 | 2 | Engine 1、Postal2Game 1 | `Engine/Classes/PlayerController.uc:1974`；`Postal2Game/Classes/P2GameInfoSingle.uc:27`（`LOADGAME_URL` 常量，另 @1125/2296） |

### 6.1 `?load=` 链（GUR-030 静态脚本证据）

- 全 ELF 符号/字符串**无 `SendPlayerEx` 原生符号**；只有 `APlayerController::execClientTravel 0x0827e5c0`、`UInteractionMaster::execTravel 0x81e9dc0`、`UGameEngine::SetClientTravel 0x81d6320` 及 `intAPlayerControllerexecClientTravel 0x855a71c` 等。
- 类链 `P2GameInfoSingle → P2GameInfo → FPSGameInfo → GameInfo → Info`；`SendPlayerEx` 为**纯脚本包装**：
  - `P2GameInfoSingle.SendPlayerEx`（`2287` 起）@`2296` `if (InStr(URL, LOADGAME_URL)>=0)` → `TravelType=TRAVEL_Absolute; TravelItems=TRAV_WithoutItems`；调整 GameState 计时；`Super.SendPlayerEx` @`2339`。
  - `P2GameInfo.SendPlayerEx`（脚本 `P2GameInfo.uc:323`）@`328` `Super.SendPlayerEx` → `FPSGameInfo.SendPlayerEx`（`FPSGameInfo.uc:137`）@`159` **`player.ClientTravel(URL, TRAVEL_Relative, bTravelItems)`**（硬编码 `TRAVEL_Relative`，忽略传入 TravelType；`?load=` 时 TravelItems 被置 `TRAV_WithoutItems` ⇒ `bTravelItems=false`）；否则 `ConsoleCommand("OPEN" @ URL)`。
- 因此 `?load=` 最终以 `(URL含?load=, TRAVEL_Relative, false)` 进入原生 `execClientTravel → SetClientTravel → Tick → Browse`；**`?load=` 的地图/包解析不在脚本 SendPlayerEx，在原生 Browse `GetOption("load=")` 分支**。脚本枚举数值（`TRAVEL_Absolute`/`TRAVEL_Relative`、`TRAV_WithItems`/`TRAV_WithoutItems`）本步未核，按字面常量名写，不臆测数值。

---

## 7. GUR 关闭 / 剩余清单

| GUR | 原登记状态 | 本步静态结论 | 判定 | 剩余边界 |
|---|---|---|---|---|
| **GUR-011** | `OPEN` / `STATIC_SOURCE` / `runtime_required=NO`（`?load=` 如何映射到 package/file） | Browse `GetOption("load=")` → `%s\Save%i.usa?load` → `FURL` → LoadMap vcall @`0x81d3d3c`；LoadMap 内 `GRunningOS<6 || ==10` 走 `LoadMe_%i.usa` 复制再 `StaticLoadObject flags=1`，其它 OS 直载 URL.Map | **静态可闭**（映射路径已定） | 未做运行时观测；封存登记不修改 |
| **GUR-030** | `OPEN_BLOCKED_BY_NATIVE` / `NATIVE`（native `super.SendPlayerEx` 行为） | 全 ELF 无 `SendPlayerEx` 原生符号；三处均为脚本函数，最终走原生 `execClientTravel`/`Tick`/`Browse`；`?load=` 解析在原生 Browse | **静态可闭**（问题前提“native super”不成立） | 运行时 URL 选择仍归 GUR-071 |
| **GUR-061** | `OPEN_BLOCKED_BY_NATIVE` / `DECOMPILER`（`UPendingLevel` 构造/population + 原生 inventory transfer） | 补证两处构造点（Browse 的 `UNetPendingLevel @0x81d3b05`；demo 的 `UDemoPlayPendingLevel @0x81f7a87` + 基类 `UPendingLevel @0x8302f2c`）及 InternalConstructor 仅函数指针立即数（0 直接 call） | **部分**：构造点清单可闭；原生 inventory transfer 维持 `NATIVE_INVENTORY_TRANSFER_NOT_VERIFIABLE` | 指针同一性/守恒不升级 `MECHANISM_PARTIAL` |
| **GUR-062** | `OPEN_BLOCKED_BY_DATA` / `DECOMPILER`（PostLoadGame guard local 语义名） | guard 条件读 `[LevelInfo+0x36c]&4`、置/清 `[ebp-0x48bc]`、读取 `0x81dca8d/9e`、非零扫 actors 派发 PostLoadGame、随后 `ULevel::DetailChange` 均已定 | **部分**：condition/guard 语义可闭 | local 精确名 `NOT_VERIFIABLE`（DWARF location 重叠）；登记不改 |
| **GUR-071** | `PARTIAL` / `SEMANTIC` / `runtime_required=YES`（Browse 内 per-session LoadMap 分支选择） | 两处 callsite `0x81d387b`/`0x81d3d3c` 已核，但某会话实际选择须看 URL 选项与 IsLocalInternal 结果 | **不闭**，`PRESERVED`（runtime-only） | 不得静态断言实际分支 |

---

## 8. 与 T20-02/08/10/13/14 的边界与前置

- **T20-02（Pending 构造与填充收尾）**：本步已给两处构造点、InternalConstructor 0 直接 call、vtable 槽身份；字段 writer（Success/SentJoin/FilesNeeded/LonePlayer/Error）与跨层守恒仍归 T20-02/GUR-061，本步不重复宽泛 CFG。
- **T20-08（SpawnPlayActor 接受名单与 Travel 回调）**：本步只确认 `ULevel::SpawnPlayActor 0x81f2c20` 在 LoadMap 中**无直接调用点**（vtable/VM 间接），且脚本 `GetOption`/`Parse("GAME=")` 的关联；accepted-list 成员规则与 `TravelPreAccept`/`TravelPostAccept` 派发仍归 T20-08/GUR-031/033/034/068。
- **T20-10（`ExportTravel` 文本导出边界）**：本步仅确认 `ExportTravel 0x81d6860` 为文本属性导出（与 GUR-043 Health/Armor 携带相关），不做属性级序列化；`bTravel` 二进制处理/跨层状态仍归 T20-10/T20-03。
- **T20-13（ClientTravel/URL 原生路径）**：本步给出脚本链终点 `execClientTravel 0x0827e5c0`/`SetClientTravel 0x081d6320` 及 `APlayerController::execUpdateURL`（SaveURLConfig 1）/ `execGetDefaultURL`（GetOption/LoadURLConfig）callsite；远程客户端交付与 PC 销毁仍归 T20-13/GUR-059。
- **T20-14（PostLoad/PostLoadGame 链与运行时时序）**：本步定稿 `LoadMap` 内 `PreLoadGame`（`0x86371a8`）与 `PostLoadGame`（`0x86371b4`）guard 语义及 `ULevel::DetailChange` 调用点；`UObject::PostLoad 0x814fff0`/`AActor::PostLoad 0x818c970`/`ULevel::PostLoad 0x81f5e90` 的调用图、以及 PostLoadGame 与 PostTravel/TravelPostAccept 的运行时先后顺序仍归 T20-14/GUR-004/032/058/085，不升级为已证。

---

## 9. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | 316 | 316（272 二进制全有地址 + 44 脚本） | ✅ |
| CSV 列数 / 表头 / BOM | 9 列 / 固定表头 / 无 BOM | 全表 9 列、表头一致、无 BOM | ✅ |
| 地址正则 / 前缀 / 非空 | 8 位小写 hex，无 `0x` | 260 行全部符合；脚本行地址空 | ✅ |
| `file`/`line` 分列 | 是 | 二进制行由 DWARF 填入源路径与行号；脚本行为 rebuild 路径与行号 | ✅ |
| 地址唯一 / 按执行顺序 | 是 | 非空地址 0 重复；每个 scope 内地址升序 | ✅ |
| 示例中继检查不重复计 | 是 | `failed`/`entry`/`disconnect`、`load` 等多次检查分别计，`test/cmp` 相邻地址不重复 | ✅ |
| 示例表 + 「其余 N 处」 | 加总等于总数 | Browse 调用者 4+4=8；`+0xd8` 排除 58+61=119（有效 8+119=127） | ✅ |
| 计数全文统一 | 是 | Browse 直接 0/vcall 8；LoadMap 直接 0/vcall 4；slot `+0xdc` 4+11=15；slot `+0xd8` 8+119=127 | ✅ |
| 证据等级逐条 | 符号表实锤/反汇编推断/未验证 | 每行 CSV 有等级列；报告表逐项标注 | ✅ |
| 运行时未写成已验证 | 是 | 分支选择、OS 值、事件时序均标反汇编推断/未验证；GUR-071 保留 | ✅ |
| 仅 `native/` 新增 | 是 | 仅 `NATIVE_TRAVEL_BRANCH_REPORT.md`、`13_NATIVE_TRAVEL_BRANCH_CALLSITES.csv` | ✅ |

---

## 10. 结论

1. **Browse 本地旅行分支**：必须先过 `URL.Valid` 与 failed/entry/disconnect/pop/restart 守卫，再由 `IsLocalInternal()` 决定进入本地 `LoadMap @0x81d387b`；否则 `IsInternal()` + `GIsClient` 决定 pending（网络）或外部 URL（浏览器）路径。`?load=` 在守卫之后、`IsLocalInternal` 之前单独分叉到 `LoadMap @0x81d3d3c`。
2. **两处 LoadMap callsite** 均通过 engine vtable `+0xdc`，Pending=0；本地旅行透传 `TravelInfo` 且原地回写 URL，`?load=` 用临时 SaveURL + copy 并做 `.usa` 复制/清理。运行时选哪条属 GUR-071（未验证）。
3. **FURL 判定**仅 `Protocol`（IsInternal）与 `Host.count<=1`（IsLocalInternal），DefaultProtocol 来自 GConfig；字段偏移与字符串常量已列（DWARF/符号表实锤 + 反汇编推断）。
4. **URL→package**：Pending 路径经 `GetPackageLinker`+`VerifyLinker`+flags `0x1a`；直载 flags 1；`?load=` 受 OS 条件控制走 `LoadMe_%i.usa` 复制。`GAME=` 由 URL.Op 拼串 + `Parse("GAME=")` 写入。
5. **PostLoadGame guard**：非零才扫 actors 派发 `ENGINE_PostLoadGame`，随后统一 `ULevel::DetailChange`（非 engine vtable）；local 名未验证，GUR-062 维持部分。
6. **调用者计数**：Browse 直接 0 / vtable 8（Init2/Exec4/Tick2）；LoadMap 直接 0 / vtable 4（Browse2/Init1/Tick1）。slot 扫描的 11（+0xdc）与 119（+0xd8）处非 engine 命中已明确排除。
7. **GUR**：011/030 静态可闭；061 构造点补证但 inventory transfer 边界维持；062 语义已定、local 名 NOT_VERIFIABLE；071 runtime-only PRESERVED。T20-02/08/10/13/14 边界已划清。

---

**提交信息：** `Add T20-01 native local travel branch and ?load= map resolution analysis with callsites (step 7)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** `23e3cd8f`（`git commit --amend` 回填 SHA 前的 HEAD；报告自包含 SHA，amend 会改写提交内容，记载值与最终 HEAD 可能不同，实际以 `git log -1 --oneline` 为准）  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
