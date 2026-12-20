# POSTAL 2 STP UCC 编译试验（第 13 步）— 卡点：apt 仓库无 wine32，Wise 安装器无法运行

**日期：** 2026-12-16  
**实际工程根：** `/home/ou/Projects/postal_rebuilt`  
**基线 HEAD：** `3c61bd89d9acc946a0659093467f825545fd58b3`  
**编译状态：** **未编译**（安装器以 32 位 PE 在仅 64 位 Wine 下无法运行，未得到 UCC.exe，未进入编译）。  
**边界：** STP UCC 为 1407 时代；即使后续可编译，结论只覆盖实测范围，产出 `.u` 可加载性未验证、不进游戏。

---

## 0. 已完成：Wine 安装（用户已批准，apt）

用户 2026-12-16 明确批准「安装 Wine，并用它解包+编译」并提供 sudo 密码。

安装命令（实际执行）：

```bash
sudo apt-get update
sudo dpkg --add-architecture i386
sudo env DEBIAN_FRONTEND=noninteractive apt-get install -y wine wine32   # 失败：wine32 无候选，包被 libwine 取代
sudo env DEBIAN_FRONTEND=noninteractive apt-get install -y wine          # 成功
sudo env DEBIAN_FRONTEND=noninteractive apt-get install -y 'wine32:i386' # 失败：无法定位软件包
```

| 项目 | 实测 |
|---|---|
| `wine --version` 输出 | `it looks like wine32 is missing, you should install it. as root, please execute "apt-get install wine32:i386"` + `wine-10.0 (Debian 10.0~repack-6)` |
| 已安装包 | `wine` 10.0~repack-6、`wine64`、`libwine`（amd64），i386 架构已 `dpkg --add-architecture i386` |
| 仓库可用包 | `apt-cache search '^wine'`：仅 `wine`、`wine64`、`wine64-preloader`、`wine64-tools`、`wine-binfmt`、`winetricks`、`winexe`；**无 `wine32`/`wine32:i386`** |
| `/usr/lib/wine/` | 仅 `wine64`、`wineserver64` 等 64-bit loader；无 32-bit loader |

**结论：** 该 apt 源（Parrot/Debian echo）提供的 Wine 10.0 只有 64 位 loader；`wine32`/`wine32:i386` 无可用候选，安装器与 UCC.exe 都是 32 位 PE，无法运行。

---

## 1. 解包尝试（按任务书实际执行，原始报错）

### 1.1 隔离 Wine 前缀

```bash
WINEPREFIX=/tmp/opencode/wineprefix WINEARCH=win64 wineboot --init
```

输出（原始节选）：

```text
it looks like wine32 is missing, you should install it.
as root, please execute "apt-get install wine32:i386"
wine: created the configuration directory '/tmp/opencode/wineprefix'
...
wine: failed to open L"C:\\windows\\syswow64\\rundll32.exe": c0000135
```

`WINEARCH=win32` 也失败：`wine: WINEARCH is set to 'win32' but this is not supported in wow64 mode.`，未生成前缀。

### 1.2 静默安装 Wise 安装器

```bash
WINEPREFIX=/tmp/opencode/wineprefix wine /tmp/opencode/stp_dl/Postal2STP-FreeMP.exe /s /S /D=C:\\Postal2STP
# exit=1
```

原始日志（`wine_install.log` 全文关键部分）：

```text
it looks like wine32 is missing, you should install it.
as root, please execute "apt-get install wine32:i386"
0120:err:environ:init_peb starting L"Z:\\tmp\\opencode\\stp_dl\\Postal2STP-FreeMP.exe" in experimental wow64 mode
wine: failed to load L"\\??\\C:\\windows\\syswow64\\ntdll.dll" error c0000135
ShellExecuteEx ʧ...: 0024:err:start:fatal_error FormatMessage failed
```

按任务书「若静默安装失败：报告原始报错停下，不换其它解包工具」——**已停下**。

---

## 2. UCC 验活 / 档 A 编译

| 项 | 状态 |
|---|---|
| UCC.exe 定位 | 未获得（安装器未运行，前缀 drive_c 中无 UCC.exe） |
| UCC 版本/大小/日期 | 无法测得 |
| UCC 验活（Wine 跑无参/help） | 未执行 |
| 档 A（mod 式编译） | 未执行（无 UCC.exe、无 32 位 Wine） |
| 每轮编译日志 / 适配明细 | 无（未进入编译） |

三类报错计数：**0**（无编译日志）；②类真源码问题清单：**空**（未进入任何源码解析/编译阶段）。

---

## 3. 卡点与所需条件

- **卡点：** apt 源只有 wine64、无 wine32；32 位 Wise 安装器（及随后 32 位 UCC.exe）在 `wine: failed to load syswow64\ntdll.dll` 处无法启动。
- 未加第三方源、未下载其它工具（铁律"不装其它新工具"）；未改 `rebuild/`、`game/`、`ref/`、sealed 包。
- 需要继续的条件之一（用户决定）：提供含 wine32 的软件源/安装方式，或提供已解出的 `UCC.exe`+`Core.dll`+`Editor.dll` 等 32 位文件及可运行它们的 32 位 Wine。

---

## 4. 交付与边界

- 报告：`rebuild/UCC_STP_TRIAL2_REPORT.md`
- 下载件仍在 `/tmp/opencode/stp_dl/`，Wine 前缀在 `/tmp/opencode/wineprefix/`（均未提交仓库）。
- **产出 `.u` 可加载性未验证**：本步无产出；STP UCC 为 1407 时代，兼容结论只覆盖未来实测范围，不进游戏加载测试。**编译状态：未编译**。
