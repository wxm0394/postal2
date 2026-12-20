# native/NATIVE_DESTROY_REPORT.md

**项目：** POSTAL 2 v5100 原生层深挖第 5 步 — T20-06 销毁链（自包含）  
**基线：** 分支 `rebuild/stp-ucc-trial`，父提交 `7f633343`（T20-07 Spawn 桥，含 `native/NATIVE_SPAWN_REPORT.md` + `10_NATIVE_SPAWN_CALLSITES.csv`）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info，BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_DESTROY_REPORT.md` + `native/11_NATIVE_DESTROY_CALLSITES.csv`  
**证据等级约定：** 符号表实锤（nm/objdump 符号与地址）/ 反汇编推断（从 `.text` 指令推导，非符号表地址）/ 未验证（运行时实际行为未观测，不得写成已验证）。  
**只读声明：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；所有新增产出仅位于 `native/`。  
**CSV 对账：** `native/11_NATIVE_DESTROY_CALLSITES.csv` 表头 1 行 + 数据行 **107 行**（2 行二进制 + 30 行脚本按包分布 + 75 行库存/武器/投射物逐条），全表 9 列，含逗号字段已加引号，无 BOM，地址列仅放无 `0x` 的 8 位十六进制地址，文件路径单列。

---

## 1. 执行概要与核心结论

- `AActor::execDestroy` (0x0827a0e0, size 0x88) 是 exec 入口桩：`Destroy()` 无实参，仅检查字节码结束标记 `0x42`，然后 `call [victim vtable+0xac]`，把返回的 bool 写回结果指针。自身不做 Owner 清理、不做数组移除、不派发销毁事件。
- 全 ELF `.text` **无 `call/jmp 0x0827a0e0` 的直接调用点（0 处）**，已实扫确认；execDestroy 仅通过 VM `GNatives[279]` 分发（T20-11 注册表：index 279 → handler `0x0827a0e0`，按类表 `GEngineAActorNatives` slot 32，注册调用点 `0x081117b2`）。
- `ULevel::DestroyActor` (0x081f0900, size 0x785，结束于下一函数 `ALevelInfo::GetDefaultPhysicsVolume` 0x081f1090 之前) 是真正实现：**无直接 `call/jmp 0x081f0900` 调用点**（经 vtable/ULevel 虚表或 execDestroy 链间接调用，未定位直接调用点）。
- 销毁流程（执行顺序）：递归守护 → 空/有效性拦截（assert）→ `bNoDelete`(`[actor+0x28]&0x1`)/`bDeleted`(`[actor+0x28]&0x10`) 拒绝返回 → Level Actor 数组线性查找 victim → 派发 Destroyed 事件（`FindFunctionChecked`+vtable+0x14，FName 索引 0x13d）→ 子 Actor / Instigator / Owner 通知 → **Owner 清理**（遍历数组，`[actor+0x74]==victim` → `SetOwner(None)` @0x81f0ed3，对照 T20-09）→ 数组槽置 NULL（移除）→ 置 `bDeleted` (`[actor+0x28]&0x10` @0x81f0d82）→ `UObject::ConditionalDestroy` (0x8150d40) 标记 → 链入 pending 销毁链表 → 由 `UObject::CollectGarbage` (0x08153a00) 标记-清除回收。**DestroyActor 内不直接调用 CollectGarbage**，释放为延迟 GC。
- 拒绝销毁条件：victim==NULL（assert）、!IsValid（assert）、`[actor+0x28]&0x5`（bNoDelete 等，返回 1）、`[actor+0x28]&0x10`（bDeleted，返回 1）。未在 Level 数组找到仅记日志，不拒绝。
- 返回值：DestroyActor 正常流程返回 1（true）；拒绝条件（&0x5/&0x10）也返回 1（视为已处理）；assert 路径不正常返回。execDestroy 把 bool 写回脚本结果。
- 数组移除与生成端配对：生成端 `FArray3Add` 追加登记（T20-07）；销毁端**置 NULL 槽**（`[slot]=0`），不收缩、不交换删除，与生成端同一数组配对。
- 脚本侧 `Destroy(` 调用 **536 处**（`rebuild/` 真实 `.uc`，排除注释、声明、`Destroyed` 事件定义/调用、`lint_*` 中间件），按包分布见 §4；其中库存/武器/投射物/特效销毁 **75 处** 单独列文件:line（与 GUR-026/087 关联，对照 T20-07 生成端 28 处）。

> **运行时边界：** 所有“实际调用/执行/释放时机”结论均为静态推断，未做游戏运行或动态观测，标注为 反汇编推断/未验证，不写成已验证。

---

## 2. execDestroy 入口桩（任务 1）

### 2.1 函数签名与位置

| 项 | 值 | 证据 |
|---|---|---|
| 符号 | `_ZN6AActor11execDestroyER6FFramePv` = `AActor::execDestroy(FFrame&, void*)` | nm 符号表实锤 |
| 地址 / 大小 | `0x0827a0e0` / 0x88（下一函数 `execSetTimer` 0x0827a170） | objdump 符号表实锤 |
| 数据对象 | `intAActorexecDestroy` @ `0x0855aac4`（8 字节 member-function-pointer：handler `0x0827a0e0`，adj 0） | readelf/nm 符号表实锤 + 反汇编推断 |
| 注册 | `GRegisterNative(279, &intAActorexecDestroy)`，调用点 `0x081117b2`（`_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE`） | T20-11 注册表，符号表实锤 + 反汇编推断 |
| 直接调用点（二进制） | **0 处**（已实扫全 `.text`，无 `call/jmp 0x0827a0e0`） | 全文扫描，符号表实锤 + 反汇编推断 |
| 分发方式 | VM 通过 `GNatives[279]` 间接调用 handler | 反汇编推断（exec 机制通用语义） |

### 2.2 指令级行为（伪代码）

```c
// AActor::execDestroy(FFrame *Stack, void *Result)
// 0x0827a0e0, size 0x88
bool execDestroy(FFrame *Stack, void *Result) {
    // Stack = [esp+0x20], Result = [esp+0x24] （cdecl，push esi/ebx + sub esp,0x14 后偏移）
    // Destroy() 无实参：仅检查字节码结束标记
    pc = Stack->Code;                     // [Stack+0xc]
    Stack->Code = pc + 1;                 // 消费 1 字节
    if (*(pc+1) == 0x42) {                // cmp BYTE PTR [edx+0x1], 0x42 ; 0x42 = 参数结束/None 标记（反汇编推断）
        // 无参数分支：0x0827a128
        Code += 2;                        // [eax+0xc] = edx+2
        ...读一个对象引用（可能为空）...  // 经 GNatives 参数读取 native
        jmp back to vtable call;
    }
    // 有参数路径（实际 Destroy() 无参，此路径应不被脚本走到）：
    eax = [Stack+0x84];                   // 某 Frame 成员作为调用对象
    edx = vtable(eax);
    call [edx+0xac](eax);                 // vtable+0xac 调用，传 this=eax
    *(bool*)Result = eax;                 // 返回值写回结果指针 [edx] where edx=[esp+0x28]
    return eax;
}
```

**分支目标去向（逐条交代）：**
- `0x42` 结束标记分支（`0x0827a0fa → 0x0827a128`）：Code += 2，读一个对象引用（可能 None），随后 `jmp 0x0827a0fc` 回到 `call [edx+0xac]`，写回返回值。
- 非 `0x42` 路径（`0x0827a0fc`）：`call [edx+0xac]`，返回值写回 `[edx]`（`edx = [esp+0x28]`，结果指针），`add esp,0x14; ret`。
- 异常/清理：函数体内未见显式 Unwind_Resume（0x810aed0），正常返回。

**逐条行为与证据：**

1. **无参数拆箱：** `Destroy()` 声明无参数，execDestroy 仅消费 1 字节并检查 `0x42` 结束标记，不拆解实参。 —— 反汇编推断（指令序列；与脚本签名对照）。
2. **最终原生目标：** `call [edx+0xac]`（对象 vtable+0xac），返回 bool 写回结果指针。vtable+0xac 具体函数（推断为 `AActor::Destroy` 本地实现或 ULevel 链）由符号表不可解，标 反汇编推断/未验证。 —— 符号表实锤（`call` 目标为 vtable 间接调用）+ 反汇编推断。
3. **返回值写回：** execDestroy 不自己返回 Destroy 结果，而是把 `[edx+0xac]` 调用的返回值（`eax`）写回 `[edx]`（结果指针 `[esp+0x28]`），供 VM 赋值给脚本变量（`Destroy()` 返回 `bool`）。 —— 符号表实锤（返回值在 eax）+ 反汇编推断（写回位置）。
4. **无直接调用者：** 全 ELF `.text` 无 `call/jmp 0x0827a0e0`；execDestroy 仅通过 VM 按索引 279 分发。 —— 全文扫描，符号表实锤 + 反汇编推断。

### 2.3 与脚本侧 `Destroy` 声明对照

| 对比项 | 脚本声明（Actor.uc:1063） | execDestroy 反汇编 | 一致性 | 证据 |
|---|---|---|---|---|
| native index | `native(279)` | index 279 → handler `0x0827a0e0`（T20-11 注册表） | 一致 | 符号表实锤 + 反汇编推断 |
| 签名 | `final function bool Destroy()` 无参 | 无实参拆箱，仅检查 0x42 结束标记 | 一致 | 反汇编推断 |
| 返回值 | `bool` | vtable+0xac 调用返回值写回结果指针 | 一致 | 反汇编推断 |
| 参数 | 无 | 无 | 一致 | 反汇编推断 |

> 无差异。

---

## 3. ULevel::DestroyActor 本体（任务 2）

### 3.1 函数签名与位置

| 项 | 值 | 证据 |
|---|---|---|
| 符号 | `_ZN6ULevel12DestroyActorEP6AActori` = `ULevel::DestroyActor(AActor*, int)` | nm 符号表实锤 |
| 地址 / 大小 | `0x081f0900` / 0x785（至下一函数 `ALevelInfo::GetDefaultPhysicsVolume` 0x081f1090 之前，实际代码至 0x081f1085） | objdump 符号表实锤 |
| 参数 | `this`=ULevel* (`[ebp+0x60]`), `victim`=AActor* (`[ebp+0x64]`), `int` flag (`[ebp+0x68]`) | 反汇编推断（栈偏移，非 DWARF） |
| 直接调用点 | **0 处**（全 ELF 无 `call/jmp 0x081f0900`） | 全文扫描，符号表实锤 + 反汇编推断 |

### 3.2 指令级行为（按执行顺序，伪代码）

```c
// ULevel::DestroyActor(AActor* victim, int bMod?); this = ULevel* (Level)
// 0x081f0900, size 0x785
bool DestroyActor(AActor* victim, int flag) {
    // ---- 递归守护（第 1 次）：0x081f0900-0x081f0921 ----
    counter = ds:0x85a9dc0; counter++; ds:0x85a9dc0 = counter;
    if (counter > 0x1fff) ds:0x85a1dc0[counter*4] = 0x08480033;   // 守护槽标记

    // ---- 拦截 1：victim == NULL ----
    if (victim == NULL) {                                         // test ebx,ebx ; je 0x81f0ee8
        appFailAssert(0x08480082, 0x116);                         // 0x81f0ee8
        jmp 0x81f0936;                                            // assert 后回到 IsValid 检查（异常恢复路径）
    }

    // ---- 拦截 2：!IsValid(victim) ----
    if (!UObject::IsValid(victim)) {                              // call 0x8150b70 ; test eax,eax ; je 0x81f0e1c
        appFailAssert(0x0847fdb9, 0x117);                         // 0x81f0e1c
        jmp 0x81f0946;                                            // 继续
    }

    // ---- 拦截 3：GIsEditor 标志 ----
    if (ds:0x85941e4 != 0) goto main_flow;                        // 0x81f094b ; jne 0x81f09fa

    // ---- 拦截 4：[victim+0x28] & 0x5 (bNoDelete 等) ----
    if (BYTE PTR [victim+0x28] & 0x5) {                           // 0x81f0953 ; test al,0x5 ; jne 0x81f09dd
        guard_decrement(); return 1;                              // 0x81f09dd
    }

    // ---- 拦截 5：[victim+0x28] & 0x10 (bDeleted) ----
    if (BYTE PTR [victim+0x28] & 0x10) {                          // 0x81f095f ; test al,0x10 ; jne 0x81f0dd0
        guard_decrement(); return 1;                              // 0x81f0dd0（已删除，视为已处理）
    }

    // ---- Pawn 路径：[victim+0x3d] == 4 ----
    if (BYTE PTR [victim+0x3d] == 0x4) {                          // 0x81f0967 ; je 0x81f0979
        Pawn* p = CastToPawn(victim);                             // 0x81f097c (0x81f4210)
        if (p != NULL) {
            esi = p->PlayerReplicationInfo? ([eax+0x268]);        // 0x81f0985
            if (esi != NULL) {
                // 搜索 UNetConnection 链表，向客户端发 Destroy 通知（vtable+0x74 @0x81f09da）
                ...;
            }
        }
    }
    // Pawn 路径结束后落入 0x81f09dd（guard_decrement, return 1）或主流程

main_flow:   // 0x081f09fa
    // ---- 递归守护（第 2 次）----
    counter = ds:0x85a9dc0; counter++; ds:0x85a9dc0 = counter;   // 0x81f09ff
    if (counter > 0x1fff) ds:0x85a1dc0[counter*4] = 0x08480048;

    // ---- Level Actor 数组线性查找 victim ----
    count = [Level+0x30];                                         // [ebp+0x30]
    if (count <= 0) goto not_found;                               // 0x81f0a1e-0x81f0a20
    array = [Level+0x2c];                                         // [ebp+0x2c]
    for (i=0; i<count; i++) {                                     // 0x81f0a22-0x81f0a46
        if (array[i] == victim) { index = i; goto found; }        // 0x81f0a25-0x81f0a3b
    }
not_found:
    GetFullName(victim); Logf("DestroyActor: %s not in level");   // 0x81f0a53-0x81f0a6c
    index = 0xFFFFFFFF;                                           // 0x81f0a71
    // 不直接返回，仍执行后续清理

found:   // 0x81f0e3d / 0x81f0f40
    [esp+0x2c] = index;                                           // 记录数组索引
    guard_decrement();                                            // 0x81f0a7f-0x81f0a82
    if (ds:0x8598c40 != 0) call [vtable+0x4];                     // 0x81f0a87-0x81f0ad3（某广播/通知）

    // ---- UObject 虚函数 +0x28 + RF_PendingKill 类标志 ----
    call [victim vtable+0x28];                                    // 0x81f0ad6-0x81f0adb
    or BYTE PTR [victim+0x1a8], 0x80;                             // 0x81f0ade（RF_PendingKill 类，反汇编推断）

    // ---- Destroyed 事件派发（在数组移除/Owner 清理之前）----
    Outer = [victim+0xc];                                         // 0x81f0ade
    if (Outer == NULL) goto no_outer;                             // 0x81f0aea ; je 0x81f0de0
    // 有 Outer：派发 Destroyed 事件（FName 索引 0x13d）
    fn = FindFunctionChecked(victim, FName@0x13d);                // 0x81f0b04-0x81f0b0f
    call Outer? vtable+0x14;                                      // 0x81f0b2b (call esi)
    // 注：此处 vtable+0x14 调用的具体事件名（Destroyed）由 FName 0x13d 对应，T20-16 负责解具体名称，本标 反汇编推断/未验证
    goto post_destroyed;

no_outer: // 0x81f0de0
    fn = FindFunctionChecked(victim, FName@0x086373d8);           // 0x81f0dea
    call vtable+0x14;                                             // 0x81f0e15
    jmp post_destroyed;

post_destroyed:  // 0x81f0b57
    call [victim vtable+0xb0];                                    // 0x81f0b57（具体事件/操作未解）

    // ---- Instigator 通知 ----
    instigator = [victim+0x9c];                                   // 0x81f0b62
    if (instigator != NULL) call [instigator vtable+0xc0];        // 0x81f0b6c-0x81f0bb7（通知，具体事件未解）

    // ---- 子 Actor 遍历通知 ----
    child_count = [victim+0x118];                                 // 0x81f0bc3
    for (i=0; i<child_count; i++) {                               // 0x81f0bd0-0x81f0c33
        child = [victim+0x114][i];
        if (child != NULL) call [child vtable+0xc0];              // 0x81f0c28（子 Actor 通知，如 SetOwner/ Destroyed）
    }

    // ---- 已删除短路 ----
    if (BYTE PTR [victim+0x28] & 0x10) {                          // 0x81f0c35 ; jne 0x81f0dd0
        guard_decrement(); return 1;
    }

    // ---- 递归守护（第 3 次）----
    counter = ds:0x85a9dc0; counter++; ds:0x85a9dc0 = counter;   // 0x81f0c3f-0x81f0c47
    if (counter > 0x1fff) ds:0x85a1dc0[counter*4] = 0x0848005e;

    // ---- Owner 清理：遍历 Level 数组，[actor+0x74] == victim → SetOwner(None) ----
    count = [Level+0x30];                                         // [ebp+0x30] @0x81f0c5e
    for (i=0; i<count; i++) {                                     // 0x81f0c65-0x81f0cae
        actor = array[i];
        if (actor == NULL) continue;
        if ([actor+0x74] == victim) {                             // 0x81f0c72 ; je 0x81f0ec8
            call AActor::SetOwner(actor, None);                   // 0x81f0ed0-0x81f0ed3 (目标 0x0819ca20) —— T20-09 对照
        }
        // 另一条件：[actor+0xc0] 中是否包含 victim（Owner 数组） → EndTouch(victim, actor, 1) @0x81f0ea7
        if ([actor+0xc0] > 0) {
            if (victim in [actor+0xbc] array) call AActor::EndTouch(victim, actor, 1); // 0x81f0c85-0x81f0e98
        }
    }

    // ---- Owner (victim 的 Owner) 的 Destroyed 通知 ----
    owner = [victim+0x74];                                        // 0x81f0cb5
    guard_decrement();                                            // 0x81f0cb8
    if (owner != NULL) {
        if ([owner+0xc] ... & 1) {                                // shrd ...3 & 1 @0x81f0cd5
            goto owner_notify;                                    // 0x81f0e55
        }
        if ([victim+0x28] & 0x10) goto done;                      // 0x81f0ce4
    }
owner_notify:   // 0x81f0e55
    fn = FindFunctionChecked(owner, FName@0x086373d0);            // 0x81f0e62-0x81f0e72
    call owner vtable+0x14;                                       // 0x81f0e8e（Owner 侧 Destroyed/通知，事件名未解）
    // 回到 0x81f0ce4 检查 bDeleted

    // ---- 其他对象通知（事件名未解）----
    if ([ebp+0x3c] != NULL) call [[ebp+0x3c] vtable+0x98](victim);   // 0x81f0cf5-0x81f0cfe
    if ([ebp+0x88] != NULL) { edx = [[ebp+0x88]+0x38]; if (edx != NULL) call [edx vtable+0x98](victim); } // 0x81f0d0e-0x81f0f77
    eax = [ebp+0xf4];
    if (eax != NULL) {
        if ([victim+0x1c4] & 0x1) call [[eax] vtable+0x10](victim);   // 0x81f0f09
        else call [[eax] vtable+0x24](victim);                        // 0x81f0d30
    }

    // ---- 渲染数据更新 ----
    victim->UpdateRenderData();                                   // 0x81f0d3c (0x81a1db0)

    // ---- Level Actor 数组移除：置 NULL 槽（与生成端 FArray3Add 配对）----
    if (array[index] == victim) {                                 // 0x81f0d50-0x81f0d52
        array[index] = NULL;                                      // 0x81f0d77  —— 数组移除（置 NULL，不收缩、不交换）
    } else {
        appFailAssert(0x08480072, 0x1b1);                         // 0x81f0d68（内部一致性断言，不应触发）
    }

    // ---- 置 bDeleted 标志（数组移除之后）----
    or BYTE PTR [victim+0x28], 0x10;                              // 0x81f0d82 —— bDeleted 置位（1 处）
    [victim+0x38] = ds:0x8557d40;                                 // 0x81f0d86（级数/时间戳，语义未解）

    // ---- 更多通知 ----
    eax = [[ebp+0x40]+0x34]; if (eax != NULL) call [eax vtable+0xb8](victim); // 0x81f0d89-0x81f0d9c

    // ---- 对象实际销毁标记：ConditionalDestroy（延迟 GC，非立即释放）----
    victim->ConditionalDestroy();                                 // 0x81f0da5 (0x8150d40)

    // ---- GIsEditor 路径：Level 通知 ----
    if (ds:0x85941e4 != 0) {                                      // 0x81f0daa
        call [[ebp+0x0] vtable+0xb0](1);                          // 0x81f0f20-0x81f0f2e（Level vtable+0xb0，如 ActorDestroyed）
        goto done;
    }

    // ---- 链入 pending 销毁链表（延迟回收，非立即 free）----
    [victim+0xc8] = [ebp+0xf8];                                   // 0x81f0db7
    [ebp+0xf8] = victim;                                          // 0x81f0dc3（pending 链表头）

done:    // 0x81f0dd0
    guard_decrement();                                            // ds:0x85a9dc0--
    return 1;                                                     // eax = 1（true）
}

// ---- 失败/拒绝分支汇总（均汇入 return 1 或 assert）----
reject_bNoDelete:   // [victim+0x28] & 0x5 → 0x81f09dd → return 1
reject_bDeleted:    // [victim+0x28] & 0x10 → 0x81f0dd0 → return 1
reject_null:        // victim == NULL → appFailAssert(0x08480082, 0x116)
reject_invalid:     // !IsValid → appFailAssert(0x0847fdb9, 0x117)
assert_array:       // array[index] != victim → appFailAssert(0x08480072, 0x1b1)
```

**分支目标去向（逐条交代，无未解释跳过核心写入）：**
- `victim==NULL`（`0x81f0930 → 0x81f0ee8`）：`appFailAssert(0x08480082, 0x116)`，assert 后 `jmp 0x81f0936` 回到 `IsValid` 检查（异常恢复桩）。
- `!IsValid`（`0x81f0940 → 0x81f0e1c`）：`appFailAssert(0x0847fdb9, 0x117)`，后 `jmp 0x81f0946` 继续。
- `&0x5`（`0x81f0959 → 0x81f09dd`）：`guard_decrement(); return 1;`（`0x81f09e5`，`eax=1`）。
- `&0x10` bDeleted（`0x81f0961 → 0x81f0dd0`）：`guard_decrement(); return 1;`（`0x81f09e5`）。
- 数组未找到（`0x81f0a20 → 0x81f0a48`）：记日志后 `index=0xFFFFFFFF`，继续执行清理（不拒绝）。
- 数组槽断言失败（`0x81f0d52 → 0x81f0d68`）：`appFailAssert(0x08480072, 0x1b1)`，不应触发。
- `bDeleted` 短路（`0x81f0c39 → 0x81f0dd0`）：已删除则提前返回。
- GIsEditor 路径（`0x81f0db1 → 0x81f0f20`）：Level `vtable+0xb0` 通知后 `jmp 0x81f0dd0`。
- 异常清理尾部（`0x81f1000-0x81f1085`）：多处 `jmp 0x81f0f82`，汇入 `Unwind_Resume` (0x810aed0) 前的守护递减。

**逐条行为与证据：**

1. **Level Actor 数组移除：** 生成端 `ULevel::SpawnActor` 经 `FArray3Add(&Level->ActorList, 4, 1)` (0x0811d8d0) 追加登记（T20-07）；销毁端在数组中线性查找 victim（0x81f0a1b–0x81f0a46），找到后 `array[index] = NULL`（0x81f0d77），**置 NULL 槽，不收缩、不交换删除**。与生成端同一数组配对。 —— 符号表实锤（`FArray3Add` 符号 `0x811d8d0`）+ 反汇编推断（`mov [esi],0x0` 写 NULL）。
2. **`bDeleted` 标记：** 置位于 `or [victim+0x28], 0x10`（0x81f0d82，**1 处**），在**数组移除之后**。检查 `bDeleted` 在多处（0x81f095f, 0x81f0b2d, 0x81f0bbd, 0x81f0c39, 0x81f0ce4），均为短路/重入保护，**不重复计数**。 —— 反汇编推断（偏移 0x28、位 0x10 来自指令，非 DWARF，标推断）。
3. **立即释放 vs 延迟回收：** `bDeleted` 置位后**不立即 free 内存**。紧接着调用 `UObject::ConditionalDestroy` (0x08150d40)（0x81f0da5）进行 GC 标记，并把 victim 链入 pending 销毁链表（`[victim+0xc8]=[ebp+0xf8]; [ebp+0xf8]=victim`，0x81f0db7–0x81f0dc3）。实际内存回收由 `UObject::CollectGarbage` (0x08153a00) 标记-清除执行，**DestroyActor 内不直接调用 CollectGarbage**（两者调用关系在本函数中未定位，标 未验证）。 —— 符号表实锤（`ConditionalDestroy` 0x8150d40、`CollectGarbage` 0x8153a00 符号）+ 反汇编推断（延迟链表语义）。
4. **`RF_PendingKill` 类标志：** `or [victim+0x1a8], 0x80`（0x81f0ade），推断为 PendingKill 类标志，语义未解，标 反汇编推断。
5. **Owner 清理（对照 T20-09）：** 遍历 Level 数组，对每个 `[actor+0x74] == victim` 的子 Actor 调用 `AActor::SetOwner(actor, None)`（0x81f0ed0–0x81f0ed3，目标 `0x0819ca20`），即销毁 victim 时把拥有 victim 的子 Actor Owner 清空。另外检查 `[actor+0xc0]`（Owner 关联数组）中是否包含 victim，包含则 `EndTouch(victim, actor, 1)`（0x81f0e98）。 victim 自身的 Owner (`[victim+0x74]`) 后收到 Destroyed 通知（0x81f0e55–0x81f0e8e）。 —— 符号表实锤（`call 819ca20` 目标符号）+ 反汇编推断（`[actor+0x74]` Owner 偏移，与 T20-09 一致）。
6. **Destroyed 等销毁事件派发：** 通过 `FindFunctionChecked`+`vtable+0x14`，**代码调用点 2 处、对应逻辑事件 2 个**：
   - victim 的 Destroyed 事件（FName 索引 0x13d，@0x81f0b04–0x81f0b2b；FName 具体名称由 T20-16 解，本标 反汇编推断/未验证）；
   - Owner 侧通知（FName@`0x086373d0`，@0x81f0e62–0x81f0e8e；事件名未解，标 反汇编推断/未验证）。
   其余 vtable 调用（+0xb0/@0x81f0b57, +0xc0/@0x81f0bb7/0x81f0c28, +0x98/@0x81f0cfe/0x81f0f77, +0x10/@0x81f0f12, +0x24/@0x81f0d39, +0xb8/@0x81f0d9c, Level +0xb0/@0x81f0f2e）事件名未解，标 反汇编推断/未验证。
   派发时序：**Destroyed 事件在数组移除（0x81f0d77）之前、Owner 清理（0x81f0c5e–0x81f0cae）之前或之间**（0x81f0b0f 在 0x81f0ad6 之后、0x81f0d77 之前），即事件派发**先于**数组移除和 bDeleted 置位。 —— 反汇编推断（指令先后顺序）。
7. **拒绝销毁条件（逐条给指令证据）：**
   - **(a) victim == NULL：** `test ebx,ebx` (0x81f092e)，`je 0x81f0ee8` → `appFailAssert(0x08480082, 0x116)`。（反汇编推断）
   - **(b) !IsValid：** `call 0x8150b70` (0x81f0939)，`test eax,eax; je 0x81f0e1c` → `appFailAssert(0x0847fdb9, 0x117)`。（符号表实锤 `IsValid` 0x8150b70 + 反汇编推断）
   - **(c) `[actor+0x28] & 0x5`（bNoDelete 等）：** `test al,0x5` (0x81f0957)，`jne 0x81f09dd` → `return 1`。（反汇编推断，字段语义未解，0x5 = bit0|bit2）
   - **(d) `[actor+0x28] & 0x10`（bDeleted）：** `test al,0x10` (0x81f095f)，`jne 0x81f0dd0` → `return 1`。（反汇编推断）
   - 未在 Level 数组找到（0x81f0a1b–0x81f0a46）：仅 `GetFullName` + Logf 记日志，**不拒绝**，仍执行清理。（反汇编推断）
8. **返回值语义：** DestroyActor 正常流程与拒绝条件（&0x5/&0x10）均返回 1（true，`0x81f09e5` `eax=1`）；仅 assert 路径不正常返回。execDestroy 把 `[vtable+0xac]` 的返回值（bool）写回脚本结果指针。脚本 `Destroy()` 返回 `bool`，与之对应。 —— 符号表实锤（`Destroy()` 声明返回 bool）+ 反汇编推断（返回值写回）。

---

## 4. 调用方清单（任务 3）

### 4.1 二进制内直接调用 `ULevel::DestroyActor` (0x081f0900)

| # | 调用点地址 | 所在函数 | 传参要点 | 作用 | 证据等级 |
|---|---|---|---|---|---|
| — | **无**（0 处） | — | — | 全 ELF 无 `call/jmp 0x081f0900` 指令；DestroyActor 经 vtable/ULevel 虚表或 execDestroy (`[vtable+0xac]`) 链间接调用 | 全文扫描，符号表实锤 + 反汇编推断 |

> `execDestroy` (0x0827a0e0) 本身**无直接调用点（0 处）**，经 VM `GNatives[279]` 分发。  
> `EditorDestroyActor` (0x081eb270) 是另一独立函数，非 `ULevel::DestroyActor` 调用点，不计入。

### 4.2 脚本侧 `Destroy(` 调用（rebuild/ 真实 `.uc` 源码）

- 统计口径：`rebuild/` 下 `*.uc`，排除注释行（`// Destroy(`）、`function Destroy/~Destroy` 声明、`Destroyed` 事件定义/调用、`lint_*`/`TREE_LINT`/`lint_fix_all`/`lint_tree*` 工具生成副本。
- **可执行 `Destroy(` 调用总数：536 处。**
- 按包分布（30 行，占全部 536 处）：

| 包 | 数量 |
|---|---:|
| Postal2Game | 91 |
| Inventory | 62 |
| Engine | 57 |
| BasePeople | 57 |
| FX | 38 |
| AWInventory | 37 |
| MultiBase | 20 |
| Postal2Holidays | 19 |
| People | 18 |
| AWPawns | 18 |
| AWPStuff | 16 |
| GameTypes | 15 |
| UBrowser | 14 |
| BaseFX | 13 |
| EDStuff | 12 |
| FPSGame | 11 |
| AWEffects | 9 |
| P2R | 5 |
| AIPack | 5 |
| MoreGame | 4 |
| MultiGame | 3 |
| FX2 | 3 |
| UWeb | 2 |
| WorkshopSample | 1 |
| UTServerAdmin | 1 |
| Shell | 1 |
| PostalArcade | 1 |
| Postal2Extras | 1 |
| MultiStuff | 1 |
| IpDrv | 1 |
| **总计** | **536** |

- **库存/武器/投射物/特效销毁相关调用（与 GUR-026/087 关联，对照 T20-07 生成端 28 处，共 75 处，逐条见 CSV）：**

| 文件:行 | 调用表达式 | 对应生成端（T20-07） |
|---|---|---|
| `rebuild/Engine/Classes/Inventory.uc:173` | `ThirdPersonActor.Destroy()` | `Inventory.uc:64` `Spawn(AttachmentClass,Owner)` |
| `rebuild/Engine/Classes/Inventory.uc:99` | `ThirdPersonActor.Destroy()` | 同上 |
| `rebuild/Engine/Classes/Pawn.uc:1187` | `Inv.Destroy()` | `Pawn.uc:661` `Spawn(WeaponClass)` |
| `rebuild/Engine/Classes/Pickup.uc:52` | `Inventory.Destroy()` | 拾取生成 |
| `rebuild/Engine/Classes/GameInfo.uc:1313` | `Inv.Destroy()` | 游戏初始化生成 |
| `rebuild/Postal2Game/Classes/P2Pawn.uc:3191` | `currinv.Destroy()` | `P2Pawn.uc:2994` `Spawn(MakeMe, self)` |
| `rebuild/Postal2Game/Classes/P2Pawn.uc:3198` | `currinv.Destroy()` | `P2Pawn.uc:3076` `Spawn(InventoryClass, self)` |
| `rebuild/Postal2Game/Classes/P2Pawn.uc:3450` | `Inv.Destroy()` | DeleteInventory 路径 |
| `rebuild/Inventory/Classes/GrenadeProjectile.uc:369` | `gp.Destroy()` | 投射物生成 |
| `rebuild/Inventory/Classes/LauncherProjectile.uc:65/467/498` | `FTrail.Destroy()` | 轨迹特效生成 |
| `rebuild/EDStuff/Classes/GrenadeLauncherWeapon.uc:126/440/501` | `HandGrenade.Destroy()` | 手雷生成 |
| 其余 64 处 | 见 CSV | 各自生成端 |

> 其余 461 处（536 − 75）按上表包分布，不逐条贴。库存/武器/投射物销毁主要集中在 `Inventory`/`Postal2Game`/`Engine`/`EDStuff`/`BaseFX`/`AWInventory` 等包，与 T20-07 生成端的 28 处 Spawn 调用形成生成→销毁配对关系（静态配对，对象是否被正确 Destroy 仍须运行时）。

---

## 5. 未决收尾：GUR-016/017/021/022/023/024/025/026/027/087（任务 4）

| 未决 | 子问题 | 本步能否静态关闭 | 判定依据 | 剩余状态 |
|---|---|---|---|---|
| **GUR-016** | 预销毁事件名（FName 索引 0x13d） | **部分** | DestroyActor 派发 Destroyed 事件使用 FName 0x13d（0x81f0b04），与 T20-16 一致；具体名称待 T20-16 解 | 保留（T20-16 范围） |
| **GUR-017** | `Destroyed` dispatch 是否运行于每条销毁路径 | **部分** | Destroyed 事件（0x81f0b0f）在数组移除/bDeleted 之前派发；但 bDeleted/&0x5 拒绝路径不派发 | 运行时实际触发未验证 |
| **GUR-021** | LostChild 有否 script handler | **不能关闭** | 属脚本层，与 DestroyActor 原生流程无直接绑定 | 保留 |
| **GUR-022** | LostChild dispatch out-param 身份 | **不能关闭** | 同上 | 保留 |
| **GUR-023** | DestroyActor 预销毁事件守卫分支 | **部分** | `&0x10` bDeleted / `&0x5` 拒绝条件有指令证据；守卫具体语义未解 | 保留 |
| **GUR-024** | `ULevel::DestroyActor` 是否每条路径执行预销毁事件 | **部分** | 事件派发在 0x81f0b0f，但拒绝/提前返回路径（0x81f09dd/0x81f0dd0）不派发 | 运行时未验证 |
| **GUR-025** | `AActor::Destroy` 触摸引用清理循环 | **部分** | 子 Actor 遍历（0x81f0bc3–0x81f0c33）清理子对象 Owner/EndTouch；精确循环语义未解 | 保留 |
| **GUR-026** | 完成销毁的 30 条原生生命周期索赔 | **销毁端已闭** | 销毁端完整：Destroyed 事件 → 数组置 NULL → bDeleted → ConditionalDestroy；与生成端配对 | 生成-销毁配对对等、跨关卡守恒仍须运行时（GUR-087） |
| **GUR-027** | PRI/GRI 清理是否无条件且运行时完整 | **不能关闭** | PRI 相关（[victim+0x9c] Instigator 通知 @0x81f0b62）有指令，但 PRI/GRI 跨关卡清理完整性未证 | 保留（运行时） |
| **GUR-087** | 对象守恒与生命周期完整性（生成→销毁对等） | **静态可走部分，剩余须运行时** | 数组登记/移除配对（FArray3Add ↔ 置 NULL 槽）有指令证据；bDeleted 标记配对有指令；但对象是否被正确 Destroy、引用是否悬垂、跨关卡对象是否同一，**静态不可证** | 保留 `OPEN_BLOCKED_BY_NATIVE / PARTIAL`（运行时） |

**GUR-087 生成-销毁配对静态能走多远：**
- 能走：生成端 `FArray3Add` 追加登记（T20-07）；销毁端数组线性查找 + 置 NULL 槽（同一数组）；bDeleted 置位；ConditionalDestroy 标记；pending 链表。配对关系在结构层成立。
- 剩余缺口：脚本是否对每个 Spawn 都调用 Destroy；对象销毁时引用是否被置空（悬垂指针）；跨关卡旅行中对象是否被销毁或重新生成（与 T20-08/T20-20 相关）；这些须运行时。

---

## 6. 附带复核：T20-07 两处存疑（不改 T20-07 报告）

### 复核 (a)：execSpawn 读入的 SpawnTag ([esp+0x64]) 最终去向

**结论：SpawnTag 被拆箱读入 [esp+0x64] 后，未传入 `ULevel::SpawnActor` 的 FName 参数；SpawnActor 的 `InName` 恒为 `NULL/None`。T20-07 报告中 "Name=NULL" 属实。**

依据：execSpawn 把 SpawnTag 读入 `[esp+0x64]`（0x828112c–0x828116c），但在构造 `SpawnActor` 调用参数栈帧（0x828131f–0x828139a）时，`stack[0x08]`（FName InName 槽）被置 `0x0`（`mov DWORD PTR [esp+0x8],0x0` @0x828135d），**未使用** `[esp+0x64]`。故 SpawnTag 经拆箱后被丢弃，SpawnActor 的 Name 参数恒为 None。证据等级：反汇编推断。

### 复核 (b)：execSpawn 传参栈偏移与 SpawnActor 原生签名对位；Owner 槽；"Owner 归 LevelInfo" 是否需修正

**结论：无需修正。“Owner 归 LevelInfo”结论成立。**

依据：execSpawn 向 `SpawnActor` 传参时做了参数重排（0x828131f–0x828139a）：
- `stack[0x00]` = Level (`[ebx+0x84]`)
- `stack[0x04]` = SpawnClass (`[esp+0x5c]`)
- `stack[0x08]` = NULL（FName InName，见复核 a）
- `stack[0x0c..0x14]` = Location
- `stack[0x18..0x20]` = Rotation
- `stack[0x24/0x28/0x2c]` = 0（额外 int/int/flag）
- `stack[0x30]` = SpawnOwner（`[esp+0x60]`，**脚本 owner 落在第 5 个实参槽，不传 0**）
- `stack[0x34]` = 额外可选参数（`[esp+0x6c]`）
- `stack[0x3c]` = &SpawnPropertyText；`stack[0x40]` = &SpawnPropertyValue

故脚本 `SpawnOwner` 确实传给了 `SpawnActor` 的 Owner 参数（第 5 槽，非 0）。但 `ULevel::SpawnActor` 内部（0x81f2600）随即 `call AActor::SetOwner(newActor, LevelInfo)`，把新 Actor 的 Owner **正式设为 LevelInfo**（T20-09 已确认 `AActor::SetOwner` 写 `this+0x74`）。因此传入的 `SpawnOwner` 被 `SetOwner(LevelInfo)` 覆盖，最终 Owner 归 LevelInfo。结论成立，无需修正。证据等级：反汇编推断。

---

## 7. 映射 CSV（`native/11_NATIVE_DESTROY_CALLSITES.csv`）

共 **107 行数据**（表头另 1 行，全表 108 行，9 列）：

| 部分 | 行数 | 说明 |
|---|---:|---|
| 二进制 `execDestroy` 本体条目 | 1 | 地址 `0827a0e0`，标注无直接调用点（VM 经 GNatives[279]） |
| 二进制 `DestroyActor` 本体条目 | 1 | 标注无直接调用点（经 vtable/间接调用） |
| 脚本按包分布 | 30 | 536 处 `Destroy(` 可执行调用的包分布（Postal2Game 91 … IpDrv 1） |
| 脚本库存/武器/投射物逐条 | 75 | 与 GUR-026/087 关联，文件:line 逐列（对照 T20-07 生成端 28 处） |

列语义（写死，全表照用）：`scope,target,address,file,line,argument,travel_inventory_relevant,evidence_level,note`。地址列仅放无 `0x` 的 8 位十六进制地址；脚本行地址留空；文件路径单列；含逗号字段已加引号；无 BOM。

---

## 8. 核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| execDestroy 函数 | 0x0827a0e0, size 0x88 | 已反汇编全函数 | ✅ |
| ULevel::DestroyActor 函数 | 0x081f0900, size 0x785 | 已反汇编全函数 | ✅ |
| 二进制直接调用 execDestroy | 0 处 | 0 处（实扫确认，VM 经 GNatives[279]） | ✅ |
| 二进制直接调用 DestroyActor | 0 处 | 0 处（实扫确认，vtable/间接调用） | ✅ |
| bDeleted 置位 | 1 处 | 1 处（0x81f0d82，[actor+0x28]&0x10） | ✅ |
| Destroyed 事件派发（FindFunctionChecked+vtable+0x14） | 代码调用点 2 处 / 逻辑事件 2 个 | 2 处代码调用点：victim FName 0x13d @0x81f0b0f、Owner FName@0x086373d0 @0x81f0e8e；对应 2 个逻辑事件（victim Destroyed、Owner 通知） | ✅ |
| 数组移除（置 NULL 槽） | 1 处 | 1 处（0x81f0d77，[slot]=0） | ✅ |
| ConditionalDestroy | 1 处 | 1 处（0x81f0da5，0x8150d40） | ✅ |
| CollectGarbage 入口符号 | 0x08153a00 | 定位到符号，DestroyActor 内不直接调用 | ✅（未验证调用关系） |
| 脚本 Destroy( 可执行调用 | 536 处 | 536 处 | ✅ |
| CSV 数据行数 | 107 | 107（2 二进制 + 30 包分布 + 75 库存武器投射物） | ✅ |
| CSV 每行列数 | 9 | 全表 9 列，无畸形 | ✅ |
| 仅 `native/` 新增 | 是 | `NATIVE_DESTROY_REPORT.md`、`11_NATIVE_DESTROY_CALLSITES.csv` | ✅ |
| 运行时未写成已验证 | 是 | 全文标注 反汇编推断/脚本源码（行为未动态验证） | ✅ |

---

## 9. 结论

1. **execDestroy（0x0827a0e0）** 仅为 exec 入口桩：`Destroy()` 无实参，检查 0x42 结束标记后 `call [victim vtable+0xac]`，把 bool 写回结果。**无直接调用者（0 处）**，VM 经 `GNatives[279]` 分发（index 279，handler `0x0827a0e0`，T20-11 已确认）。
2. **DestroyActor（0x081f0900）** 为真正实现：拦截（空/无效/bNoDelete/bDeleted）→ 数组查找 → Destroyed 事件（FName 0x13d）→ 子 Actor/Instigator/Owner 通知 → **Owner 清理**（`SetOwner(None)`，对照 T20-09）→ 数组槽置 NULL（移除）→ 置 `bDeleted` → `ConditionalDestroy` → 链入 pending 链表 → 由 `CollectGarbage` 回收。**不立即释放**，DestroyActor 内不直接调 CollectGarbage。
3. **拒绝条件：** victim==NULL/!IsValid（assert）、`[actor+0x28]&0x5`（bNoDelete 等）、`[actor+0x28]&0x10`（bDeleted），均返回 1（视为已处理）；未在数组找到仅记日志不拒绝。
4. **与生成端配对：** 生成端 `FArray3Add` 追加（T20-07）；销毁端置 NULL 槽，同一数组配对；bDeleted 标记配对。结构层配对成立，对象是否被正确 Destroy、悬垂引用、跨关卡守恒仍须运行时（GUR-087）。
5. **调用点计数：** 二进制直接调 DestroyActor/execDestroy 均 0 处；脚本 `Destroy(` 536 处，其中库存/武器/投射物/特效 75 处单独列出。
6. **附带复核 T20-07：** (a) SpawnTag 被读入但未传入 SpawnActor（InName 恒 NULL，"Name=NULL" 属实）；(b) 脚本 owner 传第 5 槽（非 0），但 SpawnActor 内经 `SetOwner(LevelInfo)` 覆盖，"Owner 归 LevelInfo" 结论成立，无需修正。
7. **GUR-016/017/021/022/023/024/025/026/027/087：** GUR-026 销毁端可闭；GUR-025 部分（子 Actor 遍历与 Owner/EndTouch 清理有指令证据，精确循环语义未解）；GUR-016/017/023/024 部分（指令证据有，运行时未验证）；GUR-021/022/027/087 不能静态闭（须运行时）。与 T20-20/T20-08 边界已划清。

---

**提交信息：** `Add T20-06 Destroy chain exec/native analysis and callsites (step 5)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** `a4035ad9`（amend 前 HEAD；报告文件自包含提交 SHA，`git commit --amend` 会改写提交内容，故记载值与最终 HEAD 可能不完全一致，以 `git log -1 --oneline` 的实际 HEAD 为准）  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
