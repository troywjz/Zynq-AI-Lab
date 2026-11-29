# 第 0 篇：开始前的准备

本篇先回答三个问题：需要哪些硬件、电脑上需要哪些软件、准备到什么程度可以开始第一次实验。

项目最终要让 EBAZ4205 识别手写数字图片。板上的 PS 是 ARM 处理器，负责控制和传送数据；PL 是可配置成计算电路的逻辑区域，负责神经网络的主要计算。当前处于准备阶段，先完成下面的清单。

## 一、首轮需要准备的硬件

| 物品 | 准备要点 |
| --- | --- |
| EBAZ4205 板卡，1 块 | 核对主芯片型号 XC7Z010，记录接口及改装情况。 |
| 直流稳压电源，1 个 | 给板卡供电。先核对供电入口、电压和正负极，再确定电源规格与插头；首次上电时再检查电流。 |
| JTAG 下载器，1 个 | 用于把 FPGA 配置和 ARM 调试程序加载到板卡。推荐 Digilent JTAG-HS3（410-299），接口为 2×7、2.0 mm，需配套 USB 数据线及板端转接线。 [产品页](https://digilent.com/shop/jtag-hs3-programming-cable/) |
| 3.3 V TTL USB 串口适配器，1 个 | 用于在电脑上查看启动日志和程序输出。选购时查看“信号电平 3.3 V”，接线时再核对板端电平；传统 RS-232 电平的串口线须另配电平转换器。 |
| 数据线、转接线、排针 | 按电脑和板卡接口配齐。JTAG 下载器与串口适配器各有一条通信连接，USB 线需支持数据传输；板端排针间距按实物核对。 |
| 万用表 | 用于后续断电检查与电压测量。 |

JTAG 下载器负责加载和调试，USB 串口负责查看文字输出，两者在首轮实验中分别使用。下载器的目标参考电压用于匹配通信电平，板卡另用核对后的电源供电。

### 板卡上先核对这四处

EBAZ4205 常见板卡存在未装焊的接口，按实物检查：

| 位置 | 查看什么 | 对准备工作的影响 |
| --- | --- | --- |
| J7 串口 | 是否已装排针 | 决定串口线如何连接 |
| J8 JTAG | 是否已装排针、间距和方向 | 决定下载器需要什么转接线 |
| U7 microSD 卡座 | 是否已装卡座 | 决定后续能否直接插卡 |
| 背面 D24 | 是否已装二极管 | 影响供电路径；D24 空缺的板卡暂缓使用 J3/J4/J5 供电入口 |

这些位置参考 [EBAZ4205 板卡资料](https://github.com/xjtuecho/EBAZ4205)。具体电源接法按板卡版本和实物测量核对，接线、焊接及首次上电流程在后续教程中展开。

### 后续再准备

- microSD 卡、卡座和读卡器：后续用于脱离下载器启动或保存文件。首轮优先通过 JTAG 加载，卡座焊接及启动配置留到后续。
- 网线：确定使用以太网通信后再准备。

## 二、电脑软件

电脑先准备以下条件：

- **64 位 Windows 电脑及可用 USB 接口**。记录 Windows 的更新版本，再与 AMD 的操作系统支持表核对。
- **32 GB 内存作为准备目标**。AMD 2026.1 的嵌入式/HLS 开发要求列出 32 GB 内存，实际运行占用会随工程变化。
- **SSD 可用空间**。完整 Vitis 安装参考约 200 GB，下载文件及构建产物另留余量；选择部分组件时，以安装器给出的空间估算为准。
- **可下载软件的网络和 AMD 账号**。账号用于下载工具、申请所需许可证；账号资料和许可证文件保存在本地。

内存与安装空间依据 [AMD 2026.1 系统要求](https://docs.amd.com/r/2026.1-English/ug1742-vitis-release-notes/Installation-Requirements?contentId=QUhd1kB67Wz8c4DTcbHv4A)。

| 软件 | 用途 |
| --- | --- |
| [Git](https://git-scm.com/downloads/win) | 管理源代码和记录修改。 |
| Python 3.12 与 [uv](https://docs.astral.sh/uv/getting-started/installation/) | 准备 Python 环境并管理依赖，Python 版本可由 uv 管理。 |
| Tera Term | 串口终端，之后用于查看板卡输出。 [官方下载](https://github.com/TeraTermProject/teraterm/releases) |
| Vivado Design Suite | 搭建 FPGA 系统，将逻辑设计转换为可以加载到板卡的配置文件。 |
| Vitis HLS | 用 C/C++ 描述计算，生成后续用于 FPGA 的电路描述。 [AMD 介绍](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vitis/vitis-hls.html) |
| Vitis Embedded Development | 编译、调试运行在 Zynq ARM 处理器上的程序。 [AMD 安装器说明](https://www.amd.com/en/support/adaptive-socs-and-fpgas/installer-info-general.html) |

先检查 Git、Python 与 uv，已有的软件继续使用；项目计划用独立的 Python 3.12 环境管理训练依赖，再准备 Tera Term。

Vivado、Vitis HLS、Vitis Embedded Development 选择同一发布号，2026.1 作为 Windows 环境的候选。先按 [AMD 支持表](https://www.amd.com/en/support/adaptive-socs-and-fpgas/installer-info-general.html) 核对系统，再从 [AMD 2026.1 下载页](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2026-1.html) 准备相应组件，进行安装及最小工程检查，通过后固定版本。2026.1 的免费 BASIC 许可证需要申请和年度续期，相关步骤随安装教程补充。 [许可证说明](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vivado/vivado-licensing-options.html)

hls4ml 与 PYNQ 留待基础流程完成后比较，当前不安装。安装前先检查电脑系统版本、可用磁盘空间、网络下载条件，并确认器件支持和许可证要求。

## 三、准备顺序

```mermaid
flowchart TD
  A[清点板卡与配件] --> B[核对板卡型号和接口]
  B --> C[检查电脑系统与磁盘空间]
  C --> D[准备 Git、Python 与 uv]
  D --> E[安装 Tera Term]
  E --> F[选择同一发布组的 AMD 工具]
  F --> G[检查软件工具并记录版本]
  G --> H[下一步：接线与首次启动]
```

1. **清点实物**：记录板卡版本，核对 JTAG、串口、电源入口和排针状态，再按接口选数据线与转接件。
2. **检查电脑**：查看操作系统版本、可用空间和 USB 接口；根据 AMD 支持表确定工具候选。
3. **准备基础软件**：检查 Git、Python 与 uv，准备 Tera Term；已有工具通过检查即可继续使用。
4. **准备 FPGA 工具**：安装同一发布组的 Vivado、Vitis HLS 和 Vitis Embedded Development；用最小工程检查工具可运行后，记录并固定版本。
5. **规划首次上电**：后续依据板卡版本资料核实供电入口、极性、电压以及 D24 对供电路径的影响，再制定检查流程。

## 四、电脑检查命令

在 PowerShell 中运行以下只读命令，检查工具能否从当前终端启动：

```powershell
git --version
python --version
uv --version
```

每条命令应显示版本号。`python --version` 显示当前默认 Python 的版本；项目的 Python 3.12 环境在训练阶段单独建立。若终端找不到命令，完成安装或 PATH（程序搜索路径）配置后，重新打开终端检查。

## 五、验收清单

### 进入首次接线教程前

- [ ] 已记录板卡型号/版本，清点接口、排针、电源和所需线材。
- [ ] 已核对 JTAG 下载器接口及转接需求，准备 3.3 V TTL 串口适配器。
- [ ] 已核实所选供电入口、极性、电源规格及所需连接线。
- [ ] Git、Python 与 uv 可在终端启动；已准备 Tera Term。
- [ ] 已查看 AMD 器件与操作系统支持资料，选定工具版本候选。

### 下一步验收

准备完成后，开展首次上电、JTAG 器件识别和串口输出检查。每项测试单独记录结果，再进入 FPGA 最小实验。工程当前状态见 [项目首页](../README.md)。

## 参考资料

- [Digilent JTAG-HS3 产品页](https://digilent.com/shop/jtag-hs3-programming-cable/) 与 [参考手册](https://digilent.com/reference/_media/jtag_hs3:jtag-hs3_rm.pdf)
- [EBAZ4205 板卡参考资料](https://github.com/xjtuecho/EBAZ4205)
- [AMD Vitis HLS 介绍](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/vitis/vitis-hls.html)
- [AMD 安装器及操作系统支持](https://www.amd.com/en/support/adaptive-socs-and-fpgas/installer-info-general.html)
