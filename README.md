# 智能垃圾桶机械结构（SolidWorks）

[English](README_EN.md) · [CAD 文件指南](docs/CAD_GUIDE.md) · [许可证](LICENSE)

![License: CERN-OHL-P-2.0](https://img.shields.io/badge/license-CERN--OHL--P--2.0-blue.svg)
![CAD: SolidWorks](https://img.shields.io/badge/CAD-SolidWorks-red.svg)
![Git LFS](https://img.shields.io/badge/storage-Git%20LFS-informational.svg)

这是一个采用 **SolidWorks 自上而下设计方法**完成的智能垃圾桶机械结构项目。仓库包含可编辑的零件、子装配体、总装配体、工程图，以及便于跨 CAD 软件查看的 STEP/STL 文件。项目已经制作出实体样机；照片展示了铝型材框架、二维运动机构、舵机挡板/分拣结构、压缩相关结构和 3D 打印零件的装配状态。

<p align="center">
  <img src="docs/images/prototype-front.jpg" alt="智能垃圾桶实体样机正面" width="48%">
  <img src="docs/images/prototype-detail.jpg" alt="智能垃圾桶实体样机细节" width="48%">
</p>

> 本仓库当前开源的是机械结构与 CAD 资料，不包含完整的视觉识别算法、控制程序、电气原理图或可直接采购的最终 BOM。请根据自己的控制方案和供应链完成电控与选型核对。

## 设计特点

- 自上而下参数化设计，围绕总装配体组织零件与子系统。
- 2020 铝型材框架，便于样机迭代和机构位置调整。
- 包含直线运动、同步带/光轴、舵机挡板、机械爪、转台、伸缩支架与压缩机构等设计资料。
- 同时提供 SolidWorks 源文件、STEP 中性格式、STL 打印文件和部分 DWG/PDF 工程图。
- 已完成实体样机制造与装配验证，仓库附有真实制作过程照片。

## 快速开始

本仓库使用 Git LFS 保存 CAD 二进制文件。请先安装 [Git LFS](https://git-lfs.com/)，然后执行：

```bash
git lfs install
git clone https://github.com/xzz2022hust-oss/smart-trash-bin-solidworks.git
cd smart-trash-bin-solidworks
git lfs pull
```

推荐入口：

1. 使用 SolidWorks 打开主装配体 [`垃圾桶设计/垃圾桶/垃圾桶.SLDASM`](垃圾桶设计/垃圾桶/垃圾桶.SLDASM)。
2. 如果没有兼容版本的 SolidWorks，使用 [`垃圾桶设计/垃圾桶/垃圾桶.STEP`](垃圾桶设计/垃圾桶/垃圾桶.STEP) 查看完整模型。
3. 需要 3D 打印时，从 [`垃圾桶设计/伸缩支架/stl`](垃圾桶设计/伸缩支架/stl) 获取现有 STL，并在切片前核对尺寸、方向、材料和公差。
4. 如果装配体提示零件引用丢失，在 SolidWorks 的“查找引用”中把搜索路径指向整个 `垃圾桶设计` 目录。不要随意移动或重命名 CAD 文件。

SolidWorks 文件版本未在仓库中强制限定。请使用能够打开源文件的相同或更高版本；遇到版本兼容问题时优先使用 STEP 文件。

## 仓库结构

| 路径 | 内容 |
| --- | --- |
| `垃圾桶设计/垃圾桶/` | 当前主装配体、主要零件与整机 STEP |
| `垃圾桶设计/框架/` | 铝型材框架与相关支架 |
| `垃圾桶设计/板件/`、`齿轮/` | 挡板、压缩板、齿轮与圆齿条等机构 |
| `垃圾桶设计/机械手*/`、`伸缩支架/`、`转台/` | 机械手、伸缩和转动子系统 |
| `垃圾桶设计/工程图dwg/`、`工程图sw格式/`、`pdf图纸/` | 部分二维工程图 |
| `垃圾桶设计/2新建文件夹/` | 早期整机设计与迭代文件，保留用于引用兼容和设计追溯 |
| `docs/images/` | 实体样机与制作过程照片 |

更详细的入口和文件选择说明见 [CAD 文件指南](docs/CAD_GUIDE.md)。

## 实物与制作过程

<p align="center">
  <img src="docs/images/prototype-frame.jpg" alt="铝型材框架装配" width="31%">
  <img src="docs/images/prototype-top.jpg" alt="样机顶部与电控安装" width="31%">
  <img src="docs/images/servo-mechanism.jpg" alt="舵机挡板机构" width="31%">
</p>

<p align="center">
  <img src="docs/images/slicer-preview.jpg" alt="3D 打印零件切片预览" width="70%">
</p>

## 制造与安全提示

- 这是一套研究/原型设计，制造前必须自行检查尺寸链、干涉、材料强度、公差和紧固方式。
- 运动机构、齿轮、同步带、机械爪与压缩机构存在夹伤风险。调试时应设置急停、限位和物理防护，并在断电状态下处理卡滞。
- 照片中的接线仅反映开发阶段状态，不应直接作为最终电气实施依据。
- STEP/STL 导出文件可能与最新参数化源文件存在细微差异；关键件加工前请回到 SolidWorks 源文件复核。

## 参与贡献

欢迎提交 Issue 讨论装配引用、尺寸冲突、可制造性和结构改进，也欢迎提交 Pull Request。修改 CAD 前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并尽量同时更新中性格式、预览图和变更说明。

## 许可证与第三方文件

本项目原创机械设计资料以 [CERN Open Hardware Licence Version 2 - Permissive](LICENSE)（`CERN-OHL-P-2.0`）发布。该许可证允许使用、研究、修改、制造和再分发，但仍需遵守许可证中的通知和免责声明要求。

仓库中部分电机、舵机、轴承、紧固件和其他标准件模型可能来自制造商、供应商或标准件库，不主张其原创权，也不通过本许可证授予超出原权利人条款的权利。详情见 [NOTICE.md](NOTICE.md)。

---

如果这个机械设计对你有帮助，欢迎 Star，并在改进后分享实物照片或装配经验。
