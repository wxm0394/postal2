# native/NATIVE_SETOWNER_REPORT.md

**项目：** POSTAL 2 v5100 原生层深挖第 3 步 — T20-09 SetOwner 与旅行链（自包含）  
**基线：** 分支 `rebuild/stp-ucc-trial`，父提交 `7b9eb4a7`（T20-11 注册表，已含 native 272 = AActor::execSetOwner 0x082799f0 的注册链结论）  
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info，BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）  
**产出：** `native/NATIVE_SETOWNER_REPORT.md` + `native/09_NATIVE_SETOWNER_CALLSITES.csv`  
**证据等级约定：** 符号表实锤（nm/objdump 符号与地址）/ 反汇编推断（从 `.text` 指令推导，非符号表地址）/ 未验证（运行时实际行为未观测，不得写成已验证）。  
**只读声明：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；所有新增产出仅位于 `native/`。

---

## 1. 执行概要与核心结论

- 反汇编 `AActor::execSetOwner` (0x082799f0, size 0xb8) 全函数：其仅是 UnrealScript exec 入口桩，负责从字节码流里解析 `NewOwner` actor 参数，然后**调用**原生 `AActor::SetOwner` (0x0819ca20) 完成实际工作；自身不直接写 Owner 字段，也无副作用（事件/链表/通知皆在 `AActor::SetOwner` 内）。
- 反汇编 `AActor::SetOwner` (0x0819ca20, size 0x110) 全函数：真正执行 `this->Owner = NewOwner`（字段偏移 `this+0x74`，反汇编推断），并置脏位 `this+0x2b` bit 0，对原/新 Owner 通过 `UObject::FindFunctionChecked` + vtable+0x14 做通知调用（具体事件名由符号表/字符串不可解，标反汇编推断），并维护一个递归守护计数器（`ds:0x85a9dc0` / `0x85a1dc0`）。
- 二进制内直接调用 `AActor::SetOwner` 的原生调用点共 3 处：`ULevel::DestroyActor` (0x81f0ed3, 置 `Owner=None`)、`ULevel::SpawnActor` (0x81f2600, 新 Actor 归属 `LevelInfo`)、`execSetOwner` 内部 (0x8279a58)。
- `execSetOwner` 在二进制中**无直接调用点**——它是通过 `GNatives` 索引 272 由 VM 执行器间接分发的（与 T20-11 注册表结论一致：index 272 → handler `0x082799f0`，按类表 `GEngineAActorNatives` slot 103，调用点 `0x08111ea1`）。
- 脚本侧（`rebuild/` 树）实际可执行 `SetOwner(` 调用共 **27 处**（排除 2 行注释、1 行声明）。旅行/库存关键文件 `Pawn.uc`（AddItem/RemoveItem/PossessedBy/UnPossessed）与 `P2Pawn.uc`（AddInventory/DeleteInventory）均有 `SetOwner`；但 `PreLevelChange.uc`、`SendPlayerTo.uc`、`PostTravel.uc` 中**无任何 `SetOwner` 调用**——说明旅行链不经 SetOwner 转移 Owner，与 GUR-061 既有结论（脚本 TravelInv + GameState 载体）一致。

> **运行时边界：** 所有“实际调用/执行”结论均为静态推断，未做游戏运行或动态观测，标注为 反汇编推断/未验证，不写成已验证。

---

## 2. execSetOwner 本体分析（任务 1）

### 2.1 函数签名与位置

| 项 | 值 | 证据 |
|---|---|---|
| 符号 | `_ZN6AActor12execSetOwnerER6FFramePv` = `AActor::execSetOwner(FFrame&, void*)` | nm 符号表实锤 |
| 地址 / 大小 | `0x082799f0` / 0xb8（至下一函数 `execTrace` 0x08279ab0 之前） | objdump 符号表实锤 |
| 数据对象 | `intAActorexecSetOwner` @ `0x0855a88c`（8 字节 member-function-pointer：handler `0x082799f0`，adj 0） | readelf/nm 符号表实锤 + 反汇编推断 |
| 注册 | `GRegisterNative(272, &intAActorexecSetOwner)`，调用点 `0x08111ea1`（`_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE`） | T20-11 注册表，符号表实锤 + 反汇编推断 |
| 直接调用点（二进制） | 0 处 | 全文 `.text` 扫描无 `call/jmp 82799f0` |
| 分发方式 | VM 通过 `GNatives[272]` 间接调用 handler | 反汇编推断（exec 机制通用语义） |

### 2.2 指令级行为（伪代码）

```c
// AActor::execSetOwner(FFrame *Stack, void *Result)
// 0x082799f0
void execSetOwner(FFrame *Stack, void *Result) {
    ebx = Stack;                                    // [esp+0x34] 取 FFrame
    *(int*)(&Stack->Locals_tmp) = 0;                // [esp+0x1c] = 0   （参数暂存）
    pc = Stack->Code;                               // [ebx+0xc]
    locals = Stack->Locals;                         // [ebx+0x8]
    Stack->Code = pc + 1;                           // 消费 1 字节
    b = *pc;                                        // 字节码类型/参数标记字节
    handler = GNatives[b].handler;                  // [edx*8 + 0x085995c0]
    adj   = GNatives[b].adj;                        // [edx*8 + 0x085995c4]
    ecx = locals + adj;
    if (handler.flag & 1) {                         // test al,0x1
        ecx = *(void**)ecx;                         // 间接寻址
        handler = *(void**)(ecx + handler - 1);
    }
    out = &Stack->Locals_tmp;                       // [esp+0x1c]
    args = { Stack, out, Stack };                   // [esp]=edx(=ecx), [esp+0x4]=ebx, [esp+0x8]=&out
    call handler;                                   // 从字节码里把 actor 参数(NewOwner)读出到 [esp+0x1c]
    pc = Stack->Code; Stack->Code = pc + 1;         // 再消费 1 字节
    if (*(pc+1) == 0x42) {                          // cmp BYTE PTR [eax+0x1], 0x42
        goto skip_direct;                           // 0x42：参数结束/None 标记（反汇编推断，具体 opcode 名未解）
    }
    // ---- 下方调用真正的原生 SetOwner ----
    NewOwner = *(int*)(&Stack->Locals_tmp);         // [esp+0x1c]
    this  = *(int*)(&Stack+0x30);                   // [esp+0x30] （AActor* this）
    call AActor::SetOwner(this, NewOwner);          // 0x0819ca20
    return;
skip_direct:   // 0x08279a68
    ...再读 1 个参数后 jmp 回上面调用 AActor::SetOwner...  // 0x42 分支汇入同一调用点 0x0819ca20
```

**逐条行为与证据：**

1. **参数解析：** 从 `Stack->Code` 字节码流读取一个 actor 引用作为 `NewOwner`，经 `GNatives` 索引表的参数读取 native 完成（同 Unreal exec 通用参数拆箱机制）。结果暂存在栈局部 `[esp+0x1c]`。 —— 反汇编推断（指令序列；`GNatives` 用作参数读取分发表）。
2. **不直接写 Owner：** execSetOwner 本体中**没有任何写 `this->Owner` 的指令**，也不触发事件/链表/通知。其唯一实质动作是 `call 0x0819ca20`（`AActor::SetOwner`）。 —— 符号表实锤（调用目标符号）+ 反汇编推断（函数体内无 Owner 字段写入）。
3. **委派原生 SetOwner：** 调用 `AActor::SetOwner(AActor* NewOwner)` @ `0x0819ca20`，传入 `this`（当前 Actor）与解析出的 `NewOwner`；`0x42` 字节码标记分支最终也汇入同一调用点。 —— 符号表实锤（`call 819ca20` 目标符号）+ 反汇编推断。
4. **无直接调用者：** 全 ELF `.text` 无 `call/jmp 0x082799f0`；execSetOwner 仅通过 VM 按索引 272 分发到。 —— 全文扫描，符号表实锤 + 反汇编推断。

### 2.3 与 AActor::SetOwner 原生实现的关系

`execSetOwner` **不是** `SetOwner` 本体，而是 exec 层薄封装：字节码参数拆箱 → 调用 `AActor::SetOwner`。真正的 Owner 字段写入、脏位置位、旧/新 Owner 通知、递归守护全部在 `AActor::SetOwner` (0x0819ca20) 内（见 §3）。源码层 `Actor.uc:809` 的 `native(272) final function SetOwner(actor NewOwner)` 与 exec 入口对应，index 272 与注册表结论一致（符号表实锤 + 反汇编推断；源码↔ELF 对应由 UE2 native 索引约定推断，标 反汇编推断/未验证 层）。

---

## 3. AActor::SetOwner 原生本体（0x0819ca20）

### 3.1 位置与范围

| 项 | 值 | 证据 |
|---|---|---|
| 符号 | `_ZN6AActor8SetOwnerEPS_` = `AActor::SetOwner(AActor*)` | nm 符号表实锤 |
| 地址 / 大小 | `0x0819ca20` / 0x110（至下一函数 `IsJoinedTo` 0x0819cb30 之前） | objdump 符号表实锤 |

### 3.2 指令级行为（伪代码）

```c
// AActor::SetOwner(AActor *NewOwner); this = AActor*
// 0x0819ca20
void SetOwner(AActor *NewOwner) {
    counter = *(int*)0x085a9dc0;       // 递归/重入守护计数器
    counter++;
    *(int*)0x085a9dc0 = counter;
    if (counter <= 0x1fff)
        *(int*)(0x085a1dc0 + counter*4) = 0x0846a755;  // 守护槽标记

    OldOwner = this->Owner;            // [ebx+0x74]   (反汇编推断：Owner 字段偏移 0x74)

    if (OldOwner != 0) {
        v = *(int**)(OldOwner+0xc);    // OldOwner 某子对象
        if (v != 0) {
            field = *(int*)(v+0x24);
            base = *(int*)(v+0x20);
            bit = (base >> 3) | (field << 29);   // shrd ...3
            if (bit & 1) goto notify_old;        // 原 Owner 通知路径
        }
    }
    // fall through to write
notify_old_target:
    this->Owner = NewOwner;            // [ebx+0x74] = esi   <- 核心：Owner 字段写入，偏移 0x74
    if (NewOwner == 0) goto set_dirty; // 新 Owner 为空则只置脏位

    v2 = *(int**)(NewOwner+0xc);
    if (v2 != 0) {
        field2 = *(int*)(v2+0x24);
        base2 = *(int*)(v2+0x20);
        bit2 = (base2 >> 2) | (field2 << 30);    // shrd ...2
        if (bit2 & 1) goto set_dirty;            // 新 Owner 跳过通知
    }
    // 新 Owner 通知：FindFunctionChecked(NewOwner, FName@0x86373d0) then call via vtable+0x14
    fn = UObject::FindFunctionChecked(NewOwner, FName_ds_0x86373d0);
    vtable_fn = *(void**)(*(int*)NewOwner + 0x14);
    call vtable_fn(NewOwner, fn, ...);           // 新 Owner 事件通知（具体事件名未解）

set_dirty:
    this->bDirty |= 1;                         // [ebx+0x2b] bit 0 = 1  （反汇编推断：脏/复制标记）
    counter--;
    *(int*)0x085a9dc0 = counter;
    return;

// 旧 Owner 通知（OldOwner 被解除所有权）
notify_old:
    fn2 = UObject::FindFunctionChecked(OldOwner, FName_ds_0x86373d0);
    vtable_fn2 = *(void**)(*(int*)OldOwner + 0x14);
    call vtable_fn2(OldOwner, fn2, ...);       // 旧 Owner 事件通知
    goto set_dirty;
```

**逐条行为与证据：**

1. **Owner 字段写入：** `this->Owner = NewOwner`，写入地址为 `this + 0x74`（指令 `mov [ebx+0x74],esi`，ebx = this，esi = NewOwner）。 —— 反汇编推断（偏移 0x74 来自指令立即偏移，非 DWARF 符号，标注为推断）。
2. **脏位/复制标记：** 写入后置 `BYTE PTR [ebx+0x2b] |= 0x1`（`or BYTE PTR [ebx+0x2b],0x1`），标注 Actor 被修改（副本/复制相关，具体语义未解）。 —— 反汇编推断。
3. **旧 Owner 通知：** 当原 Owner 非空且通过某位测试（`[eax+0x24]`/`[eax+0x20]` 的 `shrd ...3 & 1`）时，通过 `UObject::FindFunctionChecked(OldOwner, FName@0x86373d0)` 找到函数后经 OldOwner vtable+0x14 调用——即旧 Owner 的某脚本/原生事件（如失去所有权通知），具体 FName/事件名由符号表和字符串不可解。 —— 符号表实锤（`FindFunctionChecked` 符号 `0x81571e0`）+ 反汇编推断（调用目标未解，标未验证）。
4. **新 Owner 通知：** 同理对 NewOwner 通过 vtable+0x14 调用 `FindFunctionChecked(NewOwner, FName@0x86373d0)` 解析的函数。 —— 同上。
5. **递归守护：** 入口递增 `ds:0x85a9dc0` 并写标记槽 `0x085a1dc0[counter*4] = 0x0846a755`，出口递减；溢出（>0x1fff）时跳过标记写入。 —— 反汇编推断（全局变量语义未解）。
6. **与 execSetOwner 的关系：** execSetOwner 只做参数拆箱，随后 `call 0x0819ca20`；所有 Owner 字段变更与通知在此函数完成。 —— 符号表实锤（调用目标）+ 反汇编推断。

---

## 4. 调用方清单（任务 2）

### 4.1 二进制内直接调用 `AActor::SetOwner` (0x0819ca20)

| # | 调用点地址 | 所在函数 | 调用方式 / 参数 | 作用 | 证据等级 |
|---|---|---|---|---|---|
| B1 | `0x81f0ed3` | `ULevel::DestroyActor(AActor*, int)` | `esi.SetOwner(None)`；`[esp]=esi, [esp+0x4]=0` | 销毁 Actor 时清空其 Owner | 符号表实锤（函数符号）+ 反汇编推断（参数 0） |
| B2 | `0x81f2600` | `ULevel::SpawnActor(UClass*, FName, FVector, FRotator, AActor*, ...)` | 新 Actor `esi` `SetOwner(LevelInfo)`；`[esp]=esi, [esp+0x4]=GetLevelInfo()` | 新生成 Actor 归属关卡信息 Actor | 符号表实锤 + 反汇编推断（参数为 GetLevelInfo 返回值） |
| B3 | `0x8279a58` | `AActor::execSetOwner(FFrame&, void*) | `this.SetOwner(NewOwner)`；NewOwner 来自字节码拆箱 | exec 入口委派原生 SetOwner | 符号表实锤 + 反汇编推断 |

> `execSetOwner` (0x082799f0) 本身**无直接调用点**（0 处 `call/jmp 82799f0`）；它仅通过 VM `GNatives[272]` 分发（T20-11 注册表：index 272 → handler `0x082799f0`，调用点 `0x08111ea1`，按类表 `GEngineAActorNatives` slot 103）。

### 4.2 脚本侧 `SetOwner(` 调用清单（rebuild/ 树）

实际可执行调用共 **27 处**（30 行匹配 `SetOwner(`，扣除 2 行注释、1 行声明）。按文件:行：

| # | 文件:行 | 调用表达式 | 语境（函数/用途，推断） | 旅行/库存相关 | 证据 |
|---|---|---|---|---|---|
| S1 | `rebuild/Engine/Classes/Pawn.uc:303` | `SetOwner(Controller);` | PossessedBy， pawn 被控制器拥有（网络复制） | 否（控制器归属） | rebuild 源码（脚本层，行为未动态验证） |
| S2 | `rebuild/Engine/Classes/Pawn.uc:311` | `SetOwner(None);` | UnPossessed，解除控制器 | 否 | 同上 |
| S3 | `rebuild/Engine/Classes/Pawn.uc:922` | `NewItem.SetOwner(Self);` | AddItem，物品加入 pawn 库存 | **是（库存归属）** | 同上 |
| S4 | `rebuild/Engine/Classes/Pawn.uc:961` | `Item.SetOwner(None);` | 移除/丢弃物品，清空 Owner | **是（库存归属）** | 同上 |
| S5 | `rebuild/Engine/Classes/Pawn.uc:1276` | `PlayerReplicationInfo.SetOwner(Controller);` | PRI 归属控制器 | 否 | 同上 |
| S6 | `rebuild/Postal2Game/Classes/P2Pawn.uc:3205` | `NewItem.SetOwner(Self);` | AddInventory，库存物品归属 pawn | **是（库存归属）** | 同上 |
| S7 | `rebuild/Postal2Game/Classes/P2Pawn.uc:3435` | `Item.SetOwner(None);` | DeleteInventory，库存物品归属清空 | **是（库存归属）** | 同上 |
| S8 | `rebuild/Postal2Game/Classes/P2Weapon.uc:2945` | `MF.SetOwner(Owner);` | 武器相关物品转移 | **是（库存/武器归属）** | 同上 |
| S9 | `rebuild/AWInventory/Classes/AWGrenadeProjectile.uc:21` | `SetOwner(Instigator);` | 投射物生成时归属发射者 | 否（武器/投射物） | 同上 |
| S10 | `rebuild/AWInventory/Classes/GaryHeadWeapon.uc:45` | `SetOwner(Instigator);` | 同上 | 否 | 同上 |
| S11 | `rebuild/AWInventory/Classes/GaryHeadWeapon.uc:68` | `SetOwner(Instigator);` | 同上 | 否 | 同上 |
| S12 | `rebuild/AWInventory/Classes/MacheteWeapon.uc:674` | `SetOwner(Instigator);` | 同上 | 否 | 同上 |
| S13 | `rebuild/AWInventory/Classes/ScytheWeapon.uc:631` | `SetOwner(Instigator);` | 同上 | 否 | 同上 |
| S14 | `rebuild/AWInventory/Classes/SledgeWeapon.uc:633` | `SetOwner(Instigator);` | 同上 | 否 | 同上 |
| S15 | `rebuild/BaseFX/Classes/Explosion.uc:68` | `SetOwner(None);` | 爆炸特效无 Owner | 否 | 同上 |
| S16 | `rebuild/BaseFX/Classes/FireEmitter.uc:72` | `SetOwner(None);` | 火焰特效无 Owner | 否 | 同上 |
| S17 | `rebuild/BasePeople/Classes/AWPerson.uc:1974` | `usestump.SetOwner(usepawn);` | 木桩归属人物 | 否 | 同上 |
| S18 | `rebuild/BasePeople/Classes/BloodSpoutFeeder.uc:119` | `SetOwner(None);` | 血喷特效无 Owner | 否 | 同上 |
| S19 | `rebuild/BasePeople/Classes/ThroatBloodSpoutFeeder.uc:125` | `SetOwner(None);` | 同上 | 否 | 同上 |
| S20 | `rebuild/FX/Classes/FluidTrail.uc:62` | `SetOwner(None);` | 流体迹象无 Owner | 否 | 同上 |
| S21 | `rebuild/FX/Classes/SmokeHitPuff.uc:31` | `SetOwner(None);` | 烟雾特效无 Owner | 否 | 同上 |
| S22 | `rebuild/FX/Classes/SparkHit.uc:29` | `SetOwner(None);` | 火花特效无 Owner | 否 | 同上 |
| S23 | `rebuild/FX2/Classes/WeatherEffect.uc:28` | `SetOwner(Player);` | 天气特效归属玩家 | 否 | 同上 |
| S24 | `rebuild/Inventory/Classes/GrenadeProjectile.uc:43` | `SetOwner(Instigator);` | 手雷投射物归属发射者 | 否 | 同上 |
| S25 | `rebuild/MultiBase/Classes/GameObject.uc:33` | `SetOwner(None);` | 游戏对象无 Owner | 否 | 同上 |
| S26 | `rebuild/Postal2Game/Classes/FireTorsoEmitter.uc:83` | `SetOwner(None);` | 躯干发射器无 Owner | 否 | 同上 |
| S27 | `rebuild/Postal2Game/Classes/P2DualWieldWeapon.uc:136` | `LeftWeapon.SetOwner(Instigator);` | 双持副武器归属 | 否 | 同上 |

> 排除项（未计入 27 处）：`rebuild/Postal2Game/Classes/AnimalController.uc:121,174`（2 行注释 `//FPSPawn(Pawn).SetOwner(...)`）、`rebuild/Engine/Classes/Actor.uc:809`（`native(272) final function SetOwner` 声明）、`Inventory.uc:307/310`、`Pawn.uc:677/693`（`SetOwnerDisplay`，非 `SetOwner`）、`Head.uc:661/685`、`Limb.uc:725/764`（`SetOwners(...)`，不同函数）。

**旅行/库存逐条判定：**
- 库存加入（Pawn.uc:922 `AddItem`，P2Pawn.uc:3205 `AddInventory`）：`NewItem.SetOwner(Self)`，**是**——库存物品的 Owner 被设为持有 pawn，经 SetOwner 建立归属。
- 库存移除/删除（Pawn.uc:961，P2Pawn.uc:3435 `DeleteInventory`）：`Item.SetOwner(None)`，**是**——Owner 清空。
- 武器交接（P2Weapon.uc:2945 `MF.SetOwner(Owner)`）：**是**（库存/武器归属）。
- 旅行（`PreLevelChange.uc`、`SendPlayerTo.uc`、`PostTravel.uc`）：**无 `SetOwner` 调用**；旅行链不通过 SetOwner 转移 Owner（与 GUR-061 Q2 既有结论一致：脚本 `TravelInv` 打包 + `GameState` 载体，无独立原生转移帮手）。
- 控制器归属（Pawn.uc:303/311/1276）：**否**——与旅行/库存无关。
- 投射物/FX/特效（Instigator/None）：**否**——与旅行/库存无关。

---

## 5. 旅行链收尾（任务 3）

### 5.1 本地旅行时库存 Actor 的 Owner 关系处理（结合 T20-01/02）

T20-01/T20-02 已有静态结论（保留，本步不重复推导，仅引用）：
- 本地旅行：`UGameEngine::Tick` → `UGameEngine::Browse`（`[vtable+0xd8]` @ `0x81dd631`）→ `LoadMap` 直接；**不构造 `UNetPendingLevel`**，`[Engine+0x118]` (GPendingLevel) 保持 NULL；`?load=` 走更早的 save-load `LoadMap` 分支（`0x81d3d3c`）。
- 库存转移：无独立原生转移帮手（`ExportTravel` @ `0x81d6860` 仅做 bTravel 属性的**文本属性导出**；`SpawnPlayActor` @ `0x81f2c20` 仅做 accepted-actor 与 `TravelPreAccept/TravelPostAccept` 派发）。GUR-061 Q2 既有结论：`NO_HELPER_LOCATED_WITHIN_REVIEWED_SCOPE`；转移靠脚本 `TravelInv` 打包 + `GameState` 作为 pawn 库存链载体；**跨旅行指针同一性与守恒静态不可证**。

结合本步 SetOwner 分析：
- 本地旅行**不经 `SetOwner`** 转移库存 Actor 的 Owner：旅行相关脚本文件（`PreLevelChange`/`SendPlayerTo`/`PostTravel`）中无任何 `SetOwner` 调用；二进制内 `SetOwner` 的原生调用点仅为 `DestroyActor`（`Owner=None`，销毁时清空）与 `SpawnActor`（新 Actor 归 `LevelInfo`），均与旅行库存转移无关。
- 库存物品在**平时**的 Owner 关系由 `AddItem`/`AddInventory`（`NewItem.SetOwner(Self)`）与 `RemoveItem`/`DeleteInventory`（`Item.SetOwner(None)`）建立/清空；旅行时这些物品随 `TravelInv` + `GameState` 载体一并携带，Owner 字段是否随之保留/重设，**静态不可证**（属 GUR-061 运行时/指针同一性范畴）。
- `SetOwner` 在旅行链中的角色：**无直接角色**；它只在库存增删与生成/销毁时设置/清空 Owner，不参与跨关卡库存转移。

### 5.2 GUR-061 子问题：本步可关闭 / 剩余清单

GUR-061 原登记：`current_status=OPEN_BLOCKED_BY_NATIVE`, `disposition=PRESERVED`（PCE-WS-03 OWN-010，`__NFUN_272__` 即 SetOwner 的 token 272 边界；ELF 注册/地址此前 `NOT_VERIFIABLE`，现由 T20-11 + 本步补全注册链）。

| 子问题 | 本步能否关闭 | 判定依据 | 剩余状态 |
|---|---|---|---|
| `__NFUN_272__`/native 272 是否对应 `AActor::execSetOwner` 并有 ELF 注册 | **已关闭（静态）** | T20-11：index 272 → `0x082799f0`，调用点 `0x08111ea1`，按类表 slot 103；本步：execSetOwner 委派 `AActor::SetOwner` (0x0819ca20)，Owner 字段 `this+0x74` | 运行时实际调用仍未验证（与 PCE-WS-03 OWN-010 边界一致） |
| 旅行/库存所有权转移是否经原生 `SetOwner` | **已关闭（静态，否）** | 脚本旅行文件无 SetOwner；二进制 SetOwner 调用点仅 DestroyActor/SpawnActor/execSetOwner，与旅行无关 | 无 |
| 本地旅行是否构造 `UNentPendingLevel`（GUR-061 Q1a/Q1b） | 本步不改既有结论 | 复用 T20-01/T20-02：本地旅行不构造；`Success`/`SentJoin`/`FilesNeeded` 仅网络 pending 回调写入 | 保留既有结论（静态） |
| 库存跨旅行的指针同一性/守恒 | **不能关闭（须运行时）** | GUR-061 Q2/Q4b 既有结论 `NOT_VERIFIABLE`；本步无新动态证据 | 保留 `OPEN_BLOCKED_BY_NATIVE / NOT_VERIFIABLE`（PCE-WS-03 边界） |
| `TravelPreAccept`/`TravelPostAccept` 派发顺序与对象 | **不能关闭（须运行时）** | 属 GUR-031/GUR-058 范围，SetOwner 不涉及 | 保留 |
| `ExportTravel` bTravel 文本导出是否与 Owner 二进制处理交集 | **部分（静态）** | `ExportTravel` @ 0x81d6860 仅文本导出 bTravel 属性/对象引用路径名，不写 Owner；与 SetOwner 无交集 | 保留（T20-10 范围） |

**剩余需运行时/进一步授权的 GUR-061 相关清单：**
1. 库存 Actor 实例是否在跨关卡旅行后保持相同指针（指针同一性）。
2. 库存/金钱/弹药等数量跨旅行的守恒性。
3. `TravelPreAccept`/`TravelPostAccept` 对每个库存 Actor 的实际调用顺序与目标对象。
4. `Owner` 字段在旅行中是否被保留或重设（与 `TravelInv`/`GameState` 载体的交互）。

---

## 6. 映射 CSV（`native/09_NATIVE_SETOWNER_CALLSITES.csv`）

共 33 行：3 处二进制原生调用点 + 1 处 `execSetOwner` 无直接调用点声明行 + 27 处脚本调用点 + 表头。列：`scope,target,address,line,argument,travel_inventory_relevant,evidence_level,note`。

- `scope`：`binary_native_SetOwner` / `binary_native_execSetOwner` / `script`。
- `address`：无 `0x`，8 位十六进制（与 `nm`/`objdump` 一致）；脚本行无地址留空。
- `line`：脚本行号；二进制留空。
- `travel_inventory_relevant`：`是`/`否`。
- `evidence_level`：`符号表实锤` / `反汇编推断` / `脚本源码（行为未动态验证）`。

关键行示例：

```
scope,target,address,line,argument,travel_inventory_relevant,evidence_level,note
binary_native_SetOwner,ULevel::DestroyActor,81f0ed3,,esi.SetOwner(None),否,符号表实锤+反汇编推断,销毁 Actor 时清空 Owner
binary_native_SetOwner,ULevel::SpawnActor,81f2600,,newActor.SetOwner(LevelInfo),否,符号表实锤+反汇编推断,新生成 Actor 归属关卡信息 Actor
binary_native_execSetOwner,AActor::execSetOwner,8279a58,,this.SetOwner(NewOwner) via bytecode,否,符号表实锤+反汇编推断,execSetOwner 内部委派原生 SetOwner；execSetOwner 自身无直接调用者（VM 经 GNatives[272] 分发）
script,Pawn::AddItem, ,922,NewItem.SetOwner(Self),是,脚本源码（行为未动态验证）,库存物品 Owner 设为持有 pawn
script,Pawn::RemoveItem, ,961,Item.SetOwner(None),是,脚本源码（行为未动态验证）,库存物品 Owner 清空
script,PostTravel, ,,(none),否,,旅行文件中无 SetOwner 调用
```

完整清单见 `native/09_NATIVE_SETOWNER_CALLSITES.csv`。

---

## 7. 核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| execSetOwner 函数 | 0x082799f0, size 0xb8 | 已反汇编全函数 | ✅ |
| AActor::SetOwner 函数 | 0x0819ca20, size 0x110 | 已反汇编全函数 | ✅ |
| Owner 字段偏移 | this+0x74 | 反汇编推断 | ✅（标注推断） |
| 二进制直接调用 execSetOwner | 0 处 | 0 处（VM 经 GNatives[272]） | ✅ |
| 二进制直接调用 AActor::SetOwner | 3 处 | 3 处（DestroyActor/SpawnActor/execSetOwner） | ✅ |
| 脚本 SetOwner 实际调用 | 27 处 | 27 处 | ✅ |
| 旅行文件 SetOwner 调用 | 0 处 | PreLevelChange/SendPlayerTo/PostTravel 均 0 | ✅ |
| native 272 / execSetOwner 注册链 | index 272 → 0x082799f0 | 已确认（T20-11 + 本步） | ✅ |
| 仅 `native/` 新增 | 是 | `NATIVE_SETOWNER_REPORT.md`、`09_NATIVE_SETOWNER_CALLSITES.csv` | ✅ |
| 运行时未写成已验证 | 是 | 全文标注 反汇编推断/脚本源码（行为未动态验证） | ✅ |

---

## 8. 结论

1. **execSetOwner（0x082799f0）** 仅为 exec 入口桩：从字节码拆解 `NewOwner` actor 参数，再 `call AActor::SetOwner(0x0819ca20)`；自身不写 Owner、不触事件/链表，也无直接调用者（由 VM `GNatives[272]` 分发）。
2. **AActor::SetOwner（0x0819ca20）** 才是真正实现：`this->Owner`（偏移 `0x74`，反汇编推断）赋值、置脏位 `this+0x2b` bit 0、旧/新 Owner 经 `FindFunctionChecked`+`vtable+0x14` 通知、递归守护计数器 `0x85a9dc0`/`0x85a1dc0`。
3. **原生调用点计数：** `AActor::SetOwner` 被直接调用 3 处（`DestroyActor` 清空 `None`、`SpawnActor` 设 `LevelInfo`、`execSetOwner` 委派）；`execSetOwner` 无直接调用点。
4. **脚本调用点计数：** 27 处实际 `SetOwner(` 调用；其中库存归属相关（Pawn AddItem/RemoveItem、P2Pawn AddInventory/DeleteInventory、P2Weapon 交接）共 5 处，**是**；旅行文件（PreLevelChange/SendPlayerTo/PostTravel）0 处，**否**。
5. **旅行链判定：** 本地旅行不经 `SetOwner` 转移库存 Actor Owner；Owner 关系仅在库存增删/生成销毁时由 SetOwner 建立或清空；旅行本身依赖脚本 `TravelInv` + `GameState` 载体，指针同一性与守恒仍 `NOT_VERIFIABLE`。
6. **GUR-061：** `__NFUN_272__`→`execSetOwner` 注册链已静态补全；“旅行是否经 SetOwner 转移所有权”可静态判为否；指针同一性/守恒/`TravelPreAccept`/`TravelPostAccept` 实际顺序仍须运行时，保留 PCE-WS-03 边界。

---

**提交信息：** `Add T20-09 SetOwner exec/native analysis and callsites (step 3)`  
**分支：** `rebuild/stp-ucc-trial`  
**提交 SHA：** 待 `git commit` 后填入  
**推送 remote：** `git@github.com:ousaki410/postal2.git`
