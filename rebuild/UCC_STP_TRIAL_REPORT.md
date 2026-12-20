# POSTAL 2 STP UCC 编译试验报告（第 12 步）— 卡点：无 Wine / 无 Wise 解包器，未进入编译

**日期：** 2026-12-16  
**实际工程根：** `/home/ou/Projects/postal_rebuilt`  
**基线 HEAD：** `1f2746a3c45a7fcca5fd093d1036cdb25091a463`  
**编译状态：** **未编译**（未运行任何 UCC/游戏；本步止于取件与解包可行性核验）。  
**边界声明：** STP UCC 属 1407 时代；即使后续能编译，兼容结论也只覆盖实测范围，产出 `.u` 能否被 POSTAL 2 v5100 本体加载**未验证、不进游戏测试**。

---

## 0. 铁律遵守情况

- 只下载了任务书指定的唯一条目 `https://archive.org/details/Postal2STP-FreeMP` 的 `Postal2STP-FreeMP.exe`，未下载任何其它文件或工具、未 apt 安装系统包。
- 未运行安装程序、未运行游戏、未运行 UCC；未改 `rebuild/`、`game/`、`ref/`、sealed 包；未建/改隔离编译树（因无法解包）。
- Wine 未安装 → 按铁律「先报告，不自行 apt 安装，等用户批准」，已停下。

---

## 1. 取件与校验（已完成）

| 项目 | 实测 |
|---|---|
| 页面 | `https://archive.org/details/Postal2STP-FreeMP`（标题 `POSTAL 2: Share The Pain (Free Multiplayer Version)`，发布 2008-05-20） |
| 下载 URL | `https://archive.org/download/Postal2STP-FreeMP/Postal2STP-FreeMP.exe` |
| 文件名 / 大小 | `Postal2STP-FreeMP.exe` / **626,977,212 bytes**（≈597.9 MiB） |
| archive.org 元数据 SHA1 | `87ea8cf470e4b14513c7e84b5433bc528cfdb71a` |
| 本地 `sha1sum` | `87ea8cf470e4b14513c7e84b5433bc528cfdb71a`（**匹配**） |
| archive.org 元数据 CRC32 | `8a1cfba0` |
| 本地 `zlib.crc32` | `8a1cfba0`（**匹配**） |
| 落盘位置 | `/tmp/opencode/stp_dl/Postal2STP-FreeMP.exe`（工具缓存，不提交仓库） |

archive.org 元数据无 SHA-256 字段，故以页面提供的 SHA1 与 CRC32 校验，二者均一致。

---

## 2. 解包可行性核验（已完成，卡住）

### 2.1 文件类型

```text
$ file Postal2STP-FreeMP.exe
PE32 executable (GUI) Intel 80386, for MS Windows, 5 sections

$ strings -n 8 Postal2STP-FreeMP.exe | grep -i ...
Typical Setup
Compact Setup
Silent Setup
Core.dll
Editor.dll
UCC.exe
```

- 这是 **Wise Installation System** 安装器（"Typical/Compact/Silent Setup" 是 Wise 的标志；exe 内字符串确认含 `UCC.exe`、`Core.dll`、`Editor.dll`）。
- PE 节：`.text`、`.rdata`、`.data`、`.data1`、`.rsrc`；文件尾含倒序 `WISE`（`ESIV`）标记，是 Wise 归档尾结构。

### 2.2 现有工具均无法解包（逐项实测）

| 工具 | 实测 | 结果 |
|---|---|---|
| `7z`（p7zip 16.02） | `7z i` 格式表无 Wise；`7z l Postal2STP-FreeMP.exe` → `ERROR: Can not open the file as archive`；`7z l -tcab/-tCompound/-tlzma` 均失败 | 不支持 Wise |
| `unrar`（6.21） | `Postal2STP-FreeMP.exe is not RAR archive` | 不支持 |
| `innoextract` / `unar` / `wiseunpacker` | `which` 均无 | 未安装 |
| 手工枚举内嵌归档 | 全文件扫描 `MSCF`(CAB)/`PK\x03\x04`(ZIP)/OLE(`\xd0\xcf\x11\xe0`) 签名：均 0 命中 | 无通用可抽流 |
| Python | `pefile` 可用；无 Wise 解包库 | 无法解包 |

### 2.3 结论（卡点）

1. **Wine 未安装**（`which wine wine64` 无输出），铁律要求先报告、不得自行 apt 安装。
2. 该 exe 为 Wise 安装器，环境现有 `7z`/`unrar` 均无法解包，也无 innoextract/unar/Wise 解包器。
3. 铁律「只许下载这一个条目」→ 不能另下 Wise 解包工具；即便解出 `UCC.exe`，运行它仍需 Wine。

因此**步骤 1（UCC 验活）与步骤 2（档 A 编译）均无法开始**：没有得到 `UCC.exe`/`Core.dll`/`Editor.dll` 实体，也没有 Wine 运行它们。

---

## 3. 档 A / 档 B 结果

| 档 | 状态 |
|---|---|
| 档 A（mod 式：v5100 原版 .u + STP UCC，只列 Postal2Game） | **未执行**（无 UCC.exe、无 Wine） |
| 档 B（闭包全量重编） | **未执行**（档 A 未进编译，按任务书不扩） |

三类报错计数：0（未产生任何编译日志）；②类真源码问题清单：**空**（未进入编译阶段）。无每轮日志与适配明细（无编译可记录）。

---

## 4. 下一步所需批准（不自行执行）

需在以下两项取得用户批准/提供后继续：
1. **安装 Wine**（用户级/系统级由用户决定；铁律禁止我自行 apt）；
2. **获取 Wise 解包能力**：或批准安装 `innoextract` 之外的 Wise 解包器/工具，或由用户提供已解出的 `UCC.exe`+`Core.dll`+`Editor.dll` 等文件（仍只允许来自本 exe 的内容）。

得到批准后再按任务书建 `/tmp/opencode/rebuild_compile3/`、逐条记录适配并跑档 A。

---

## 5. 交付与边界

- 本报告 `rebuild/UCC_STP_TRIAL_REPORT.md`（无编译日志/适配明细，因未进入编译）。
- 下载件与校验记录只存在于 `/tmp/opencode/stp_dl/`（工具缓存，不提交）。
- **产出 `.u` 可加载性未验证**：本步无产出；STP UCC 为 1407 时代工具，与 v5100 的兼容结论只覆盖未来实测范围，不进游戏加载测试。**编译状态：未编译**。
