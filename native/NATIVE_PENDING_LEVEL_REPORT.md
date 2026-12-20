# 第 8 步（T20-02）UPendingLevel 构造与填充收尾（自包含）

**分支：** `rebuild/stp-ucc-trial`  
**父提交：** `0692019b`（第 7 步 T20-01 本地旅行分支）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_PENDING_LEVEL_REPORT.md` + `native/14_NATIVE_PENDING_LEVEL_CALLSITES.csv`  
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；新增仅在 `native/`。未运行游戏、未触碰 `.usa`、未发起网络连接。  
**证据等级：** `符号表实锤`（符号/地址/DWARF 字段与对象大小直接给出）、`反汇编推断`（从 `.text` 指令推导）、`未验证`（须运行时或无法由静态确定）。**静态构造/population 路径存在 ≠ 运行时实际填充时序已证。**

**CSV 对账（列语义写死）：** `native/14_NATIVE_PENDING_LEVEL_CALLSITES.csv` 表头 1 行 + 数据行 **83 行**，全表 **8 列**：`scope,target,address,file,line,argument,evidence_level,note`。scope 分为 7 类：`binary_native_ctor_field_init` 27、`binary_native_pending_ctor_callsite` 7、`binary_native_gpendinglevel_write` 9、`binary_native_gpendinglevel_read` 18、`binary_native_field_writer` 11、`binary_native_pending_callback` 5、`binary_native_pending_class` 6。地址列均为无 `0x` 的 8 位小写 hex；`file`/`line` 由 DWARF 分列填入；含逗号字段加引号；无 BOM；**83 数据行 / 77 有地址 / 77 唯一 / 0 重复 / 6 无地址**（其中 5 行为地址已在前文列出而置空并在 note 注明，1 行为 `LonePlayer` 无写点仅零初始化；旧稿“82 有地址、77/78 唯一、5/4 重复”系去重前口径，已作废）；`binary_native_pending_class` 的 3 个 vtable 行 file/line 为空（vtable 符号实锤，无源码行，已在 note 说明）；每个 scope 内按执行顺序升序。

---

## 1. 执行摘要

1. **继承链实扫更正**：`UPendingLevel::UPendingLevel 0x0830bf90` 与 `UNetPendingLevel::UNetPendingLevel 0x0830c8b0` 均调 **`ULevelBase::ULevelBase 0x81f7330`**（`0x830bfab`/`0x830c8cd`），**不调** `UPendingLevel::UPendingLevel`；只有 `UDemoPlayPendingLevel::UDemoPlayPendingLevel 0x08302f10` 在 `0x8302f2c` 调基类 `UPendingLevel::UPendingLevel`。T20-01 报告 §2.4 与 CSV 中把网络侧描述为“调 UPendingLevel 基类”的说法以本实扫为准更正。
2. **构造点穷尽**：三个 ctor 的直接 `call/jmp` 各 **1 处**（`UNetPendingLevel @0x81d3b05` Browse；`UDemoPlayPendingLevel @0x81f7a87` ULevel::Exec；`UPendingLevel @0x8302f2c` demo ctor 内）。两个 `InternalConstructor` **0 直接 call**（仅 UClass 注册函数指针立即数 `0x830df30 @0x830c361`、`0x8303700 @0x8302cf1`）。**仅两处外部 pending 构造点**（Browse / ULevel::Exec）结论成立。
3. **GPendingLevel（= `[Engine+0x118]`，无全局符号）** 全 ELF 实扫得 **9 写 / 18 读**：写点含 Browse 构造写入与清零、Tick 完成后两处清零、LoadMap Listen 分支清零、ULevel::Exec demo 写入/清零、CancelPending/SetClientTravel 写。
4. **字段 writer**：`Error@0x9c` 除 ctor 初值外，还在 `Tick`、`NotifyReceivedText`、`NotifyReceivedFile` 中写；`SentJoin@0x90` 唯一写点 `SendJoin @0x830bc97`；`FilesNeeded@0x98` 在 `NotifyReceivedText` 递增、`NotifyReceivedFile` 递减；`Success@0x8c` 未在 pending 函数中定位到写点（GUR-061“Success 只经网络回调写”在本次二进制未复现，标未验证）；`LonePlayer@0x94` 仅零初始化。
5. **pending Error 分支指令级判定（更正 T20-01）**：Browse `0x81d3b13` 读 `[pending+0x3c]`（Driver）、`0x81d3b16 test`、`0x81d3b18 jne 0x81d3376`——**判断的是 `Driver!=0` 直接返回 false 且销毁不发生**；只有 Driver==0 才构造 Error 文本（`data=[pending+0x9c]`/`count=[+0xa0]`，空取 `0x845d680`）并走 `Networking Failed`（`0x81d3b8e`）+ 销毁 pending（`0x81d3baa`）+ 清 GPendingLevel（`0x81d3bb0`）。T20-01 原写“pending Error 非空时返回 false”已按实扫更正；Error 文本仅用于 Printf。
6. **Tick 成功判定**：`cmp [Driver+0x68],1`（`0x830be1e`）相等 + Error 文本为空 → Driver 状态检查通过；不等 → Driver `vtable+0x90/+0x8c` 推进；随后 `UGameEngine::Tick` 在 `[Engine+0x118]!=0` 时先 `pending->vtable+0x10` 销毁（`@0x81dd8f6`）再清 0（`0x81dd8fe`），成功路径进入 `LoadMap(Pending!=0)` 的 `GetPackageLinker+VerifyLinker+StaticLoadObject flags=0x1a`（T20-01 §4.2 路径 A）。运行时实际时序未验证。
7. **GUR-061/062**：构造/population 子问题可静态关闭；库存指针同一性/守恒、runtime-only 分支仍 `NOT_VERIFIABLE`/`PRESERVED`。

---

## 2. 三个 ctor 与 InternalConstructor 逐项反汇编

### 2.1 函数边界与参数

| 函数 | 地址 / size / 下一函数 | 参数 | 基类构造调用 | 证据 |
|---|---|---|---|---|
| `UPendingLevel::UPendingLevel(UEngine*,FURL const&)` | `0x0830bf90` / `0x50` / `0x830bfe0` GetPrivateStaticClass | `this=[ebx]`（栈 `+0x24`/`+0x28`） | `call ULevelBase::ULevelBase @0x830bfab` | 符号表实锤 + 反汇编推断 |
| `UNetPendingLevel::UNetPendingLevel(UEngine*,FURL const&)` | `0x0830c8b0` / `0x2c0` / `0x830cb70` NotifyReceivedText | `this=[ebx]`（`+0x30`/`+0x34`/`+0x38`） | `call ULevelBase::ULevelBase @0x830c8cd`（**非** UPendingLevel ctor） | 同上 |
| `UDemoPlayPendingLevel::UDemoPlayPendingLevel(UEngine*,FURL const&)` | `0x08302f10` / `0x1c0` / `0x83030d0` NotifyReceivedText | `this=[ebx]` | `call UPendingLevel::UPendingLevel @0x8302f2c` | 同上 |
| `UNetPendingLevel::InternalConstructor(void*)` | `0x0830df30` / `0xb0` / `0x830dfe0` TArray<FString>::Remove | `void* this=[esp+0x20]` | `call UObject::UObject() @0x830df40`（UClass placement-new） | 同上 |
| `UDemoPlayPendingLevel::InternalConstructor` | `0x08303700` / ~`0xb0` / `0x83037b0` | `void* this` | 镜像 UNet 版本（函数指针 `0x8303700`） | 符号表实锤 |

### 2.2 字段初始化清单（偏移 / 初值 / 指令地址）

| 类 | 偏移 | 写入值 | 指令地址 | 字段依据 | 证据 |
|---|---:|---|---|---|---|
| UPendingLevel | `0x0` | `0x849c1e8`（vtable offset-to-top） | `0x830bfb0` | vtable `0x849c1e0` | 符号表实锤 + 反汇编推断 |
| UPendingLevel | `0x28` | `0x849c270`（member-vtable） | `0x830bfb6` | 无字段名 | 反汇编推断 |
| UPendingLevel | `0x9c/a0/a4` | `0`（Error FString） | `0x830bfbd/c7/d1` | DWARF Error@156 | 反汇编推断 |
| UNetPendingLevel | `0x0` | `0x84a00c8`（vtable offset-to-top） | `0x830c8d2` | vtable `0x84a00c0` | 符号表实锤 + 反汇编推断 |
| UNetPendingLevel | `0x28` | `0x84a016c`（member-vtable） | `0x830c903` | 无字段名 | 反汇编推断 |
| UNetPendingLevel | `0x9c/a0/a4` | `0` + `FString::operator=(空串 0x845d680)` | `0x830c8dd/e7/f1`、`0x830c920-97f` | DWARF Error@156 | 反汇编推断 |
| UNetPendingLevel | `0x3c` | `0`（Driver）→ `ConstructObject<UNetDriver>` 结果 | `0x830c989` → `0x830ca50` | 名称推断（UNetDriver*） | 反汇编推断 |
| UNetPendingLevel | `0x44` | URL 子对象（由 `InitConnect` 取址 `&[this+0x44]`） | `0x830ca58` | ULevelBase 内联 FURL | 反汇编推断 |
| UDemoPlayPendingLevel | `0x0` | `0x849c2a8`（vtable offset-to-top） | `0x08302f31` | vtable `0x849c2a0` | 符号表实锤 + 反汇编推断 |
| UDemoPlayPendingLevel | `0x28` | `0x849c34c` | `0x08302f3c` | 无字段名 | 反汇编推断 |
| UDemoPlayPendingLevel | `0x88` | `ConstructObject<UDemoRecDriver>` 结果 | `0x08303020` | 名称推断 | 反汇编推断 |
| InternalConstructor (UNet) | `0x0` | `0x8482888` → `0x84a00c8`（先 ULevelBase 后 UNet vptr） | `0x830df45` → `0x830dfab` | ULevelBase vtable 符号 | 反汇编推断 |
| InternalConstructor (UNet) | `0x28` | `0x8482900` → `0x84a016c` | `0x830df4b` → `0x830dfb1` | 无字段名 | 反汇编推断 |
| InternalConstructor (UNet) | `0x38` | `this`（TTransArray owner 自引用） | `0x830df7a` | UnLevel.h:92 | 反汇编推断 |
| InternalConstructor (UNet) | `0x44` | `FURL::FURL(wchar_t const*) @0x82ee340` | `0x830df88` | ULevelBase 内联 URL | 反汇编推断 |
| InternalConstructor (UNet) | `0x9c/a0/a4` | `0` | `0x830df8d/97/a1` | Error FString | 反汇编推断 |

**继承链与 InternalConstructor 关系**：`InternalConstructor` 由 UClass 的 `EStaticConstructor` 路径调用（函数指针立即数注册 `@0x830c361`/`@0x8302cf1`），**不调用任何实例 ctor**；实例 ctor 由 `StaticAllocateObject` + 直接 `call` 完成（见 §3）。对应类对象：`UNetPendingLevel::PrivateStaticClass @0x8741d44`、`UDemoPlayPendingLevel::PrivateStaticClass @0x8741d14`、`UPendingLevel::PrivateStaticClass @0x8741d48`（符号表实锤）。

### 2.3 StaticClass / 对象大小

- DWARF `byte_size`：**三个类均为 168 (0xa8)**（`UPendingLevel` DIE `0x4198e`、`UNetPendingLevel` `0x18f8f3b`、`UDemoPlayPendingLevel` `0x179b29c`）。
- `UPendingLevel` DWARF 字段（符号表实锤）：`Success@140(0x8c)`、`SentJoin@144(0x90)`、`LonePlayer@148(0x94)`、`FilesNeeded@152(0x98)`、`Error@156(0x9c)`，全部落在 `[0,0xa8)`；ctor 写入偏移 `0x28/0x3c/0x44/0x88/0x9c-a4` 亦在范围内。
- **从未被 ctor 写、靠零初始化**的偏移：`0x8c`(Success)、`0x90`(SentJoin)、`0x94`(LonePlayer)、`0x98`(FilesNeeded)——ctor 仅 `FArray 清零 + Error FString 设空`；这些字段由回调/运行期写（见 §4）。`0x88` 仅 UDemo ctor 写（网络侧不写）。
- vtable 槽（`vptr=符号+8`，slot 地址=`vptr+slot`，符号表实锤）：`UNetPendingLevel vtable 0x84a00c0`：`+0x68 Tick=0x830bde0`、`+0x90 NotifySendingFile=0x830bcf0`；`UDemoPlayPendingLevel vtable 0x849c2a0`：`+0x68 Tick=0x8302b70`。`UPendingLevel vtable 0x849c1e0`（offset-to-top 项 `0x849c1e8`）。

---

## 3. 构造点穷尽实扫

### 3.1 直接 call/jmp（全 ELF 精确扫描）

| 目标 | 直接 call/jmp 数 | 调用点 / 所在函数 | 证据 |
|---|---:|---|---|
| `UNetPendingLevel::UNetPendingLevel 0x830c8b0` | **1** | `0x81d3b05` / `UGameEngine::Browse`（`StaticAllocateObject @0x81d3af0` 后构造；`GPendingLevel=[this+0x118] @0x81d3b0d`） | 反汇编推断 |
| `UDemoPlayPendingLevel::UDemoPlayPendingLevel 0x8302f10` | **1** | `0x081f7a87` / `ULevel::Exec`（demo 链；写 `[Engine+0x118] @0x81f7a8c`） | 反汇编推断 |
| `UPendingLevel::UPendingLevel 0x830bf90` | **1** | `0x08302f2c` / demo ctor 内（基类子构造） | 反汇编推断 |
| `UNetPendingLevel::InternalConstructor 0x830df30` | **0** | 仅函数指针立即数 `0x830df30 @0x830c361` | 反汇编推断 |
| `UDemoPlayPendingLevel::InternalConstructor 0x8303700` | **0** | 仅函数指针立即数 `0x8303700 @0x8302cf1` | 反汇编推断 |

> **核对 T20-01**：外部 pending 构造点 **仅两处**（Browse 的网络 pending；ULevel::Exec 的 demo pending）成立，无第三处。`StaticConstructObject` 间接路径在 ctor 内用于创建 **Driver**（`0x830ca4b`/`0x830301b`），不是 pending 自身的构造。

### 3.2 GPendingLevel（`[Engine+0x118]`）写入穷尽 — 9 处

| # | 地址 | 所在函数 | 写入值来源 |
|---:|---|---|---|
| 1 | `0x81d3b0d` | Browse | 构造结果 pending |
| 2 | `0x81d3bb0` | Browse | 清零（Networking Failed 销毁后） |
| 3 | `0x81db53b` | LoadMap | 清零（Listen+Client 分支销毁 pending 后） |
| 4 | `0x81dd8fe` | Tick | 清零（pending 完成后销毁） |
| 5 | `0x81ddd58` | Tick | 清零（第二处完成路径） |
| 6 | `0x081f7a8c` | ULevel::Exec | demo pending 构造结果 |
| 7 | `0x081f7dbd` | ULevel::Exec | 清零（demo 失败销毁后） |
| 8 | `0x81d1442` | UGameEngine::CancelPending | 清零（取消挂起） |
| 9 | `0x81d63bd` | UGameEngine::SetClientTravel | 写 eax（设置挂起） |

读点 **18 处**：Browse 3（`0x81d369f`/`0x81d38b3`/`0x81d3a88`）、LoadMap 8（`0x81d54cb`-`0x81db51f`）、Tick 7（`0x81dd5c3`-`0x81de14e`）。无 `GPendingLevel` 全局符号，仅 `UGameEngine+0x118` 成员。

**销毁/清零守卫条件**：
- Browse `0x81d3bb0`：Driver==0（`0x81d3b18` 不跳）→ Networking Failed 报错 → pending `vtable+0x10`（`0x81d3baa`）→ 清零。
- LoadMap `0x81db53b`：`Client!=0 && HasOption("Listen") && GPendingLevel!=0`（`0x81db4c0` 等）→ assert + `pending->vtable+0x10` @`0x81db52e` → 清零。
- Tick `0x81dd8fe`/`0x81ddd58`：pending 完成/`Driver` 状态满足 → `pending->vtable+0x10` @`0x81dd8f6`（前），再清零；运行时选择未验证。
- ULevel::Exec `0x081f7dbd`：demo 失败 → `pending->vtable+0x10` @`0x081f7dba` → 清零。
- CancelPending/SetClientTravel：无条件清零/按参数写。

---

## 4. 字段 writer 穷尽与网络回调

### 4.1 字段 writer 对照（DWARF 字段名 + 实扫偏移）

| 字段（偏移） | writer 指令 / 函数 | 条件 | 证据 |
|---|---|---|---|
| `Error@0x9c` | ctor `0x830c8dd`；`Tick 0x830bef4`；`NotifyReceivedText 0x830daf9`；`NotifyReceivedFile 0x830c7af` | ctor 初值 / Driver 断线 / 收到错误文本 / 文件名不符 | 反汇编推断 |
| `SentJoin@0x90` | `SendJoin 0x830bc97`（`movl $1`） | 唯一 writer | 反汇编推断 |
| `FilesNeeded@0x98` | `NotifyReceivedText 0x830daa0`（`+1`）；`NotifyReceivedFile 0x830c6bc`（`-1`） | 新增包条目 / 文件完成或不符 | 反汇编推断 |
| `Success@0x8c` | 未定位到 `[pending+0x8c]` 写点；`0x830db1e` 写的是 `[Driver+0x68]` | — | 未验证（GUR-061 既有结论未在本二进制复现） |
| `LonePlayer@0x94` | 仅零初始化 | — | 未验证 |
| `Driver@0x3c`（推断名） | ctor `0x830ca50` / `0x830ca83`（清零） | InitConnect 成功/失败 | 反汇编推断 |

> **例外**：T20-01/既有 GUR-061 称“Success/SentJoin/FilesNeeded 只经网络回调写入”。实扫显示 **Error 也由 Tick 写**（`Tick` 为 UNetPendingLevel 成员，属网络侧），`Success@0x8c` 未定位到写点；`Tick` 写连接状态 `[Driver+0x68]`（属于 Driver，不是 pending 字段）。本步按实扫更正并保留 GUR-061 未验证区。

### 4.2 网络回调完整反汇编要点（每条分支交代目标）

```c
// UNetPendingLevel::Tick(float) 0x0830bde0, size 0x1b0
TICK_ENTRY:                                   // 0x830bde0
  guard_push(0x849fc96);
  Driver = [this+0x3c];                         // 0x830be08
  if (Driver == 0) goto ASSERT_DRIVER;          // 0x830be0d -> 0x830bf30
  Conn = [Driver+0x38];
  if (Conn == 0) goto ASSERT_CONN;             // 0x830be16 -> 0x830bf58
  if ([Driver+0x68] == 1) goto CHECK_ERROR;     // 0x830be1e/22 -> 0x830be58
  Driver->vtable[+0x90](Driver, Delta);        // 0x830be31
  Driver->vtable[+0x8c](Driver);             // 0x830be3f
  goto TICK_RET;
CHECK_ERROR:                                  // 0x830be58
  if ([this+0xa0] == 0) { e = ""; goto COMPARE; } // 0x830be58-0x830be76
  e = [this+0x9c];                             // 0x830bf10
COMPARE:  if (appStricmp(e,"") != 0) goto WRITE_ERROR; // 0x830be76/7b -> 0x830bf08
  goto TICK_RET;                               // 0x830be7d fall-through
WRITE_ERROR:                                  // 0x830be83
  msg = LocalizeError("ConnectionFailed","Engine",0);
  Error = msg;                                // 0x830be9f-0x830bef4（FString::operator=）
TICK_RET: guard_pop; return;                  // 0x830be45
ASSERT_DRIVER: appFailAssert(...0x13e); goto TICK_DRIVER_AGAIN; // 0x830bf30 -> 0x830bf4c
ASSERT_CONN:   appFailAssert(...0x13f); goto TICK_CONN_AGAIN;    // 0x830bf58 -> 0x830bf74
// T20-01 更正点：Browse 0x81d3b13-18 检查 Driver!=0，非 Error；Error 文本仅用于 Printf
```

```c
// UNetPendingLevel::SendJoin() 0x0830bc70, size 0x80
  [this+0x90] = 1;                       // SentJoin writer @0x830bc97
  Driver->Connection->Logf("...",..);    // 0x830bcb5
  Driver->vtable[+0x90](Driver);        // 0x830bcc5 (NotifySendingFile)
  return;
```

```c
// UNetPendingLevel::NotifyReceivedFile @0x0830c580, size 0x320
  if (FileIndex < 0 || FileIndex >= [Connection+0x2c]) goto ASSERT; // 0x830c5ae/b6/bf
  info = [Connection+0x28];
  if (Connection != [this+0x3c]->Connection) goto ASSERT2;  // 0x830c683-6a2
  if ([info+0x40] & 0x80) { [info+0x40] &= 0x7f; [this+0x98]--; } // 0x830c6aa-b6
  if (Filename != "") goto MATCH;          // 0x830c730-750
  Error = LocalizeError(...)+Filename;    // 0x830c77e-c7af
MATCH: ...
  ReceiveNextFile(Connection);             // 0x830c642
  return;
```

```c
// UNetPendingLevel::NotifyReceivedText @0x0830cb70, size 0x1360
  guard_push(0x849fc96-like);
  assert(Connection != 0);                  // 0x830cba7-c0
  while (ParseCommand(&Stream,&Cmd)) {        // 0x830cbf7
    if (Cmd=="FAIL")   { Error=LocalizeError("ConnectionFailed"); engine->vcall[+0xbc](...); goto END; } // 0x830cf4b
    if (Cmd=="INFO")   { Logf(...); goto NEXT; }        // 0x830cd3f
    if (Cmd=="PACKAGE"){ FURL copy @0x830ce0a; 数组 Update; FilesNeeded++ @0x830daa0; ... goto NEXT; }
    if (Cmd=="LEVEL")  { ... [Driver+0x68]=1 @0x830db1e; ReceiveNextFile @0x830dd4b; goto END; }
    ... // 其它命令分支均 goto NEXT（0x830cdad）
NEXT: ;
  }
END: guard_pop; return;                      // 0x830cdbb
```

`UDemoPlayPendingLevel::Tick 0x08302b70`（size `0xe0`）：`Driver=[this+0x88]`，非空断言后 `Driver->vtable[+0x90]/[+0x8c]`（`0x8302bb5/0x8302bc6`），不写 Error/Success/FilesNeeded。

### 4.3 Tick 完成判定与 LoadMap 对接（未验证运行时时序）

- `UNetPendingLevel::Tick` 中 `[Driver+0x68]==1` 且 Error 文本为空 → 保留 pending；`UGameEngine::Tick` 在该 pending 存在时通过 `pending->vtable+0x10` 销毁并清 `[Engine+0x118]`（`@0x81dd8f6`/`0x81dd8fe`），然后以 `LoadMap(..., Pending!=0)` 路径加载：`GetPackageLinker(entry+0x10,0,0x9a,0,entry+0x14)` @`0x81d6e75` + `VerifyLinker` @`0x81d6eb0` + `StaticLoadObject(..., filename=URL.Map, flags=0x1a)` @`0x81d6f2a`（T20-01 §4.2 路径 A）。
- **未验证**：何时实际判定成功、`Driver+0x68` 的语义名、Tick 与 LoadMap 的运行时先后，均标未验证；本步只给静态路径对接。

---

## 5. 附带修正 T20-01 报告与 CSV（同一推送，本 commit 内）

| # | 文件 | 改动 | 依据 |
|---:|---|---|---|
| 1 | `NATIVE_TRAVEL_BRANCH_REPORT.md` | CSV 构成 `307=263 二进制(260 有地址+3 空)+44 脚本` → 实扫后 **316=272 二进制全有地址 + 44 脚本** | 3 空地址行补地址；Branch 补 10 行 |
| 2 | 同上 §2.3 | AbortToEntry/ConnectionFailed 返回值 `false` → **`true`**（`ebx=1 @0x81d36b2`） | 指令实扫 |
| 3 | 同上 §2.2 伪代码 | pending Error 分支条件改为 `Driver=[pending+0x3c]!=0 → 直接 false`；Error 文本仅用于 Printf | `0x81d3b13-b18` |
| 4 | 同上 §6.1 | `0x081...` 形式占位删除，改为脚本 `P2GameInfo.uc:323` | 文本修正 |
| 5 | 同上 §4.2 | 直载 `outer=[URL+0x20]` 与 Pending `outer=[ebp-0x48bc]` 标“语义未验证” | 偏移语义未由 DWARF 定名 |
| 6 | `13_NATIVE_TRAVEL_BRANCH_CALLSITES.csv` | 2 行 InternalConstructor 函数指针立即数从 target 移入 address 列（`0830c361`/`08302cf1`）；GUR-062 边界行补 `081dca8d`；补 Browse_branch 10 行（IsLocalInternal/IsInternal×2/pending Error/ServerOpen/外部 URL 等） | 见 CSV |
| 7 | T20-01 §2.4（本步报告 §1/§2） | “UNetPendingLevel ctor 调 UPendingLevel 基类”更正为“调 ULevelBase::ULevelBase”，仅 UDemo ctor 调 UPendingLevel | `0x830c8cd`/`0x8302f2c` |

---

## 6. 未决收尾：GUR-061 / 062

| GUR | 子问题 | 本步判定 | 结论清单 |
|---|---|---|---|
| GUR-061 | `UPendingLevel` 构造点是否穷尽 | **可闭（静态）**：三个 ctor 直接 call 各 1；两处外部构造点；InternalConstructor 0 直接 call | 关闭子问题 |
| GUR-061 | vtable/字段初始化清单是否完整 | **可闭（静态）**：三个类 byte_size=168；vptr/Error/Driver/URL 字段写入表 §2.2 已列 | 关闭子问题 |
| GUR-061 | Success/SentJoin/FilesNeeded writer 是否穷尽 | **部分**：SentJoin/FilesNeeded writer 已定位；`Success@0x8c` 未定位写点（未验证） | 保留（未验证） |
| GUR-061 | 原生 inventory transfer / 指针同一性 / 守恒 | **不闭**：维持 `NATIVE_INVENTORY_TRANSFER_NOT_VERIFIABLE` / `NOT_VERIFIABLE`，不重开 | 保留 |
| GUR-062 | LoadMap PostLoadGame guard 条件语义 | **可闭（静态）**：T20-01 已定 guard 置/清位与 DetailChange | 关闭子问题 |
| GUR-062 | guard local 精确名 | **不闭**：DWARF `bLoadedSavedGame`/`MapParent` location 重叠 | 保留（`NOT_VERIFIABLE`） |

> 结论清单与正文 §1/§4 逐条对齐，无漏项。GUR-061 权威登记不修改。

---

## 7. 与相邻 T20 的边界

- **T20-03（保存序列化链）**：本步给出 pending 的 Error/FURL 字段与 Driver；`SavePackage/Serialize` 的 bTravel 属性契约仍归 T20-03。
- **T20-08（SpawnPlayActor/Travel 回调）**：本步确认 pending 与 LoadMap 的对接点（`GetPackageLinker+VerifyLinker+flags=0x1a`）；`TravelPreAccept/TravelPostAccept` 派发仍归 T20-08。
- **T20-10（ExportTravel）**：文本导出边界未动。
- **T20-13（ClientTravel）**：本步未改 ClientTravel/SetClientTravel 的 URL 构造结论；仅补 SetClientTravel 写 `[Engine+0x118]` 的写点。
- **T20-01（旅行分支）**：已按 §5 修正文字与 CSV；主结论（两处 LoadMap callsite、URL→package 三路径、PostLoadGame guard）不变。

---

## 8. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | 83 | 83（27+7+9+18+11+5+6） | ✅ |
| CSV 列数 / 表头 / BOM | 8 列 / 固定 / 无 BOM | 全表 8 列、无 BOM | ✅ |
| 地址列（8 位小写 hex、按序） | 是 | 83 行全符合；**83 数据行 / 77 有地址 / 77 唯一 / 0 重复 / 6 无地址**（5 行重复地址已置空并注明 + 1 行无写点）；scope 内升序；3 个 vtable 行 file/line 为空并已在 note 说明 | ✅ |
| 构造点计数 | 1/1/1 + 0/0 | 实扫一致 | ✅ |
| GPendingLevel 写/读 | 9 / 18 | CSV 9+18 行；正文一致 | ✅ |
| 示例表 + 「其余 N 处」 | 加总 = 总数 | GPendingLevel 写 9 处表列全，读 18 处按函数归并；无“其余”分项遗漏 | ✅ |
| 证据等级逐条 | 是 | 每行/每表均标 | ✅ |
| 运行时未写成已验证 | 是 | Tick 时序/Success writer/指针守恒均标未验证 | ✅ |
| 仅 `native/` 新增/修改 | 是 | 新报告 + 新 CSV；T20-01 报告/CSV 修正（同属 native/） | ✅ |

---
## 9. 结论

1. **构造链**：`UPendingLevel`/`UNetPendingLevel` 均派生自 `ULevelBase`（`ULevelBase::ULevelBase @0x81f7330`），仅 `UDemoPlayPendingLevel` 调 `UPendingLevel::UPendingLevel`；InternalConstructor 为 UClass placement-new，不调实例 ctor。
2. **构造点**：三个 ctor 直接 call 各 1，两个 InternalConstructor 0 直接 call；外部 pending 构造仅 Browse 与 ULevel::Exec 两处（T20-01 结论成立）。
3. **GPendingLevel**：9 写 / 18 读全部列出；pending 销毁/清零守卫按 Browse/LoadMap/Tick/demo 逐条给条件。
4. **字段 writer**：Error 由 Tick + 两种网络回调写；SentJoin 唯一写点 SendJoin；FilesNeeded 在两回调增减；Success@0x8c 未定位写点（未验证）；LonePlayer 仅零初始化。
5. **pending Error 分支**：Browse `0x81d3b13-b18` 实扫判 `Driver!=0`，不是 Error 文本；T20-01 原描述已按指令级更正。
6. **GUR-061/062**：构造/population 子问题可闭；指针同一性/库存守恒、guard local 名维持未验证/已保留。

---

**提交信息：** `Add T20-02 PendingLevel construction, vtable/field init and population writer analysis with callsites (step 8)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** `2852167e`（`git commit --amend` 回填 SHA 前的 HEAD；报告自包含 SHA，amend 会改写提交内容，记载值与最终 HEAD 可能不同，实际以 `git log -1 --oneline` 为准）  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
