# 嘉立创 EDA 硬件设计 Skill

给 Codex 等 AI 助手使用的画板与审图流程。适合从零设计原理图和 PCB，也适合整理已有图纸、局部改版、检查 BOM 和准备打样。

**只想先试一下？** 安装 Skill，打开你的工程，然后让 AI 做一次只读检查。 [快速开始](#快速开始) · [Skill 入口](SKILL.md) · [常见问题](#常见问题)

## 它能帮你做什么

| 你想做的事 | AI 会重点检查或交付 |
| --- | --- |
| 从一个想法开始画板 | 先整理需求、电源树、接口表和待确认项，再选型和画图。 |
| 原理图太乱，想整理得好读 | 按功能重排图纸，并逐脚核对改动前后的网络、位号、封装和不贴装属性。 |
| PCB 想局部改版 | 核对板框、安装孔和器件位置，调整指定区域，再检查走线、覆铜、剩余飞线和 DRC。 |
| 打样前想做一次复核 | 对照对应版本的工程、Gerber、钻孔、BOM 和贴片坐标，检查板框、装配面、极性和不贴装器件。 |
| 已拿到样板，准备上电 | 制定测试顺序、测量点和通过标准，记录实测结果，便于后续改版。 |

**Skill 是给 AI 的工作说明，MCP 是 AI 与编辑器通信的工具。** 安装 Skill 后可先让 AI 整理需求或评审你提供的 PDF、网表及导出文件。需要 AI 直接读取或修改打开的 EDA 工程时，再配置 MCP 或使用已安装的官方 CLI。

## 快速开始

以下步骤适用于 Windows 上的 Codex 和嘉立创 EDA 专业版桌面客户端。

### 1. 安装 Skill

打开你打算使用 Skill 的项目目录，再在 PowerShell 运行下方命令。

```powershell
git clone https://github.com/jzl-maker/lceda-board-design.git .agents/skills/lceda-board-design
```

也可以从 GitHub 下载 ZIP，把解压出来的内容放进项目的 `.agents/skills/lceda-board-design/`。确认 `SKILL.md` 和 `references/` 位于同一级。然后打开该项目的 Codex 会话，输入 `$lceda-board-design` 选用 Skill。如果当前会话里没有出现，重新打开工作区或新建会话。 [Codex Skills 文档](https://developers.openai.com/codex/skills)

### 2. 连接嘉立创 EDA

如果 Codex 已配置可用的 `lceda` MCP，可以直接进入下一步。首次配置时，用支持内置 MCP 的专业版桌面客户端，把示例路径换成自己电脑上的实际安装位置。

```powershell
$edaExe = 'C:\Program Files\lceda-pro\lceda-pro.exe'
Test-Path -LiteralPath $edaExe
& $edaExe --mcp --help
codex mcp add lceda -- $edaExe --mcp stdio
codex mcp get lceda
```

先确认路径检查返回 `True`，帮助中有 `--mcp stdio`，再添加配置。随后打开 EDA 和目标工程。可让 AI 通过 `doctor` 确认连接，通过 `session.list` 找到正确的窗口，再只读查询工程名和 EDA 版本。浏览器版专业版可以参考官方 Run API Gateway V2。 [嘉立创官方 CLI 与 MCP 指南](https://prodocs.lceda.cn/cn/api/guide/cli.html) · [Run API Gateway V2](https://github.com/easyeda/eext-run-api-gateway)

### 3. 给 AI 一个具体任务

**第一次使用，先检查现有工程**

> 用 $lceda-board-design 通过 lceda MCP 找到我打开的工程。只读核对工程名、原理图和 PCB 页、未连接项及已有的规则检查结果。按位号或网络列出发现。

**整理已有原理图**

> 用 $lceda-board-design 整理主控和电源部分，保持电气连接、位号、封装和装配属性。请在副本上操作，交付改前改后的预览及逐脚网表比对结果。

**从零设计新板**

> 用 $lceda-board-design 设计这块板。我会提供供电、负载、外部接口和尺寸要求。先给出电源树、引脚分配和待确认项，再画原理图和 PCB。交付时附上 DRC、网表比对和样板测试计划。

## 文件说明

| 文件 | 什么时候看 |
| --- | --- |
| [SKILL.md](SKILL.md) | 项目入口，按任务选择需要执行的设计和验收步骤。 |
| [需求、电路和原理图](references/circuit.md) | 明确需求、选型、对照数据手册、核对符号与封装以及检查原理图时。 |
| [PCB 布局和布线](references/pcb.md) | 确定板框、工艺、布局、关键回路、走线和覆铜时。 |
| [验证、制造和样板测试](references/verification.md) | 跑规则检查、比对网表、导出制造资料和准备上电时。 |
| [嘉立创操作与资料来源](references/lceda.md) | 确认 MCP 或 CLI 用法、检查保存和重开状态，或查找官方资料时。 |

复制给其他支持 `SKILL.md` 的 AI 客户端时，把整个目录放进该客户端识别的 Skill 目录，并为它单独配置能访问目标 EDA 的连接。

## 常见问题

### 为什么能看到 Skill，AI 却连不上 EDA？

先启动桌面版 EDA 并打开目标工程，再确认 `lceda` MCP 已启用。`doctor` 返回 `connected: false` 时，优先检查编辑器是否运行、版本是否支持内置 MCP、以及 AI 客户端是否运行在能启动该程序的本机环境。

### 能直接改我的旧板吗？

可以。先告诉 AI 要改的区域和需要保留的约束。对于已有走线的板，建议先在副本中修改，再用逐脚网表、原生 DRC 和图面预览核对结果。

### DRC 通过后就能量产了吗？

DRC 检查的是已配置的设计规则。电路功能、带载、温升、外壳装配和制造工艺，还要分别以审查或实测结果为依据。Skill 会把已完成的核查和待验证项记录在交付说明里。
