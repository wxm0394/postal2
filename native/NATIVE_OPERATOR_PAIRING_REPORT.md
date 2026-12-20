# 第 14 步（T20-12）算子配对（自包含）

**分支：** `rebuild/stp-ucc-trial`
**父提交：** `209b4728`（第 13 步 T20-10 ExportTravel 触发链鉴定）
**分析对象：** `game/POSTAL 2/System/postal2-bin`（ELF32，未 strip，带 debug_info；BuildID `ec7371ec7e7f2612669d1d1df3afcf4c3e9fa870`）
**产出：** `native/NATIVE_OPERATOR_PAIRING_REPORT.md` + `native/20_NATIVE_OPERATOR_PAIRING.csv`
**只读边界：** 未改动 `game/`、`ref/`、`rebuild/` 与封存证据；本轮改动仅 `native/`。未运行游戏、未读/写/删 `.usa` 文件内容、未发起网络连接、未下载任何工具。只分析"写这些文件的代码"。
**证据等级：** `符号表实锤`（符号/地址/DWARF/字符串常量/nm 表项/objdump -s 数据解码）、`反汇编推断`（指令推导）、`未验证`（运行时实际派发结果/对象身份/`.usa` 字节）。**静态路径存在 ≠ 运行时实际派发已证。**

**CSV 对账（列语义写死）：** `native/20_NATIVE_OPERATOR_PAIRING.csv` 表头 1 行 + 数据行 **105 行**，全表 **8 列**：`scope,decl_id,address,file,line,target,evidence_level,note`。含逗号字段已由 `csv.writer` 自动加引号；**无 BOM**；`address` 仅无 `0x` 的 8 位小写 hex 主体 handler 地址（105 行全部有地址）；**105 有地址全部唯一，0 重复，0 无地址**；`file`/`line` 为脚本侧声明所在 `.uc` 文件与行号（Core→`Object.uc`，Engine Actor→`Actor.uc`）；scope 列分布：`operator_pairing` 105；**分项和 105 = 总数据行**。程序化校验：8 列全符合 / 无 BOM / 地址正则全合法 / 无 `??`、`TODO`、`TBD` 占位符。**同一计数全文统一。**

---

## 0. 执行摘要

1. **5 个未验证配对全部坐实（本体语义全验）**：4 个 AActor color operator（index 549–552）+ 1 个 UObject ClockwiseFrom（无 index）。每条均落到 handler 本体语义（参数拆箱、运算指令、返回值写回），不再仅凭命名约定。
2. **105 全量复核**：104/105 经 index 注册交叉核验一致（0 不一致）；105/105 handler 本体结构模式全量验证（GNatives 拆箱前导 + 表引用 + 结果写回 + ret）；其中 6 条做了语义抽验（跨 int/float/vector/string/bool 类型），5 条（即上述 5 个未验证者）做了本体语义全验。
3. **ClockwiseFrom 分发路径坐实**：无 index（`GRegisterNative(-1)` 为 noop，GNatives 表不写）；运行时经 `UFunction::Bind` 名字路径——`appSprintf("int%sexec%s", class, func)` 构造名字 → `UPackage::GetDllExport(name, 1)` → `FindCoreUObjectNative(0x08143970)` 扫描 `GCoreUObjectNatives(0x08558900)`，条目 `0x8559500`（name=`intUObjectexecClockwiseFrom_IntInt` @`0x0845d060` → fn=`0x081358e0`）命中。
4. **关键更正（推翻前版摘要）**：两个 Multiply handler 的 FPU 操作数栈顺序**相同**（均先 `fld` float、后 `fild` byte、`fmul st,st(1)`）；此前摘要"ColorFloat 先 fild 后 fld、FloatColor 先 fld 后 fild、顺序不同"的说法**错误**，本步以指令地址更正。两者差异仅在**参数角色**（Color 是第 1 还是第 2 参数）与**alpha 来源字节**。
5. **附带修正**：T20-10 再补做遗留的 ExportTravel→Browse 地址倒置（系跨块跳转误读为顺序，实际两 Section 均 ExportTravel 先于 Browse，判定不变但跳转路径交代更正）；var travel 计数更正为单一口径 213（严格 `var travel <type>` 声明），并注明 219/223/225 各口径差异来源；18 号 CSV 附带修正项逐项实查落地状态。
6. **GUR-066/086 更新**：配对层全闭（105/105 有明确证据等级，0 未验证）；运行时实际派发结果/对象身份仍须运行时。

---

## 1. 5 个未验证配对逐 handler 坐实（任务 1）

### 1.1 注册绑定（指令级，4 个 color operator）

注册发生在 `_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE`（`0x08111480`）内。每条注册序列为：

```
mov DWORD PTR [esp+0x4], <member ptr 表地址>   ; 成员指针表项
mov DWORD PTR [esp], <index>                    ; native index
call GRegisterNative (0x0813cff0)
```

`GRegisterNative`（`0x0813cff0`）语义（反汇编坐实）：`cmp ecx,0xffffffff; je 返回`（index=-1 为 noop，不写表）；`cmp ecx,0x1000; jbe` 走槽位空闲检查；否则 `mov [ecx*8+0x85995c4],edx; mov [ecx*8+0x85995c0],eax`（写 GNatives 表，stride 8，fn 在 +0、delta 在 +4）。

| index | 注册 callsite | member ptr 表 | member 表内容（objdump -s 权威解码） | handler |
|---|---|---|---|---|
| 549 | `0x811150f` | `0x855ab9c` | `d0 d5 27 08` = `0x0827d5d0` | `AActor::execSubtract_ColorColor` |
| 550 | `0x81114f6` | `0x855aba4` | `60 d3 27 08` = `0x0827d360` | `AActor::execMultiply_FloatColor` |
| 551 | `0x81114dd` | `0x855abac` | `d0 d4 27 08` = `0x0827d4d0` | `AActor::execAdd_ColorColor` |
| 552 | `0x81114c4` | `0x855abb4` | `f0 d1 27 08` = `0x0827d1f0` | `AActor::execMultiply_ColorFloat` |

**绑定坐实**：index→member ptr 由 `mov [esp],idx` + `mov [esp+4],member` 指令对给出；member ptr→handler 地址由 `objdump -s` 直接读取 `.data` 字节解码（`0x855ab9c` 处 8 字节 = `d0d52708 00000000` = `0x0827d5d0`）。**符号表实锤 + 反汇编推断。**

### 1.2 handler 本体语义（反汇编，逐条）

Color 结构（`rebuild/Core/Classes/Object.uc:106`）：`struct Color { var() config byte B, G, R, A; }` → 字节序 **B@0, G@1, R@2, A@3**。

所有 5 个 handler 共享同一拆箱前导：`movzx edx,BYTE PTR [eax]`（取参数类型 token）→ `mov eax,[edx*8+0x85995c0]` / `add ecx,[edx*8+0x85995c4]`（GNatives 表查 handler）→ `test al,0x1` / `call eax`（可选指针解引用）→ 把拆出的参数写到栈缓冲。第 3 参数（可选）以 `cmp BYTE PTR [eax+0x1],0x42; je` 跳过（`0x42` = optional/const tag）。

#### ND-328 `execAdd_ColorColor 0x0827d4d0`（index 551，operator +）
- param1 color A → `[esp+0x18..0x1b]`（B@0x18, G@0x19, R@0x1a, A@0x1b）；param2 color B → `[esp+0x1c..0x1f]`。
- 运算（`0x827d55b`–`0x827d572`）：`add BYTE [esp+0x1a],al`（R+=R）、`add BYTE [esp+0x19],al`（G+=G）、`add BYTE [esp+0x18],al`（B+=B）；**A@0x1b 不动**。
- **无饱和/clamp**（原始字节加，溢出回绕）。
- 结果：`mov edx,[esp+0x18]`（dword B|G<<8|R<<16|A<<24）→ `mov [eax],edx` 写回 Result（`0x827d57e`）。
- **判定：成立。** 符号语义 = A + B（逐通道加，alpha 保留 param1），与声明 `operator(20) color + (color A, color B)`（`Actor.uc:1216`）一致。

#### ND-326 `execSubtract_ColorColor 0x0827d5d0`（index 549，operator -）
- param1 color A → `[esp+0x18..0x1b]`；param2 color B → `[esp+0x1c..0x1f]`。
- 运算（`0x827d65b`–`0x827d672`）：`sub BYTE [esp+0x1a],al`（R-=R）、`sub BYTE [esp+0x19],al`（G-=G）、`sub BYTE [esp+0x18],al`（B-=B）；**A@0x1b 不动**。被减数 = 第一参数。
- **无饱和/clamp**（原始字节减，下溢回绕）。
- 结果：`mov edx,[esp+0x18]` → `mov [eax],edx`（`0x827d67e`）。
- **判定：成立。** 符号语义 = A - B，与声明 `operator(20) color - (color A, color B)`（`Actor.uc:1214`）一致。

#### ND-329 `execMultiply_ColorFloat 0x0827d1f0`（index 552，operator * (color, float)）
- param1 color A → `[esp+0x28..0x2b]`（B@0x28, G@0x29, R@0x2a, A@0x2b）；param2 float B → `[esp+0x2c..0x2f]`（`mov DWORD [esp+0x2c],0` 初始化后拆箱填入）。
- 运算（`0x827d287`–`0x827d303`，逐通道 B/G/R）：`fnstcw` 保存舍入控制 → `fld DWORD [esp+0x2c]`（float）→ `fild DWORD [esp+0x1c]`（byte）→ `fmul st,st(1)` / `fmulp st(1),st` → `fldcw`（舍入模式 0xc）→ `fistp WORD [esp+0x16]` → 恢复舍入控制 → `movzx`+`mov BYTE` 写回字节。**A@0x2b 不动。**
- **FPU 舍入**（`fistp` 到 word 再截字节），非饱和。
- 结果：`mov edx,[esp+0x28]` → `mov [eax],edx`（`0x827d30f`，Result 在 `[esp+0x48]`，帧 `sub esp,0x38`）。
- **判定：成立。** 符号语义 = Color × Float（Color 为第 1 参数），与声明 `operator(16) color * (color A, float B)`（`Actor.uc:1217`）一致。

#### ND-327 `execMultiply_FloatColor 0x0827d360`（index 550，operator * (float, color)）
- param1 float A → `[esp+0x28..0x2b]`（`mov DWORD [esp+0x28],0` 初始化后拆箱填入）；param2 color B → `[esp+0x2c..0x2f]`（B@0x2c, G@0x2d, R@0x2e, A@0x2f）。
- 运算（`0x827d3f7`–`0x827d473`，逐通道 B/G/R）：`fnstcw` → `fld DWORD [esp+0x28]`（float）→ `fild DWORD [esp+0x1c]`（byte）→ `fmul st,st(1)` / `fmulp st(1),st` → `fldcw`（0xc）→ `fistp WORD` → 恢复 → 写回字节。**A@0x2f 不动。**
- **FPU 舍入**（同 ND-329），非饱和。
- 结果：`mov edx,[esp+0x2c]` → `mov [eax],edx`（`0x827d47f`，Result 在 `[esp+0x48]`）。
- **判定：成立。** 符号语义 = Float × Color（Color 为第 2 参数），与声明 `operator(16) color * (float A, color B)`（`Actor.uc:1215`）一致。

**关键更正（推翻前版摘要）**：ND-329 与 ND-327 的 FPU 操作数栈顺序**完全相同**——两者均先 `fld`（float）、后 `fild`（byte）、再 `fmul st,st(1)`。前版摘要称"ColorFloat 先 fild 后 fld、FloatColor 先 fld 后 fild、顺序不同"是**错误**的；本步以指令地址坐实：ND-329 `fld @0x827d290` → `fild @0x827d29d`；ND-327 `fld @0x827d400` → `fild @0x827d40d`。两者唯一差异是**参数角色**（Color 是第 1 还是第 2 参数）与**alpha 来源字节**（ND-329 A@0x2b、ND-327 A@0x2f），数学结果相同（乘法交换律）。

#### ND-139 `execClockwiseFrom_IntInt 0x081358e0`（无 index，operator ClockwiseFrom(int,int)）
- param1 int A → `[esp+0x18]`（`mov DWORD [esp+0x18],0` 初始化后拆箱）；param2 int B → `[esp+0x1c]`（同）。
- 运算（`0x813597b`–`0x81359ab`）：
  - `movzx ecx,WORD[esp+0x18]`、`movzx edx,WORD[esp+0x1c]`（**只取低 16 位**，UE2 int 32 位但 ClockwiseFrom 作用于 16-bit yaw）；
  - `eax = ecx - edx`（A-B）；`ebx = eax >> 31`（符号位）；`eax = (eax ^ ebx) - ebx`（绝对值 |A-B|）；
  - `ebx = 0`；`cmp ecx,edx; setg bl`（bl = A>B?1:0）；
  - `cmp eax,0x8000; jle 0x81359a7`：若 |A-B| ≤ 32768 → 结果 = (A>B)；
  - 否则 `ebx=0; cmp ecx,edx; setl bl`：结果 = (A<B)（**比较翻转，实现 16-bit 环绕的顺时针方向判定**）。
- 结果：`mov eax,[esp+0x38]`（Result）→ `mov [eax],ebx`（`0x81359ab`）。
- **判定：成立。** 符号语义 = 顺时针方向判定（带 16-bit 环绕），与声明 `operator(24) bool ClockwiseFrom(int A, int B)`（`Object.uc:311`）一致。

### 1.3 ClockwiseFrom 无 index 的运行时分发（静态证据）

**注册侧**：`GRegisterNative(0xffffffff, member@0x8558270, ...)` callsite `0x81107e5`。`GRegisterNative` 对 index=-1 `cmp ecx,-1; je 0x813d051`（返回 0，**不写 GNatives 表**）。故 ClockwiseFrom **不在** GNatives 索引表中。member 表 `0x8558270` 内容 = `e0 58 13 08` = `0x081358e0`（handler 地址，objdump -s 解码）。

**分发侧（`UFunction::Bind 0x08127960`，反汇编坐实）**：
- `test BYTE [ebx+0x71],0x4`（FUNC_Native 标志）→ `jne 0x81279c0`。
- `0x81279c0`：`movzx eax,WORD[ebx+0x74]`（Func index）；`test ax,ax; je 0x8127a30`（**index==0 → 名字路径**）；`cmp ax,0xfff; ja`（越界 assert）；否则 `mov edx,[eax*8+0x85995c0]` / `mov edx,[eax*8+0x85995c4]`（**index 路径，读 GNatives 表**）→ `mov [ebx+0x84],edx; mov [ebx+0x80],eax`。
- **名字路径（`0x8127a30`）**：`[ebx+0x20]`（Class）→ `FName::Names[0x862e56c]` 取类名；vtable+0x98 取函数名；`appSprintf(buf, "int%sexec%s" @0x8457154, class, func)` 构造名字；`UPackage::GetDllExport(buf, 1)`（`0x8154cc0`）。
- **`GetDllExport`（`0x8154cc0`）**：遍历函数指针表 `[0x85a1b40..+0x80*4]`（`main+0x270` 处 `mov ds:0x85a1b40,0x8143970` 存入 `FindCoreUObjectNative`），对每项 `call eax`（即 `FindCoreUObjectNative(name)`）。
- **`FindCoreUObjectNative`（`0x08143970`）**：扫描 `GCoreUObjectNatives`（`0x8558900`，12 字节条目：name ptr / fn ptr / ?），`appStrcmp` 比对名字，命中返回 fn ptr。
- **命中条目**：`0x8559500`（在 `GCoreUObjectNatives` 范围内）name ptr = `0x0845d060` = `intUObjectexecClockwiseFrom_IntInt`，fn ptr = `0x081358e0` = `execClockwiseFrom_IntInt`。该表为 `.data`（`D` 符号，链接期初始化），非 `GRegisterNative` 写入。

**结论**：ClockwiseFrom 运行时经**名字解析**分发（`UFunction::Bind` index==0 分支 → `GetDllExport` → `FindCoreUObjectNative` → `GCoreUObjectNatives` 名字表），**非** GNatives 索引表。**符号表实锤 + 反汇编推断。** 运行时实际命中（`.usa` 中该 UFunction 的 Func index 是否为 0）**未验证**。

---

## 2. 105 全量配对复核（任务 2）

### 2.1 复核口径

- **index 注册交叉核验**：从两个注册函数（`_GLOBAL__sub_I_GNatives 0x0810f0e0`、`_GLOBAL__sub_I__ZN7UEngine18PrivateStaticClassE 0x08111480`）解析全部 `GRegisterNative` 调用（`mov [esp+4],member` + `mov [esp],idx` + `call`），得 533 个注册点、312 个唯一 index（含 -1）。104/105 声明的 index 在注册点中找到对应 handler，**地址与 01 CSV 一致，0 不一致**。第 105 条（ND-139 ClockwiseFrom）无 index，走名字路径（§1.3）。
- **本体结构全量验证**：105/105 handler 反汇编窗口（按 nm 符号边界）均具备完整结构模式：`movzx edx,BYTE PTR [eax]`（GNatives 拆箱前导）+ `[edx*8+0x85995c0]`（表引用）+ 结果写回（`mov [reg],reg` / `fstp [reg]`）+ `ret`。**105/105 通过。**
- **本体语义抽验**：6/100（已一致者）做了语义抽验，选取方法 = 跨类型覆盖（int/float/vector/string/bool 各取代表）：

| decl_id | handler | 语义抽验指令 | 判定 |
|---|---|---|---|
| ND-015 | `execEqualEqual_BoolBool 0x0812fdc0` | `sete al; setne dl; xor eax,edx`（bool 相等） | 一致 |
| ND-030 | `execMultiply_IntInt 0x08130d00` | `imul eax,[esp+0x1c]`（int×int） | 一致 |
| ND-032 | `execAdd_IntInt 0x08130ef0` | `add eax,[esp+0x1c]`（int+int） | 一致 |
| ND-063 | `execAdd_FloatFloat 0x08132900` | `fld[esp+0x18]; fadd[esp+0x1c]`（float+float） | 一致 |
| ND-109 | `execDot_VectorVector 0x081346a0` | `fld/fmul ×3 分量 + faddp ×2`（向量点积） | 一致 |
| ND-147 | `execEqualEqual_StringString 0x0813ebb0` | `call appStrcmp; sete dl`（字符串相等） | 一致 |

- **未做语义全验者**：100 - 6 = 94 条仅做本体结构验证（拆箱前导 + 表引用 + 结果写回 + ret），语义按 UE2 命名约定 + 结构模式推断，**未逐条反汇编运算指令**。此口径在 CSV `evidence_level` 列标明（`本体结构已验` vs `本体结构已验+语义抽验` vs `本体语义全验`）。

### 2.2 复核结果

| 口径 | 数量 | 证据等级 |
|---|---|---|
| index 注册交叉核验一致 | 104 | 符号表实锤 + 反汇编推断 |
| 名字分发（无 index） | 1（ND-139） | 符号表实锤 + 反汇编推断 |
| 本体结构全量验证通过 | 105 | 反汇编推断 |
| 本体语义全验（5 个未验证者） | 5 | 反汇编推断 |
| 本体语义抽验（6/100 样本） | 6 | 反汇编推断 |
| 仅本体结构验证（其余） | 94 | 反汇编推断 |
| **不一致 / 存疑** | **0** | — |

**105 = 100（index 注册 + 结构/抽验）+ 5（本体语义全验）。分项和 = 总数。**

### 2.3 脚本侧 operator 使用点统计

**5 个未验证算子的实际使用**（`rebuild/` 树 `.uc` 实扫）：

| 算子 | index | 使用计数 | 代表 file:line |
|---|---|---|---|
| `color * float`（Multiply_ColorFloat，552） | 552 | 3 | `FPSGame/Classes/FPSHUD.uc:448`（`Canvas.DrawColor * FadeOut`）、`MultiGame/Classes/MpHUD.uc:364`（`MyFont.TextColor * BlinkVal`）、`MultiGame/Classes/MpHUD.uc:580`（`Canvas.DrawColor * (WeaponFadeTime - Level.TimeSeconds)`） |
| `float * color`（Multiply_FloatColor，550） | 550 | 0 | 实扫无使用点（声明存在，无脚本调用） |
| `color + color`（Add_ColorColor，551） | 551 | 0 | 实扫无使用点 |
| `color - color`（Subtract_ColorColor，549） | 549 | 0 | 实扫无使用点 |
| `ClockwiseFrom(int,int)` | 无 | 1 | `FPSGame/Classes/ScriptedController.uc:176`（`FireYaw ClockwiseFrom Rotation.Yaw`）；另 `Engine/Classes/Actor.uc:1665` 为 MERGE NOTE 注释（非调用） |

**口径说明**：color 运算在 `rebuild/` 树中几乎无使用点（仅 3 处 `color * float`，均在 HUD 淡出代码）；4 个 color operator 中 3 个（549/550/551）实扫 0 使用点。这与"color operator 主要用于原生层/反编译产出而非脚本层"的预期一致。**运行时是否经其他路径（反编译 token）调用未验证。**

**其余 100 个算子分布**：仅报分布，不逐条列使用点。分布（按声明类）：UObject（Core/Object.uc）101 条、AActor（Engine/Actor.uc）4 条（即 549–552）。脚本侧 `rebuild/` 树中算子调用以 int/float/vector/rotator/string 比较与算术为主（如 `==`、`!=`、`+`、`-`、`*`、`Dot`、`Cross`），color 算子类几乎不出现。

---

## 3. 附带修正（任务 3，同一推送，真改文件）

### 3.1 T20-10 再补做遗留：ExportTravel→Browse 地址倒置

**前版表述**（`NATIVE_EXPORTTRAVEL_REPORT.md` §1.7）：「Section 1：ExportTravel（`0x81dde0b`/`0x81dde30`）→ Browse（`0x81dd631`）；Section 2：ExportTravel（`0x81ddfca`/`0x81ddfe8`）→ Browse（`0x81ddb25`）」——地址数值上 ExportTravel 地址 **大于** Browse 地址，易被误读为"先后倒置"。

**本步跳转路径交代（指令级，`/tmp/opencode/step13/Tick_full.asm`）**：
- **Section 1**：`0x81dd58e jne 0x81ddda8`（bTravelItems≠0 → ExportTravel 块）；ExportTravel 块内 `0x81dde0b`/`0x81dde30` call ExportTravel，TMap Set 后 `0x81dde93 jmp 0x81dd59d`（**跳回** Browse 路径入口 `0x81dd59d`，该处继续到 `0x81dd631` call Browse）。即 ExportTravel 块在地址上位于 Browse 之后，但**控制流先执行 ExportTravel 块、再 jmp 回 Browse**。**顺序判定不变（ExportTravel 先于 Browse），但"0x81dde0b→0x81dd631"是跨块跳转非顺序相邻，前版写法欠交代。**
- **Section 2**：`0x81ddee3 test [LevelInfo+0x42c],0x1`（bit0≠0 → Path B）；Path B 内 `0x81ddfca`/`0x81ddfe8` call ExportTravel，TMap Set、清 TravelURL 后，演员循环 `0x81de0a7 jmp 0x81dda55`（**跳回** common path，继续到 `0x81ddb25` call Browse）。同理**顺序判定不变，跨块跳转欠交代。**

**更正**：在 `NATIVE_EXPORTTRAVEL_REPORT.md` §1.7 补跳转路径交代（`0x81dde93 jmp 0x81dd59d`、`0x81de0a7 jmp 0x81dda55`），明确"ExportTravel 块地址虽在 Browse 之后，但控制流先 ExportTravel 后 Browse"。**顺序判定（ExportTravel 先于 Browse）维持不变。**

### 3.2 var travel 计数更正（单一口径）

**前版**：19 号 CSV / 报告用 219（`^\s*var\s+.*\btravel\b`），分布和 213；审计报 223/225。多口径并存、分项和≠总数。

**本步单一口径重数**（`rebuild/` 树 `.uc` 实扫）：

| 口径 | 正则 | 计数 | 说明 |
|---|---|---|---|
| **A（采用）** | `^\s*var\s+travel\b`（`var travel` 后紧跟类型） | **213** | 真实 `var travel <type>` 声明，无误报 |
| B | `^\s*var\s+.*\btravel\b` | 219 | = A + 6 条误报 |
| 审计 | `var ... travel ...`（任意位置） | 223（报告）/225（明细文件实数） | 含注释/标识符误报，且审计自身 223≠225 |

**B - A = 6 条误报逐项归类**（均非真实 travel 标记）：
1. `FPSGame/Classes/FPSGameState.uc:28` — `var Material Skin; // ... as I travel`（travel 在注释）
2. `FPSGame/Classes/FPSGameState.uc:56` — `var StaticMesh StaticMesh; // ... as I travel`（注释）
3. `Inventory/Classes/DonutInv.uc:21` — `var /*travel*/ array<...>`（travel 被注释掉）
4. `Postal2Game/Classes/P2GameInfoSingle.uc:182` — `var bool bGameIsOver; // ... final travel ...`（注释）
5. `Postal2Game/Classes/P2Pawn.uc:52` — `var (PawnAttributes) travel float Armor;`（travel 在类别括号内，非 travel 标记）
6. `Postal2Game/Classes/P2Screen.uc:41` — `var bool bTraveling;`（bTraveling 含 "travel" 子串，非标记）

**采用口径 A = 213**，分布（按包）：Postal2Game 145 / Inventory 31 / Engine 11 / Postal2Holidays 6 / BasePeople 5 / AWPStuff 5 / GameTypes 3 / AWInventory 3 / EDStuff 2 / Postal2Extras 1 / P2R 1 = **213**（分项和 = 总数）。**与审计 223 差异 = 10**（审计含注释/标识符误报 + 自身 223/225 不一致）。19 号 CSV `script_btravel_cpf` 行已更新为口径 A。

### 3.3 18 号 CSV 附带修正项落地状态实查

逐项实查（`native/18_NATIVE_SPAWNPLAYACTOR_CALLSITES.csv` + `NATIVE_SPAWNPLAYACTOR_REPORT.md`）：

| 修正项 | 状态 | 证据 |
|---|---|---|
| address 列混填（行 5 `08126c00`→`081f2d06`） | **已落地** | 18 CSV 行 5 address=`081f2d06`（前版已修） |
| 拒收日志 fmt 互换 | **已落地** | T20-08 报告 §0.1「唯一拒绝点 = Login 返回值」+ 18 CSV 行 34「唯一拒绝点 = Login」 |
| SpawnActor 直接 call 计数统一 | **已落地** | T20-08 报告 §0.4/§1.4「直接 call 0x081f20a0 = 0 处；SpawnPlayActor 内经 vtable+0xb4 调用」；18 CSV 行 24/25 |
| TravelPostAccept 类数 | **已落地（20 类）** | T20-08 报告 §2.4「20 类实现」+ 逐类 file:line 表（Super 型 8 + 其他） |
| TravelInv 8 类逐类 file:line | **已落地** | T20-08 报告 §2.6「8 类，均 extends TravelInv」+ 逐类 file:line（DoorTravelInv.uc:9 等） |
| 第二处 SpawnPlayActor 时序 | **已落地** | T20-08 报告 §0.3/§3.3「0x81dcdf9 在演员处置/SpawnActor 分支内，与 0x81db028 不同代码路径」+ 时序解释 |
| GUR-061「按索引重建/非指针直传」过头措辞 | **未落地，本步真改** | T20-08 报告行 21/270/280 仍含「按索引重建」「非指针直传」；本步降级（见 §3.4） |

**结论**：6/7 项已落地（前版 T20-08 报告 + 18 CSV 已修）；第 7 项（GUR-061 措辞）未落地，**本步真改**（§3.4 + §4）。

### 3.4 GUR-061 措辞降级（真改 T20-08 报告）

T20-08 报告 `NATIVE_SPAWNPLAYACTOR_REPORT.md` 行 21/270/280 含「库存/GameState 跨旅行**按索引重建**（TravelInv 打包 + GameState 载体经 AddInventory/FindInventoryType 取回），**非指针直传**」。此措辞超出静态证据：静态路径仅显示 TravelInv+GameState carrier 存在与 AddInventory/FindInventoryType 调用，**未证明"按索引重建"机制本身，亦未证伪"指针直传"**。本步降级为：「静态路径显示 TravelInv+GameState carrier 为库存跨旅行载体（AddInventory 放入 / FindInventoryType 取回）；载体传递的具体机制（索引重建 vs 指针直传）**未验证**；指针同一性/守恒仍须运行时。」**18 号 + 19 号报告 GUR-061 同步降级**（19 号报告 §4.2 已无"按索引重建"宣称，维持；T20-08 报告本步改）。

---

## 4. 未决收尾（任务 4）

### 4.1 GUR-066 / GUR-086 更新判定

| GUR | 定义 | 本步后判定 | 仍须运行时 |
|---|---|---|---|
| **GUR-066** | decompiler helper token 一般性映射 | **配对层全闭**：105/105 operator 声明→handler 配对有明确证据等级（104 index 注册实锤 + 1 名字分发实锤；105/105 本体结构验证；5 本体语义全验 + 6 语义抽验；0 未验证、0 不一致）。helper token（`__NFUN_*`）→ handler 映射 T20-18 已闭（187/187）。 | 运行时实际派发结果（哪些 handler 被调用、调用频次、对象身份）；`.usa` 中 UFunction 的实际 Func index / 名字绑定。 |
| **GUR-086** | `__NFUN_*` 家族通用身份映射 | **同 GUR-066**：187 distinct index 全量映射到已注册 handler（T20-18），无需后缀推断。本步补全 operator 配对层后，helper/operator dispatch 一般问题在**仓库静态范围内闭合**。 | 同上；仓外内容不在范围。 |

**配对层全闭清单**：
- 105/105 声明→handler 配对：证据等级明确（无"未验证"）。
- 5 个原未验证者：本体语义全验（拆箱 + 运算指令 + 返回值写回），判定成立（ND-326 减 / ND-327 Float×Color / ND-328 加 / ND-329 Color×Float / ND-139 顺时针）。
- ClockwiseFrom 分发路径：名字解析（GCoreUObjectNatives 名字表）坐实。
- **仍须运行时**：实际派发结果、对象身份、`.usa` 字节、运行时 handler 调用频次。

### 4.2 与 T20-17 / T20-13 的边界

- **T20-17（NPC/AI 抽样）**：本步坐实的是 **operator dispatch 机制**（GNatives 索引表 + 名字表两条路径）。T20-17 的 AAIController/AController exec 方法（`execWaitToSeeEnemy` 等）是**普通 native function**（非 operator），走同一 `UFunction::Bind` 但 index≠0 的索引路径；其**方法语义**（AI 行为）本步未涉及。本步留下的前置：operator dispatch 机制已明，T20-17 可直接复用 `UFunction::Bind` 分发结论，聚焦 AI 方法本体语义。
- **T20-13（ClientTravel/URL）**：本步坐实的 `execClientTravel`（`0x0827e5c0`）注册（T20-11 已记 register_noop index=-1）与 operator 的 `GRegisterNative(-1)` noop 是**同一机制**（名字分发）。T20-13 的 ClientTravel URL 构造/传播、PlayerController 销毁本步未涉及。本步留下的前置：`execClientTravel` 无 index → 名字分发（与 ClockwiseFrom 同路径），T20-13 可据此推断其分发，聚焦 URL 构造与 PC 生命周期。
- **本步不留的前置**：operator 配对层已全闭，T20-17/T20-13 无需重做配对，直接复用本步 `UFunction::Bind` 分发结论与 GNatives/GCoreUObjectNatives 表结构。

---

## 5. 验收核对清单

| 核对项 | 预期 | 实际 | 状态 |
|---|---|---|---|
| CSV 数据行 | 105 | 105（operator_pairing 105） | ✅ |
| CSV 列数/表头/BOM | 8/固定/无 | 全表 8 列、无 BOM | ✅ |
| 地址正则/唯一/重复/无地址 | 8 位小写 hex | 105 有地址 / 105 唯一 / 0 重复 / 0 无地址 | ✅ |
| 无占位符 | 无 | 全表无 `??`/`TODO`/`TBD` | ✅ |
| 分项和=总数 | 是 | 105 = 105 | ✅ |
| 5 个未验证配对 | 逐 handler 坐实 | §1.2（本体语义全验，判定成立） | ✅ |
| 配对判定不凭命名 | 落到本体语义 | §1.2（拆箱+运算指令+写回，逐条指令地址） | ✅ |
| ClockwiseFrom 分发 | 静态证据或断链 | §1.3（名字路径坐实：Bind index==0 → GetDllExport → FindCoreUObjectNative → GCoreUObjectNatives 0x8559500） | ✅ |
| 105 复核口径 | 全量/抽样写明 | §2.1（104 index 交叉 + 105 结构全验 + 6 语义抽验 + 5 全验；94 仅结构） | ✅ |
| 不一致/存疑 | 逐条列 | 0 条 | ✅ |
| 脚本使用点统计 | 5 个计数+代表 | §2.3（552×3、550/551/549×0、ClockwiseFrom×1） | ✅ |
| 附带修正真改 | diff 含被改文件 | §3（T20-10 报告跳转交代 + var travel 口径 + 18 CSV 实查 + GUR-061 降级） | ✅ |
| var travel 分项和=总数 | 是 | 213 = 213（口径 A） | ✅ |
| GUR-066/086 更新 | 逐条清单 | §4.1（配对层全闭；运行时边界列明） | ✅ |
| T20-17/13 边界 | 指出前置 | §4.2 | ✅ |
| 运行时未写成已验证 | 是 | 派发结果/对象身份/`.usa` 均标未验证 | ✅ |
| 仅 `native/` 改动 | 是 | 仅 `native/` | ✅ |

---

## 6. 运行时边界（必须写明，不得省略）

1. **运行时实际派发结果未验证**：本步坐实的是静态分发机制（GNatives 索引表 + GCoreUObjectNatives 名字表两条路径），**未验证**运行时哪些 handler 被实际调用、调用频次、对象身份。
2. **`.usa` 中 UFunction 的实际绑定未验证**：ClockwiseFrom 的名字路径要求 `.usa` 中该 UFunction 的 Func index 为 0；4 个 color operator 要求 Func index 为 549–552。这些 index 存于 `.usa` 包数据，**未读/写/删 `.usa`**，故未验证。
3. **Color 运算的运行时数值未验证**：加/减无饱和（溢出回绕）、乘有 FPU 舍入（`fistp`），运行时实际颜色值未验证。
4. **脚本使用点为静态实扫**：`rebuild/` 树 `.uc` 源码 grep，**未验证**反编译产出（`decompiled_functions/`）或运行时经 helper token 对 color operator 的调用。
5. 不修改任何封存证据或源码；本轮改动仅 `native/`。

---

## 7. 结论

1. **5 个未验证配对全部坐实（本体语义全验）**：ND-326 减（A-B，R/G/B 逐字节，alpha 保留）、ND-327 Float×Color、ND-328 加（A+B）、ND-329 Color×Float、ND-139 顺时针（16-bit 环绕）。判定均**成立**，与脚本声明一致。
2. **关键更正**：两个 Multiply handler 的 FPU 操作数栈顺序**相同**（先 fld float 后 fild byte），前版"顺序不同"说法错误，已以指令地址更正。
3. **105 全量复核**：104 index 注册交叉核验一致（0 不一致）+ 1 名字分发；105/105 本体结构验证；5 本体语义全验 + 6 语义抽验 + 94 仅结构。**0 未验证、0 存疑。**
4. **ClockwiseFrom 分发**：名字解析路径坐实（`UFunction::Bind` index==0 → `GetDllExport` → `FindCoreUObjectNative` → `GCoreUObjectNatives` 条目 `0x8559500`）。
5. **附带修正**：T20-10 ExportTravel→Browse 地址倒置系跨块跳转误读（顺序判定不变，补跳转交代）；var travel 更正为口径 A=213（分项和=总数）；18 CSV 6/7 项已落地、GUR-061 措辞本步降级。
6. **GUR-066/086**：配对层全闭（105/105 证据等级明确）；运行时派发结果/对象身份/`.usa` 仍须运行时。

---

**提交信息：** `Add T20-12 operator pairing: 5 unverified handlers semantically confirmed (4 Actor color ops + ClockwiseFrom), 105/105 full crosscheck with 0 mismatch, ClockwiseFrom name-dispatch path confirmed; native/20_NATIVE_OPERATOR_PAIRING.csv + native/NATIVE_OPERATOR_PAIRING_REPORT.md; fix T20-10 ExportTravel jump-path wording, var travel count to 213, GUR-061 wording downgrade`
**分支：** `rebuild/stp-ucc-trial`
**提交 SHA：** （见 `git log -1 --format=%H`，实际 HEAD 以该命令结果为准；amend 前后以 `git log -1` 为准）
