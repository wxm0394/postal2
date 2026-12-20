# native/NATIVE_SPAWN_REPORT.md

**项目：** POSTAL 2 v5100 原生层深挖第 4 步 — T20-07 Spawn 桥（自包含）  
**基线：** 分支 `rebuild/stp-ucc-trial`，父提交 `87c9a0c4`（T20-09 SetOwner，含 `native/NATIVE_SETOWNER_REPORT.md` + `09_NATIVE_SETOWNER_CALLSITES.csv`）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info，BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_SPAWN_REPORT.md` + `native/10_NATIVE_SPAWN_CALLSITES.csv`  
**证据等级约定：** 符号表实锤（nm/objdump 符号与地址）/ 反汇编推断（从 `.text` 指令推导，非符号表地址）/ 未验证（运行时实际行为未观测，不得写成已验证）。  
**只读声明：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；所有新增产出仅位于 `native/`。  
**CSV 对账：** `native/10_NATIVE_SPAWN_CALLSITES.csv` 表头 1 行 + 数据行 **54 行**（2 行二进制 + 24 行脚本按包分布 + 28 行库存/武器/投射物逐条），全表 9 列，含逗号字段已加引号，地址列仅放无 `0x` 的 8 位十六进制地址，文件路径单列。

---

## 1. 执行概要与核心结论

- `AActor::execSpawn` (0x08281090, size 0x61c) 是 exec 入口桩：从字节码拆解 `SpawnClass/SpawnOwner/SpawnTag/SpawnLocation/SpawnRotation`（及 1 个额外可选参数），将 Location/Rotation 的缺省值置为当前 Actor 位置/旋转，再通过 **Level 对象的 vtable+0xb4** 调用原生 `ULevel::SpawnActor`，把新 Actor 指针写回 Result 指针。自身**不分配对象、不挂链表、不派发事件**。
- 全 ELF `.text` **无 `call/jmp 0x08281090` 的直接调用点（0 处）**，已实扫确认；execSpawn 仅通过 VM `GNatives[278]` 分发（T20-11 注册表：index 278 → handler `0x08281090`，按类表 `GEngineAActorNatives` slot 34，注册调用点 `0x081117e4`）。
- `ULevel::SpawnActor` (0x081f20a0, size 0xb79) 是真正实现：`UObject::StaticConstructObject` 分配/构造 → `FArray3Add` 挂入 Level Actor 数组 → 写 Location/Rotation/LevelInfo → 经 `AActor::SetOwner` (0x819ca20) 把新 Actor 归属 LevelInfo → 派发初始化事件（4 处 `FindFunctionChecked`+`vtable+0x14`，事件名未解） → `UpdateRenderData` → 碰撞/重叠校验失败则拒绝并记日志返回 NULL。
- 二进制内直接调用 `ULevel::SpawnActor` 的原生调用点共 **1 处**：`0x81f881f`（位于 `ULevel::ULevel(UEngine*,int)` 构造函数内，Level 构造时 spawn brush，**非游戏逻辑 `Spawn()` 调用**）。`SpawnPlayActor` (0x081f2c20) 无直接调用 `SpawnActor`（全文仅此 1 处调用点），二者关系仅为“同为生成入口”，SpawnPlayActor 属 T20-08 范围，本步只标边界。
- 脚本侧（`rebuild/` 真实 `.uc` 源码，排除注释与 `lint_*`/`TREE_LINT` 等工具生成副本）`Spawn(` 可执行调用共 **240 处**，按包分布见 §5；其中库存/武器/投射物/特效生成相关调用 **28 处** 单独列文件:行（与 GUR-026/087 关联）。
- 与脚本声明 `Actor.uc:1040` 对照：参数拆箱顺序（Class, Owner, Tag, Location, Rotation）与声明一致，但 **execSpawn 向 `SpawnActor` 传参时做了参数重排（Owner 被移至 Location/Rotation 之后，与 `SpawnActor` 原生签名对齐）**，且声明中的 `SpawnSkin` (Material)、`bUseSpawnProperties` (bool) 在 exec 层仅见 1 个额外参数，`bUseSpawnProperties` 未见明显处理（标 未验证）。

> **运行时边界：** 所有“实际调用/执行/失败触发”结论均为静态推断，未做游戏运行或动态观测，标注为 反汇编推断/未验证，不写成已验证。

---

## 2. execSpawn 入口桩（任务 1）

### 2.1 函数签名与位置

| 项 | 值 | 证据 |
|---|---|---|
| 符号 | `_ZN6AActor9execSpawnER6FFramePv` = `AActor::execSpawn(FFrame&, void*)` | nm 符号表实锤 |
| 地址 / 大小 | `0x08281090` / 0x61c（至下一函数边界 `0x082816ac`） | objdump 符号表实锤 |
| 数据对象 | `intAActorexecSpawn` @ `0x0855aab4`（8 字节 member-function-pointer：handler `0x08281090`，adj 0） | readelf/nm 符号表实锤 + 反汇编推断 |
| 注册 | `GRegisterNative(278, &intAActorexecSpawn)`，调用点 `0x081117e4`（`_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE`） | T20-11 注册表，符号表实锤 + 反汇编推断 |
| 直接调用点（二进制） | **0 处**（已实扫全 `.text`，无 `call/jmp 0x08281090`） | 全文扫描，符号表实锤 + 反汇编推断 |
| 分发方式 | VM 通过 `GNatives[278]` 间接调用 handler | 反汇编推断（exec 机制通用语义） |

### 2.2 指令级行为（伪代码）

```c
// AActor::execSpawn(FFrame *Stack, void *Result)
// 0x08281090, size 0x61c
// ebx = this/AActor* 上下文（用于取缺省位置/旋转 [ebx+0xe0..0xf4]）
// esi = FFrame*（[esi+0xc] Code 指针，[esi+0x8] Locals）
actor* execSpawn(FFrame *Stack, void *Result) {
    // ---- 第 1 个参数：SpawnClass (class<actor>) ----
    pc = Stack->Code; Stack->Code = pc + 1;           // [esi+0xc]++
    b = *pc;                                          // 字节码类型标记
    handler = GNatives[b].handler;                    // [edx*8 + 0x085995c0]
    adj   = GNatives[b].adj;                          // [edx*8 + 0x085995c4]
    ecx = Stack->Locals + adj;
    if (handler.flag & 1) { ecx = *(void**)ecx; handler = *(void**)(ecx + handler - 1); }  // 间接寻址
    SpawnClass = read_param(handler, Stack, &out);    // 写入 [esp+0x5c]

    // ---- 第 2 个参数：SpawnOwner (actor) -> [esp+0x60] ----
    ...同机制读 actor 引用... → [esp+0x60]

    // ---- 第 3 个参数：SpawnTag (name) -> [esp+0x64] ----
    ...同机制读 name... → [esp+0x64]

    // ---- 第 4~6 个参数：SpawnLocation (vector, 3 floats) -> [esp+0x70,0x74,0x78] ----
    // 缺省值 = 当前 Actor 位置 [ebx+0xe0],[ebx+0xe4],[ebx+0xe8]，再按分量逐个从字节码覆盖
    locX = (bytecode provides) ? read_float() : this->Location.X;   // [ebx+0xe0]
    locY = (bytecode provides) ? read_float() : this->Location.Y;   // [ebx+0xe4]
    locZ = (bytecode provides) ? read_float() : this->Location.Z;   // [ebx+0xe8]

    // ---- 第 7~9 个参数：SpawnRotation (rotator, 3 floats) -> [esp+0x7c,0x80,0x84] ----
    // 缺省值 = 当前 Actor 旋转 [ebx+0xec],[ebx+0xf0],[ebx+0xf4]
    rotYaw = (bytecode provides) ? read_float() : this->Rotation.Yaw;   // [ebx+0xec]
    rotPitch = (bytecode provides) ? read_float() : this->Rotation.Pitch; // [ebx+0xf0]
    rotRoll = (bytecode provides) ? read_float() : this->Rotation.Roll;   // [ebx+0xf4]

    // ---- 第 10 个额外可选参数（可能 SpawnSkin Material，或 bUseSpawnProperties 相关）-> [esp+0x6c] ----
    extra = read_param(...);                          // [esp+0x6c]
    if (next_bytecode == 0x42) {                      // 0x42：可选参数结束/None 标记（反汇编推断）
        goto handle_no_extra;                         // 0x082815c8：再读一个对象引用后汇入末尾
    }
    if (extra == 0) { goto no_extra_path; }           // 0x08281478：检查 SpawnClass 为空后汇入末尾
    // 否则继续处理 extra（可能 SpawnSkin），详细分支目标见下文

    // ---- 构造 SpawnActor 调用参数（参数重排：与 SpawnActor 原生签名对齐）----
    // SpawnActor(UClass*, FName, FVector, FRotator, AActor*, int, int, AActor*, UMaterial*, TArray<FString>&, ...)
    stack[0x00] = Level;                              // [ebx+0x84] = this->Level (this 指针)
    stack[0x04] = SpawnClass;                         // [esp+0x5c]
    stack[0x08] = NULL;                               // FName InName 缺省 None
    stack[0x0c..0x14] = locX,locY,locZ;               // FVector Location
    stack[0x18..0x20] = rotYaw,rotPitch,rotRoll;      // FRotator Rotation
    stack[0x24]=0, stack[0x28]=0, stack[0x2c]=0;      // 额外 int/int/flag 缺省 0
    stack[0x30] = SpawnOwner;                         // [esp+0x60] (Owner 移至 Location/Rotation 之后)
    stack[0x34] = extra;                              // [esp+0x6c]
    stack[0x38] = ...;
    stack[0x3c] = &SpawnPropertyText (TArray<FString>);
    stack[0x40] = &SpawnPropertyValue;
    spawnActor_fn = *(void**)(*(int*)Level + 0xb4);   // Level vtable+0xb4 = ULevel::SpawnActor
    newActor = call spawnActor_fn(Level, SpawnClass, NULL, loc, rot, SpawnOwner, ...);

    // ---- 返回值写回 ----
    *(actor**)(Result_ptr) = newActor;                // [esp+0xc8] 处的 Result 指针 = edi
    return;
handle_no_extra:   // 0x082815c8：读 1 个对象引用后跳回末尾 0x082812bb
    ...读 SpawnSkin/对象引用... → jmp 0x082812bb（继续检查 extra==0 路径）
no_extra_path:     // 0x08281478：若 SpawnClass 为空则 edi=NULL，否则按 extra 路径继续
    ...若 SpawnClass==0 -> edi=0 -> 写回 Result 返回 NULL...
end:   // 0x082815b4：mov [Result_ptr], edi; add esp,0xac; ret
```

**分支目标去向（逐条交代，无未解释跳过）：**
- `0x42` 字节码标记分支（`0x082812b5 → 0x082815c8`）：表示可选参数结束，跳到 `0x082815c8` 再读 1 个对象引用（可能 SpawnSkin），随后 `jmp 0x082812bb` 回到 `extra==0` 检查，汇入末尾写回。
- `extra == 0` 分支（`0x082812c1 → 0x08281478`）：跳到 `0x08281478`，检查 `SpawnClass` 是否为空；为空则 `edi=NULL`，否则按 `extra` 非零路径继续构造参数，最终汇入 `0x082815b4` 写回返回值。
- `SpawnClass == 0` 分支（`0x0828147e → 0x08281620`）：`edi = 0`，跳 `0x082815b4` 写回 NULL 返回。
- 异常/清理路径（`0x08281630-0x082816ac`）：`TArray<FString>` 析构 `8121ed0` 后 `Unwind_Resume` (`810aed0`)，抛异常向上传播，不静默吞掉。

**逐条行为与证据：**

1. **参数拆箱顺序：** 按声明顺序依次读 `SpawnClass`、`SpawnOwner`、`SpawnTag`、`SpawnLocation`（3 分量，缺省当前 Actor 位置 `[ebx+0xe0/0xe4/0xe8]`）、`SpawnRotation`（3 分量，缺省当前 Actor 旋转 `[ebx+0xec/0xf0/0xf4]`），再读 1 个额外可选参数 `[esp+0x6c]`。每个参数均经 `GNatives` 索引表的参数读取 native 完成（同 Unreal exec 通用机制）。 —— 反汇编推断（指令序列；`GNatives` 用作参数读取分发表）。
2. **缺省值处理：** Location/Rotation 若字节码未提供，保留当前 Actor 的位置/旋转（`mov [ebx+0xe0..0xe8]` → `[esp+0x70..0x78]`，`mov [ebx+0xec..0xf4]` → `[esp+0x7c..0x84]`），即“默认以 spawner 所在位置/朝向生成”。 —— 反汇编推断。
3. **返回值写回：** execSpawn 不直接返回新 Actor，而是把 `ULevel::SpawnActor` 的返回值（`edi`）写回 `Result` 指针 `[esp+0xc8]` 处（`mov [eax], edi` where `eax=[esp+0xc8]`），供 VM 赋值给脚本变量。 —— 符号表实锤（`call` 目标返回值在 eax）+ 反汇编推断（写回位置）。
4. **最终原生目标：** 经 `Level` 对象（`[ebx+0x84]`）的 vtable+0xb4 调用 `ULevel::SpawnActor`（`call eax` where `eax=[[Level]+0xb4]`），传参已重排为 `SpawnActor` 原生签名（Class, Name(None), Location, Rotation, Owner, ...）。 —— 符号表实锤（`ULevel::SpawnActor` 符号 `0x81f20a0`）+ 反汇编推断（vtable 偏移 0xb4 来自指令，非 DWARF，标推断）。
5. **无直接调用者：** 全 ELF `.text` 无 `call/jmp 0x08281090`；execSpawn 仅通过 VM 按索引 278 分发。 —— 全文扫描，符号表实锤 + 反汇编推断。

---

## 3. ULevel::SpawnActor 本体（任务 2）

### 3.1 函数签名与位置

| 项 | 值 | 证据 |
|---|---|---|
| 符号 | `_ZN6ULevel10SpawnActorEP6UClass5FName7FVector8FRotatorP6AActoriiS6_P5APawnP9UMaterial6TArrayI7FStringESD_` | nm 符号表实锤 |
| 地址 / 大小 | `0x081f20a0` / 0xb79（至 `0x081f2c19`，下一函数 `0x081f2c20` 为 `SpawnPlayActor`） | objdump 符号表实锤 |
| 原生签名 | `ULevel::SpawnActor(UClass* SpawnClass, FName InName, FVector Location, FRotator Rotation, AActor* Owner, int, int, AActor*, UMaterial*, TArray<FString>&, ...)` | nm 解码符号表实锤 |
| 数据对象 | 无独立 exec 数据对象（SpawnActor 非 exec 入口） | — |

### 3.2 指令级行为（伪代码）

```c
// ULevel::SpawnActor(UClass* SpawnClass, FName InName, FVector Location, FRotator Rotation,
//                    AActor* Owner, int a1, int a2, AActor* a3, UMaterial* Skin,
//                    TArray<FString>& SpawnPropertyText, ...)
// 0x081f20a0, size 0xb79
// this = ULevel* (Level)
AActor* SpawnActor(...) {
    // ---- 递归守护计数器（第 1 次）----
    counter = ds:0x85a9dc0; counter++; ds:0x85a9dc0 = counter;
    if (counter <= 0x1fff) ds:0x85a1dc0[counter*4] = 0x0846a755;  // 守护槽标记

    // ---- 失败条件 1：全局 spawn 标志位 ----
    if (BYTE PTR ds:0x85628c8 & 0x4) {           // 某全局 spawn 相关标志（语义未解）
        Logf(0x08480284, 0x34b);                 // 记日志
        goto recheck_class;                      // 0x081f20d7：重新检查 SpawnClass
    }

    // ---- 失败条件 2：SpawnClass 为抽象类（UClass+0x1c bit1）----
    if (BYTE PTR [SpawnClass+0x1c] & 0x2) {      // UClass+0x1c bit1，推断为 CLASS_Abstract
        return NULL;                             // 0x081f21b8：xor eax,eax 返回 NULL
    }

    // ---- 失败条件 3：SpawnClass 为空/None ----
    if (SpawnClass == NULL) {                    // test ebp,ebp (反汇编推断：ebp 关联 SpawnClass/名)
        Logf(0x084802d8, 0x2ff);                 // 记日志
        return NULL;                             // 0x081f2a30
    }

    // ---- 处理 SpawnPropertyText 数组（可选属性文本）----
    if (SpawnPropertyText.Count > 0) { ... }     // 遍历属性，FindField + 设置属性值（0x081f23c6-0x081f245c）

    // ---- 对象分配/构造：UObject::StaticConstructObject ----
    newActor = StaticConstructObject(SpawnClass, ..., Name, ..., );   // 0x0815a6c0
    array_index = FArray3Add(&Level->ActorList, 4, 1);                // 0x0811d8d0，挂入 Level Actor 数组
    Level->ActorList[array_index] = newActor;                         // 0x081f2397：写入数组槽（关卡 Actor 数组登记）
    ds:0x85a9dc0++; ds:0x85a1dc0[counter*4] = 0x0846a7fd;           // 递归守护第 2 次

    // ---- 字段初始化 ----
    newActor->some_field_0x48 = Owner;        // 调用方传入 owner 暂存于 0x48（反汇编推断，非 Owner 主字段 0x74）
    newActor->LevelInfo = GetLevelInfo();     // [esi+0xa0] = LevelInfo（0x081f247c-0x081f2481）
    newActor->unk_0xa4 = 0xffffffff; newActor->unk_0xa8 = 0;          // 标记
    newActor->unk_0x80 = GetLevelInfo();      // [esi+0x80]
    newActor->unk_0x84 = Level;               // [esi+0x84] = Level
    // bCollideActors / bCollideWorld 等标志（[esi+0x28] bit5 等）根据 Level 设置

    // ---- Instigator / Owner 关联 ----
    if (newActor->InstigatorArrayCount > 0) { newActor->InstigatorArray[0] = a3; }  // 0x081f24dd-0x081f24f8
    // 字节码标记交换（[esi+0x3d]/[esi+0x3e] swap，反汇编推断）

    // ---- Location / Rotation 写入 ----
    newActor->Location = Location (0xe0,0xe4,0xe8);   // 0x081f254d-0x081f2595
    newActor->Rotation = Rotation (0xec,0xf0,0xf4);   // 同上
    if (byte [newActor+0x1c4] & 0x1) {
        // 有 Owner 时调用 Owner 的某 vtable+0x10 函数（可能 Touch/Notify，事件名未解）
        call [*(void**)(Owner)+0x10](Owner, newActor);  // 0x081f270f-0x081f2718
    }

    // ---- Owner 最终归属：经 AActor::SetOwner 设为 LevelInfo（与 T20-09 对照）----
    // 关键点：传入的 Owner 参数仅暂存于 0x48，最终 Owner 字段（0x74，见 T20-09）经 SetOwner 设为 LevelInfo
    call AActor::SetOwner(newActor, LevelInfo);       // 0x081f25fc-0x081f2600，目标 0x0819ca20
    // 因此 Spawn 内部最终 Owner = LevelInfo，而非脚本传入 owner（传入 owner 被覆盖/未作为最终 Owner）

    // ---- 初始化事件派发（4 处 FindFunctionChecked + vtable+0x14，事件名未解）----
    fn1 = FindFunctionChecked(newActor, FName@0x086372fc); call vtable+0x14;   // 0x081f2642-0x081f2662（事件 1，推断 PreBeginPlay 类）
    if ([newActor+0x28] & 0x10) return NULL;          // bDeleted，失败
    fn2 = FindFunctionChecked(newActor, FName@0x08637300); call vtable+0x14;   // 0x081f2687-0x081f26a3（事件 2，推断 PostBeginPlay 类）
    if ([newActor+0x28] & 0x10) return NULL;          // bDeleted，失败

    // ---- 额外 vtable 调用（[eax+0x108]，可能 SetInitialStates/PostNetInit 等）----
    call [*(void**)(newActor)+0x108](1, ...);         // 0x081f26cb
    newActor->UpdateRenderData();                     // 0x081f26d1-0x081f26d4（0x81a1db0）

    // ---- 碰撞/重叠校验失败则拒绝 ----
    if (flags || unk_0x98) { goto render_check; }     // 0x081f26d9-0x081f26e4
    if (GIsEditor != 0) goto render_check;            // ds:0x85941e4
    if ([newActor+0x1c4] & 0x1) {
        if (Owner != NULL) call [*(void**)(Owner)+0x10](Owner, newActor);  // 0x081f270f
    }
    fn = newActor->vtable; call [fn+0xcc](...);       // 0x081f2770：可能 PreBeginPlay 返回值检查
    if (eax != 0) { Logf(0x08480568, 0x2f8); return NULL; }  // 0x081f2778-0x081f2b5a：初始化事件返回非 0，拒绝 spawn
    if (Owner != NULL) call [*(void**)(Owner)+0xc](Owner, newActor);   // 0x081f279e：可能 Touch/Notify

    // ---- 更多初始化事件 ----
    fn3 = FindFunctionChecked(newActor, FName@0x086372f8); call vtable+0x14;   // 0x081f27c1-0x081f27dd（事件 3）
    if ([newActor+0x28] & 0x10) return NULL;          // bDeleted，失败
    call [*(void**)(newActor)+0x110](...);            // 0x081f27e9：额外 vtable 调用（可能 BeginPlay 类）
    fn4 = FindFunctionChecked(newActor, FName@0x08637298); call vtable+0x14;   // 0x081f27f6-0x081f2829（事件 4）

    // ---- 寻找基座（FindBase，若在特定状态下）----
    if (GIsEditor==0 && unk_0x9c==0 && ([newActor+0x1c4]&0x2) && ([newActor+0x1a8]&0x40)) {
        role = [newActor+0x3c];
        if (role == ROLE_Authority (5) || role == 0) { newActor->FindBase(); }  // 0x081f285d-0x081f2860（0x82368d0）
    }

    // ---- Level 角色相关事件 ----
    if ([Level+0x100] != NULL) { ... FMemStack PushBytes ... }  // 0x081f2868-0x081f28a1
    if ([LevelInfo+0x3dc] == ROLE_Authority (3)) { goto done; }   // 0x081f28b3
    fn5 = FindFunctionChecked(newActor, FName@0x08637298); call vtable+0x14;  // 0x081f28c1-0x081f28f1（事件 5，可能与 Level Role 相关）

done:
    ds:0x85a9dc0--;                                 // 0x081f21ba：递归守护出口
    return newActor;                                // eax = newActor
}

// ---- 失败/日志分支汇总（均最终走向 return NULL 或 appFailAssert）----
fail_abstract:    // UClass+0x1c bit1 set → return NULL (0x081f21b8)
fail_class_none:  // Logf(0x084802d8, 0x2ff) → return NULL (0x081f2a30)
fail_collision:   // Logf(0x084804e4/0x08480568, 0x2f8) → return NULL (0x081f29fc / 0x081f2b5a)
fail_assert:      // appFailAssert(0x08477b3f, 0x1f8) → 终止 (0x081f2a78/0x081f2bad/0x081f2b05)
fail_global_flag: // Logf(0x08480284, 0x34b) → recheck class (0x081f2238 → jmp 0x081f20d7)
```

**分支目标去向（逐条交代，无未解释跳过核心写入）：**
- `UClass+0x1c bit1` 为抽象类（`0x081f2136 → 0x081f2290 → ... → 0x081f21b8`）：跳到 `0x081f21b8` `xor eax,eax`，返回 NULL。
- `SpawnClass == NULL`（`0x081f2113 → 0x081f2a30`）：记日志 `0x084802d8`(0x2ff) 后 `0x081f21b8` 返回 NULL。
- 全局标志 `ds:0x85628c8 & 0x4`（`0x081f20ca → 0x081f2238`）：记日志 `0x08480284`(0x34b) 后 `jmp 0x081f20d7` 回到重新检查 SpawnClass 流程，不直接失败。
- 碰撘/重叠校验失败（`0x081f29f6 → 0x081f29fc` 或 `0x081f2778 → 0x081f2b5a`）：记日志 `0x084804e4`(0x2f8) / `0x08480568`(0x2f8) 后 `0x081f21b8` 返回 NULL。
- 初始化事件返回非 0（`0x081f2778 → 0x081f2b5a`）：同碰撞失败，记日志返回 NULL。
- 内部断言（`0x081f2a78/0x081f2bad/0x081f2b05`）：`appFailAssert(0x08477b3f, 0x1f8)`，终止（不应到达，标 未验证）。
- `bDeleted` 标记（`[newActor+0x28] & 0x10`，4 处 `0x081f2668/0x081f26a9/0x081f27e3/0x081f27df → 0x081f21b8`）：事件派发后若 Actor 被标记删除，返回 NULL。

**逐条行为与证据：**

1. **对象分配/构造：** 通过 `UObject::StaticConstructObject` (`0x0815a6c0`) 分配并构造新 Actor，返回指针存入数组槽 `[ebx]`（`ebx = &Level->ActorList[index]`）和 `esi`（新 Actor this）。 —— 符号表实锤（`StaticConstructObject` 符号 `0x815a6c0`）+ 反汇编推断。
2. **关卡 Actor 数组登记：** 先 `FArray3Add(&Level->ActorList, 4, 1)` (`0x0811d8d0`) 申请数组槽，再 `mov [ebx], newActor`（`0x081f2397`）将新 Actor 指针写入槽。 —— 符号表实锤（`FArray3Add` 符号 `0x811d8d0`）+ 反汇编推断（写入数组操作）。
3. **Actor 链表挂接：** 新 Actor 被写入 Level 的 Actor 数组（`FArray`，`[eax+0x2c]` 是数组数据指针，`[eax+ecx*4]` 定位槽），完成关卡登记。 —— 反汇编推断（`FArray3Add` + 数组写入语义）。
4. **Owner 设置（与 T20-09 对照）：** 调用方传入的 `Owner` 参数先暂存于新 Actor `0x48` 偏移（反汇编推断，非 Owner 主字段），随后通过 `call AActor::SetOwner(newActor, LevelInfo)`（`0x081f2600`，目标 `0x0819ca20`）把新 Actor 的 Owner **正式设为 `LevelInfo`**（`GetLevelInfo()` 返回值，`[esi+0xa0]`）。因此 Spawn 内部最终 Owner 归属为 LevelInfo，而非脚本传入 owner（传入 owner 被 SetOwner(LevelInfo) 覆盖/未作为最终 Owner）。与 T20-09 一致：`AActor::SetOwner` 真正写 `this+0x74`。 —— 符号表实锤（`call 819ca20` 目标符号）+ 反汇编推断（参数是 LevelInfo 而非传入 owner）。
5. **失败条件（逐条给指令证据）：**
   - **(a) SpawnClass 为抽象类：** `test BYTE PTR [SpawnClass+0x1c],0x2` (`0x081f20db`)，`jne 0x081f21b8` → 返回 NULL。UClass+0x1c bit1 推断为 CLASS_Abstract。（反汇编推断，UClass 布局未解，标推断）
   - **(b) SpawnClass 为空/None：** `test ebp,ebp` (`0x081f2111`)，`je 0x081f2a30` → 记日志 `0x084802d8`(0x2ff) 后返回 NULL。（反汇编推断）
   - **(c) 全局 spawn 标志：** `test BYTE PTR ds:0x85628c8,0x4` (`0x081f20ca`)，`jne 0x081f2238` → 记日志 `0x08480284`(0x34b) 后回查 class。（反汇编推断，标志语义未解）
   - **(d) 碰撞/重叠失败：** `call eax` where `eax=[Level+0xc4]` (`0x081f29f2`)，`test eax,eax; jne 0x081f22d7`；若不通过则 `0x081f29fc` 记日志 `0x084804e4`(0x2f8) 返回 NULL。（反汇编推断，具体碰撞函数未解）
   - **(e) 初始化事件返回非 0：** `call [eax+0xcc]` (`0x081f2770`)，`test eax,eax; jne 0x081f2b5a` → 记日志 `0x08480568`(0x2f8) 返回 NULL。（反汇编推断，`[eax+0xcc]` 具体函数未解）
   - **(f) bDeleted：** 4 处 `test BYTE PTR [newActor+0x28],0x10`，`jne 0x081f21b8` → 返回 NULL。（反汇编推断，0x28 字段语义未解）
6. **初始化事件派发：** 4 处 `FindFunctionChecked` + `vtable+0x14` 调用（`0x081f2642`/`0x081f2687`/`0x081f27c1`/`0x081f28c1`，FName 常量 `0x086372fc/0x08637300/0x086372f8/0x08637298`），以及 1 处直接 `call [vtable+0x108]` (`0x081f26cb`) 和 1 处 `call [vtable+0x110]` (`0x081f27e9`)。事件具体名（PreBeginPlay/PostBeginPlay/BeginPlay 等）需 FName 表/字符串解码，**未解，标 反汇编推断/未验证**。每次调用后均检查 `[newActor+0x28] & 0x10`（bDeleted），为真则返回 NULL。
7. **递归守护：** 入口 `ds:0x85a9dc0++` 并写 `0x085a1dc0[counter*4]=0x0846a755`；构造后再次 `++` 写 `0x0846a7fd`；出口 `0x081f21ba` `ds:0x85a9dc0--`。（反汇编推断，守护语义未解）

### 3.3 与脚本侧 Spawn 声明对照

| 对比项 | 脚本声明（Actor.uc:1040） | execSpawn / SpawnActor 反汇编 | 一致性 | 证据 |
|---|---|---|---|---|
| native index | `native(278)` | index 278 → handler `0x08281090`（T20-11 注册表） | 一致 | 符号表实锤 + 反汇编推断 |
| 签名参数顺序 | SpawnClass, SpawnOwner(actor), SpawnTag(name), SpawnLocation, SpawnRotation, SpawnSkin(Material), bUseSpawnProperties(bool) | 拆箱读：Class, Owner, Tag, Location(X,Y,Z), Rotation(Yaw,Pitch,Roll), 额外1参 | 基本一致 | 反汇编推断 |
| 向 SpawnActor 传参顺序 | — | Class, Name(None缺省), Location, Rotation, Owner, ...（Owner 被移至 Location/Rotation 之后） | **与声明不一致（execSpawn 做了参数重排）** | 反汇编推断 |
| 额外参数处理 | SpawnSkin (Material), bUseSpawnProperties (bool) | 仅明显读 1 个额外参数 `[esp+0x6c]`（可能 SpawnSkin）；`bUseSpawnProperties` 未见明显处理 | **部分：bUseSpawnProperties 未验证** | 反汇编推断 / 未验证 |
| 返回值 | `actor`（新 Actor 引用） | SpawnActor 返回值写回 Result 指针 `[esp+0xc8]` | 一致 | 反汇编推断 |
| Location/Rotation 缺省 | 可选，缺省 spawner 位置/朝向 | 缺省 = 当前 Actor 位置 `[ebx+0xe0/0xe4/0xe8]` / 旋转 `[ebx+0xec/0xf0/0xf4]` | 一致 | 反汇编推断 |
| Owner 最终归属 | SpawnOwner 参数 | Spawn 内经 SetOwner 设为 LevelInfo（传入 owner 被覆盖） | **差异：脚本声明暗示 SpawnOwner，实际 SpawnActor 归 LevelInfo** | 反汇编推断 |

> **差异逐条：**
> 1. **参数重排：** 脚本声明顺序是 Class→Owner→Tag→Location→Rotation；execSpawn 向 `SpawnActor` 传参时把 Owner 放到 Location/Rotation 之后，与 `SpawnActor` 原生签名（Class, Name, Location, Rotation, Owner, ...）对齐，execSpawn 中间做了参数重排。（反汇编推断）
> 2. **bUseSpawnProperties：** 声明第 7 个参数（"editor-generated code 专用"），exec 层未见明显读取/传递，可能 exec 层不支持或未反汇编到。（未验证）
> 3. **Owner 归属：** 声明有 `SpawnOwner` 参数，但 `SpawnActor` 内最终经 `SetOwner(newActor, LevelInfo)` 把 Owner 设为 LevelInfo，脚本传入 owner 不作为最终 Owner。（反汇编推断）

---

## 4. 调用方清单（任务 3）

### 4.1 二进制内直接调用 `ULevel::SpawnActor` (0x081f20a0)

| # | 调用点地址 | 所在函数 | 传参要点 | 作用 | 证据等级 |
|---|---|---|---|---|---|
| B1 | `0x81f881f` | `ULevel::ULevel(UEngine*, int)` (0x081f85e0) | `[esp]=this(Level*)`，其余构造参数；Level 构造时 spawn brush | Level 构造时生成关卡刷子，**非游戏逻辑 `Spawn()` 调用** | 符号表实锤（函数符号）+ 反汇编推断（参数为构造上下文） |

> `execSpawn` (0x08281090) 本身**无直接调用点（0 处）**，经 VM `GNatives[278]` 分发。  
> `SpawnPlayActor` (0x081f2c20) 与 `ULevel::SpawnActor` (0x081f20a0-0x081f2c19) 为相邻但独立函数；全文对 `0x081f20a0` 仅 `0x81f881f` 1 处直接调用，**故 SpawnPlayActor 不直接调用 SpawnActor**（基于直接调用点扫描），二者关系仅为“生成入口并列”，SpawnPlayActor 属 T20-08 范围，本步只标边界，不展开。

### 4.2 脚本侧 `Spawn(` 调用（rebuild/ 真实 `.uc` 源码）

- 统计口径：`rebuild/` 下 `*.uc`，排除注释行（`// Spawn(`）与 `lint_*`/`TREE_LINT`/`lint_fix_all`/`lint_tree*` 等工具生成副本，排除 `SpawnPropertyText/SpawnPropertyValue` 声明、`SpawnCopy/SpawnParticle/SpawnActor/ForceSpawn` 等同名异函数。
- **可执行 `Spawn(` 调用总数：240 处。**
- 按包分布（24 行，占全部 240 处）：

| 包 | 数量 |
|---|---:|
| Engine | 35 |
| Postal2Holidays | 33 |
| Postal2Game | 33 |
| Inventory | 20 |
| AWPStuff | 17 |
| BasePeople | 13 |
| AWInventory | 12 |
| P2R | 9 |
| EDStuff | 9 |
| FPSGame | 8 |
| BaseFX | 8 |
| UBrowser | 7 |
| PostalArcade | 6 |
| MultiBase | 6 |
| UTServerAdmin | 4 |
| Postal2Extras | 4 |
| AWPawns | 4 |
| MoreGame | 3 |
| Shell | 2 |
| FX | 2 |
| AIPack | 2 |
| WorkshopSample | 1 |
| GameTypes | 1 |
| FX2 | 1 |
| **总计** | **240** |

- **库存/武器/投射物/特效生成相关调用（与 GUR-026/087 关联，共 28 处，逐条见 CSV）：**

| 文件:行 | 调用表达式 |
|---|---|
| `rebuild/Engine/Classes/Ammunition.uc:67` | `Spawn(ProjectileClass,,, Start,Dir)` |
| `rebuild/Engine/Classes/Decoration.uc:152` | `dropped = Spawn(Contents)` |
| `rebuild/Engine/Classes/Decoration.uc:170` | `s = Spawn( FragType, Owner,,Location + CollisionRadius * VRand())` |
| `rebuild/Engine/Classes/Inventory.uc:64` | `ThirdPersonActor = Spawn(AttachmentClass,Owner)` |
| `rebuild/Engine/Classes/Pawn.uc:661` | `newWeapon = Spawn(WeaponClass)` |
| `rebuild/Engine/Classes/Pawn.uc:1587` | `Spawn(PhysicsVolume.ExitActor)` |
| `rebuild/Engine/Classes/Projectile.uc:96` | `Spawn(ExplosionDecal,self,,Location, rotator(-HitNormal))` |
| `rebuild/Engine/Classes/Weapon.uc:265` | `AmmoType = Spawn(AmmoName)` |
| `rebuild/Engine/Classes/Weapon.uc:707` | `AmmoType = Spawn(AmmoName)` |
| `rebuild/Postal2Game/Classes/P2DualWieldWeapon.uc:105` | `LeftWeapon = Spawn(LeftWeaponOverrideClass)` |
| `rebuild/Postal2Game/Classes/P2DualWieldWeapon.uc:107` | `LeftWeapon = Spawn(class)` |
| `rebuild/Postal2Game/Classes/P2DualWieldWeapon.uc:119` | `LeftWeaponAmmo = Spawn(LeftWeapon.AmmoName)` |
| `rebuild/Postal2Game/Classes/P2Pawn.uc:2994` | `Inv = Spawn(MakeMe, self)` |
| `rebuild/Postal2Game/Classes/P2Pawn.uc:3076` | `Inv = Spawn(InventoryClass, self)` |
| `rebuild/Postal2Game/Classes/P2PowerupPickup.uc:175` | `pickup = P2PowerupPickup(other.Spawn(aclass, other, info.Tag, info.Location, info.Rotation))` |
| `rebuild/Postal2Game/Classes/P2Projectile.uc:220` | `Spawn(ExplosionDecal,self,,Location, rotator(-HitNormal))` |
| `rebuild/Postal2Game/Classes/P2Weapon.uc:1521` | `AmmoType = Spawn(AmmoName)` |
| `rebuild/Postal2Game/Classes/P2Weapon.uc:1559` | `AmmoType = Spawn(AmmoName)` |
| `rebuild/Postal2Game/Classes/P2Weapon.uc:2918` | `MF = Spawn(MyMFClass,,, SpawnPos, Rotator(SpawnDir))` |
| `rebuild/Postal2Game/Classes/P2Weapon.uc:2921` | `MF = Spawn( MyMFClass )` |
| `rebuild/Postal2Game/Classes/P2WeaponPickup.uc:171` | `pickup = P2WeaponPickup(other.Spawn(aclass, other, info.Tag, info.Location, info.Rotation))` |
| `rebuild/EDStuff/Classes/EDWeapon.uc:1078` | `AmmoType = Spawn(NewAmmoClass)` |
| `rebuild/EDStuff/Classes/GrenadeLauncherWeapon.uc:417` | `HandGrenade = Spawn(class'GrenadeLauncherFPAttachment',self)` |
| `rebuild/EDStuff/Classes/GrenadeLauncherWeapon.uc:467` | `HandGrenade = Spawn(class'GrenadeLauncherFPAttachment',self)` |
| `rebuild/BaseFX/Classes/BulletHitPack.uc:57` | `thesmoke = Spawn(mysmokeclass,Owner,,Location, Rotation)` |
| `rebuild/BaseFX/Classes/BulletHitPack.uc:80` | `thesparks = Spawn(mysparkclass,Owner,,Location,Rotation)` |
| `rebuild/BaseFX/Classes/EffectMaker.uc:46` | `Spawn(myemitterclassMP,Owner,,Location, Rotation)` |
| `rebuild/BaseFX/Classes/SplatMaker.uc:45` | `Spawn(mysplatclass,Owner,,Location, NewRot)` |

> 其余 212 处（240 − 28）按上表包分布，不逐条贴。库存/武器/投射物相关调用主要集中在 `Engine`（弹药/装饰/投射物/武器）、`Postal2Game`（双持/库存/投射物/武器拾取）、`EDStuff`（武器/弹药）、`BaseFX`（弹痕/火花/发射器）等包，与 GUR-026（销毁/生命周期）/GUR-087（对象守恒）的生成端直接相关。

---

## 5. 未决收尾：GUR-018 / GUR-026 / GUR-087（任务 4）

| 未决 | 子问题 | 本步能否静态关闭 | 判定依据 | 剩余状态 |
|---|---|---|---|---|
| **GUR-018** | 脚本 Spawn intrinsic (`execSpawn`) 是否桥接到 `ULevel::SpawnActor`？ | **已关闭（静态，是）** | `execSpawn` (0x08281090, index 278) 经 `GNatives[278]` 注册，本体通过 Level vtable+0xb4 调用 `ULevel::SpawnActor` (0x081f20a0)；`SpawnPlayActor` 不直接调 SpawnActor | 运行时实际桥接触发仍未验证（与 T20-09 边界一致） |
| **GUR-026** | 完成销毁的 30 条原生生命周期索赔中，Spawn 生成端是否正确配对销毁？ | **部分关闭（生成端）** | 生成端已完整：`StaticConstructObject` → 数组登记 → 初始化事件 → `UpdateRenderData`；失败条件（抽象类/空类/碰撞/bDeleted）均有指令证据 | 生成与销毁的配对对等、跨关卡对象守恒仍须运行时（GUR-087） |
| **GUR-087** | 子系统范围的对象守恒与生命周期完整性（生成→销毁对等） | **不能关闭（须运行时）** | 本步只覆盖生成端；销毁链属 T20-06；对象是否被正确 `Destroy`/从数组移除、引用是否悬垂，静态不可证 | 保留 `OPEN_BLOCKED_BY_NATIVE / PARTIAL`（运行时） |

### 与 T20-06 / T20-08 / T20-20 边界划清

- **T20-06（Actor 销毁链 `Destroy/DestroyActor`）：** 本步只覆盖 **生成端** (`SpawnActor`)；销毁端 `AActor::execDestroy` (0x0827a0e0)、`ULevel::DestroyActor` (0x081f0900) 属 T20-06，本步不展开。本步给 T20-06 留的前置：生成端通过 `FArray3Add` 登记关卡 Actor 数组，销毁端应从同一数组移除；对象是否配对生成/销毁需 T20-06 + 运行时。
- **T20-08（`SpawnPlayActor` accepted-actor 与旅行回调）：** `SpawnPlayActor` (0x081f2c20) 与 `ULevel::SpawnActor` (0x081f20a0) 相邻但独立，**无直接调用关系**（全文 `0x081f20a0` 仅 1 处调用点 `0x81f881f` 在 `ULevel::ULevel` 内）。本步只标边界：`SpawnPlayActor` 是否内部经 VM/execSpawn 或自实现生成，属 T20-08，本步不判定。
- **T20-20（Pawn 死亡掉落/销毁库存链）：** 本步覆盖库存/武器生成端（`Spawn(WeaponClass)`、`Spawn(InventoryClass)` 等 28 处）；Pawn 死亡时的掉落 vs 销毁判定、所有权/链表变化属 T20-20。本步给 T20-20 留的前置：库存物品生成后 Owner 归属（SpawnActor 内设为 LevelInfo，而非脚本传入 owner），Pawn 死亡后这些物品的 Owner/链表处理需 T20-20 结合 T20-09 SetOwner 结论。

---

## 6. 映射 CSV（`native/10_NATIVE_SPAWN_CALLSITES.csv`）

共 **54 行数据**（表头另 1 行，全表 55 行，9 列）：

| 部分 | 行数 | 说明 |
|---|---:|---|
| 二进制 `execSpawn` 本体条目 | 1 | 地址 `08281090`，标注无直接调用点（VM 经 GNatives[278]） |
| 二进制 `SpawnActor` 直接调用点 | 1 | 地址 `81f881f`，`ULevel::ULevel` 构造内 spawn brush |
| 脚本按包分布 | 24 | 240 处 `Spawn(` 可执行调用的包分布（Engine 35 … FX2 1） |
| 脚本库存/武器/投射物逐条 | 28 | 与 GUR-026/087 关联，文件:line 逐列 |

列语义（写死，全表照用）：`scope,target,address,file,line,argument,travel_inventory_relevant,evidence_level,note`。地址列仅放无 `0x` 的 8 位十六进制地址；脚本行地址留空；文件路径单列；含逗号字段已加引号。

---

## 7. 核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| execSpawn 函数 | 0x08281090, size 0x61c | 已反汇编全函数 | ✅ |
| ULevel::SpawnActor 函数 | 0x081f20a0, size 0xb79 | 已反汇编全函数 | ✅ |
| 二进制直接调用 execSpawn | 0 处 | 0 处（实扫确认，VM 经 GNatives[278]） | ✅ |
| 二进制直接调用 SpawnActor | 1 处 | 1 处（0x81f881f，ULevel::ULevel 构造内） | ✅ |
| SpawnPlayActor 直接调 SpawnActor | 否（无直接调用） | 否（全文仅 1 处调用点在别处） | ✅ |
| 脚本 Spawn( 可执行调用 | 240 处 | 240 处（排除注释与 lint_* 副本） | ✅ |
| CSV 数据行数 | 54 | 54（2 二进制 + 24 包分布 + 28 库存武器投射物） | ✅ |
| CSV 每行列数 | 9 | 全表 9 列，无畸形 | ✅ |
| 仅 `native/` 新增 | 是 | `NATIVE_SPAWN_REPORT.md`、`10_NATIVE_SPAWN_CALLSITES.csv` | ✅ |
| 运行时未写成已验证 | 是 | 全文标注 反汇编推断/脚本源码（行为未动态验证） | ✅ |

---

## 8. 结论

1. **execSpawn（0x08281090）** 仅为 exec 入口桩：拆解 `SpawnClass/SpawnOwner/SpawnTag/SpawnLocation/SpawnRotation`（Location/Rotation 缺省 = spawner 当前位置/朝向），经 Level vtable+0xb4 调用 `ULevel::SpawnActor`，把新 Actor 指针写回 Result。**无直接调用者（0 处）**，VM 经 `GNatives[278]` 分发（index 278，handler `0x08281090`，T20-11 已确认）。
2. **SpawnActor（0x081f20a0）** 为真正实现：`StaticConstructObject` 分配构造 → `FArray3Add` 挂关卡 Actor 数组 → 写 Location/Rotation/LevelInfo → 经 `AActor::SetOwner` (0x0819ca20) 把新 Actor Owner 设为 **LevelInfo**（而非脚本传入 owner） → 派发 4+ 处初始化事件（事件名未解） → `UpdateRenderData` → 碰撞/bDeleted 失败则记日志返回 NULL。
3. **失败条件：** SpawnClass 抽象类（UClass+0x1c bit1）、空/None 类、碰撞/重叠失败、初始化事件返回非 0、bDeleted，均有指令证据并汇入返回 NULL（`0x081f21b8`）。
4. **与脚本声明差异：** 参数拆箱顺序与声明一致，但向 SpawnActor 传参时 Owner 被重排至 Location/Rotation 之后；`bUseSpawnProperties` 在 exec 层未见处理；最终 Owner 归 LevelInfo 而非 SpawnOwner。
5. **调用点计数：** 二进制直接调 SpawnActor 1 处（`ULevel::ULevel` 构造内 spawn brush，非游戏逻辑）；execSpawn 0 处；脚本 `Spawn(` 240 处，其中库存/武器/投射物/特效 28 处单独列出。
6. **GUR-018/026/087：** GUR-018（Spawn 桥）静态可闭（是）；GUR-026 生成端可闭；GUR-087 对象守恒仍须运行时。与 T20-06/08/20 边界已划清，各自留下明确前置。

---

**提交信息：** `Add T20-07 Spawn exec/native analysis and callsites (step 4)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA（报告记载，amend 前）：** `93dca101`  
**提交 SHA（实际 HEAD，amend 后，以此为准）：** 见 `git log -1` / 回报消息  
**注：** 报告文件内容自包含提交 SHA，因 `git commit --amend` 会改写提交内容，故记载值与最终 HEAD 不完全一致；以 `git log -1 --oneline` 的实际 HEAD 为准。  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
