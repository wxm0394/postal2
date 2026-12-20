# POSTAL 2 重构试点第 13 步续 — Wise 解包工具 + wine32 + 档 A 编译（双卡点报告）

**日期：** 2026-12-16  
**实际工程根：** `/home/ou/Projects/postal_rebuilt`  
**基线 HEAD：** `b96e5a9689cee1772535df5085471fc55322b18b`（fork 分支 `rebuild/stp-ucc-trial`）  
**编译状态：** **未编译**。两处硬卡点：①公开源码 Wise 解包工具无法解析该 Wise 变体；②apt 无 wine32 包。均未越权下载不明二进制或添加第三方源。

---

## 0. 铁律遵守

- Wise 解包工具只从公开源码仓库的官方 Release 下载（URL/版本/校验和见 §1），未下不明二进制。
- 未安装其它新工具；未加第三方 apt 源；未改 `rebuild/`、`game/`、`ref/`、sealed 包；未运行游戏/UCC。
- 隔离目录规划 `/tmp/opencode/rebuild_compile3/`（因未解出 UCC.exe 未实际建）。

---

## 1. 步骤 1：Wise 解包工具（已下载验活，解包失败）

### 1.1 工具来源、版本与校验

| 项目 | 实测 |
|---|---|
| 仓库 | `https://github.com/mnadareski/WiseUnpacker`（C# 开源实现，基于 HWUN/E_WISE；README 明示源码） |
| 版本 | Release `3.1.0`（2026-11-11，`https://github.com/mnadareski/WiseUnpacker/releases/tag/3.1.0`） |
| 下载 URL | `https://github.com/mnadareski/WiseUnpacker/releases/download/3.1.0/WiseUnpacker_3.1.0_net11.0_linux-x64_release.zip`（官方 Release asset，自包含 linux-x64） |
| 大小 | **39,110,932 bytes** |
| 发布方 digest | `sha256:d14fc513691b9817a4dccaf1ac30c422fbb82fa8df194bbb116e75492f401c04` |
| 本地 `sha256sum` | `d14fc513691b9817a4dccaf1ac30c422fbb82fa8df194bbb116e75492f401c04`（**匹配**） |
| 解压产物 | 单个自包含可执行 `WiseUnpacker`（无需系统 dotnet）；`WiseUnpacker --help` 验活通过 |

### 1.2 解包尝试（全部失败，原始输出）

目标：`/tmp/opencode/stp_dl/Postal2STP-FreeMP.exe`（626,977,212 bytes，SHA1/CRC32 已匹配 archive.org）。

格式核查：PE32；overlay 起点 69632（0x11000）即 `ESIV`（倒序 WISE）标记；字符串含 `vise32ex.dll`（Wise 的 DLL）、`UCC.exe`、`Core.dll`、`Editor.dll`；确定是 Wise 安装器（vise32 变体）。

| 工具版本 | 命令 | 原始输出 | 结果 |
|---|---|---|---|
| 3.1.0 | `WiseUnpacker -d -x -o=/tmp/opencode/stp_extracted <exe>` | `Checking possible path: ...`<br>`Could not parse a Wise section header`<br>`Failed to extract ...` | 失败，提取 0 文件 |
| rolling（WIP，仅作额外验证，sha 未记） | 同上 | `Could not parse a Wise section header` | 失败 |
| 2.1.0（旧版，基于不同库实现） | 同上 | `File ... was found and opened`<br>`Could not parse a Wise section header` | 失败 |
| `-i`（info 模式） | `WiseUnpacker -i -o=<dir> <exe>` | 仅打印 "Attempting to print info..."，无 overlay 信息 | 未获得可用信息 |

仓库 issue 列表含 #9/#8（.WISE SFX/header 支持）表明该工具对 Wise 各变体支持仍在演进；本安装器的 `ESIV`+`vise32ex.dll` 头部布局不被任一已试版本识别。

**结论：** 未解出 `UCC.exe`/`Core.dll`/`Editor.dll` 等文件，提取文件总数 0；无 UCC 大小/日期/版本信息可报。按任务书"解包失败"卡点，未换其它不明工具（e_wise 仅有 Pascal 源码、无可用二进制；REWise 为 Codeberg 库需 dotnet 编译，均不属本步已批准范围）。

---

## 2. 步骤 2：wine32（apt 原始输出，已查，无可用包）

```text
$ apt-cache policy wine32 wine32:i386
wine32:
  已安装：(无)
  候选： (无)
  版本列表：

$ dpkg --print-foreign-architectures
i386

$ wine --version
it looks like wine32 is missing, you should install it.
as root, please execute "apt-get install wine32:i386"
wine-10.0 (Debian 10.0~repack-6)
```

i386 架构已启用；apt 仍无 `wine32`/`wine32:i386` 候选（第 13 步已实测安装失败）。按任务书「apt 确实无 wine32 包：报告原始输出停下，不加第三方源」——**已停下**。UCC.exe 为 32 位，即便解出也无法在此 Wine 上运行。

---

## 3. 步骤 3：档 A 编译（未执行）

| 项 | 状态 |
|---|---|
| 隔离 `/tmp/opencode/rebuild_compile3/` | 未建（无 UCC.exe/DLL 可放） |
| EditPackages 只列 Postal2Game / 删 Postal2Game.u | 未执行 |
| `wine ucc make` | 未执行（无 UCC.exe、无 wine32） |
| 退出码 / 产出 `.u` / 三类报错计数 | 无（无编译日志） |
| ②类真源码问题清单 | **空**（未进入编译阶段） |
| usagi 核类数 136 | 未执行（无产出） |

---

## 4. 边界与交付

- 本报告 `rebuild/UCC_STP_TRIAL3_REPORT.md`；无编译日志与适配明细（未进入编译）。
- WiseUnpacker 下载件在 `/tmp/opencode/wise_tool/`（工具缓存，不提交）；STP exe 仍在 `/tmp/opencode/stp_dl/`。
- **STP UCC 为 1407 时代，兼容结论只覆盖未来实测范围；产出 `.u` 可加载性未验证、不进游戏。** 编译状态：**未编译**。
- 继续所需（用户决定）：能提供可解析该 Wise vise32 变体的解包工具/源码，以及含 wine32 的 Wine 安装方式。
