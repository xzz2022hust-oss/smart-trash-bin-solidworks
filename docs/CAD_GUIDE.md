# CAD 文件指南 / CAD File Guide

## 先从哪里开始

| 目的 | 推荐文件或目录 |
| --- | --- |
| 编辑完整装配 | `垃圾桶设计/垃圾桶/垃圾桶.SLDASM` |
| 跨软件查看整机 | `垃圾桶设计/垃圾桶/垃圾桶.STEP` |
| 查看铝型材框架 | `垃圾桶设计/框架/框架.SLDASM` |
| 查看机械爪 | `垃圾桶设计/机械手2/夹爪.SLDASM` |
| 查看伸缩机构 | `垃圾桶设计/伸缩支架/伸缩支架.SLDASM`、`伸缩支架2.SLDASM` |
| 获取已有打印文件 | `垃圾桶设计/伸缩支架/stl/` |
| 查看二维图纸 | `垃圾桶设计/工程图dwg/`、`工程图sw格式/`、`pdf图纸/` |

`垃圾桶设计/2新建文件夹/` 包含较早的设计迭代和重复的外购件模型。它被保留是为了避免打断旧装配引用并帮助追溯设计过程，但新用户通常应从 `垃圾桶设计/垃圾桶/垃圾桶.SLDASM` 开始。

## 克隆与 LFS

所有 SolidWorks、STEP、STL 和 DWG 文件由 Git LFS 管理。如果下载到的 CAD 文件只有几百字节并包含 `version https://git-lfs.github.com/spec/v1`，说明得到的是 LFS 指针而不是模型本体。执行：

```bash
git lfs install
git lfs pull
```

不要使用 GitHub 网页上的“Download ZIP”作为首选获取方式；对于 LFS 仓库，完整克隆更可靠。

## SolidWorks 装配引用

仓库保留原始目录和中文文件名，以最大限度维持装配引用。若打开主装配体时出现缺失零件：

1. 确认 `git lfs pull` 已完成。
2. 在 SolidWorks 中打开“查找引用/编辑引用文件位置”。
3. 将搜索范围设置到仓库根目录下的整个 `垃圾桶设计` 文件夹。
4. 定位成功后保存装配体；提交修改时说明引用路径是否发生变化。

部分早期文件名可能因历史编码显示为乱码。重命名这些文件可能导致装配引用失效，因此未在首次开源整理中批量改名。

## 修改与导出建议

- 修改前创建独立分支，并记录所使用的 SolidWorks 版本。
- 优先修改原生 `.SLDPRT` / `.SLDASM`，再更新对应 STEP/STL/DWG/PDF。
- 变更顶层布局或骨架关系时，执行一次完整重建并检查所有子装配体。
- 导出 STL 时记录单位、网格精度和打印方向；不要默认所有现有 STL 都是最终生产版本。
- 提交前使用干涉检查，并核对运动行程、限位位置和线缆空间。

## English summary

Start with `垃圾桶设计/垃圾桶/垃圾桶.SLDASM` for native editing or `垃圾桶设计/垃圾桶/垃圾桶.STEP` for neutral viewing. Run `git lfs pull` before opening CAD files. The original directory layout and Chinese filenames are intentionally preserved to protect SolidWorks references. If references are missing, search the complete `垃圾桶设计` tree. The `2新建文件夹` directory is an earlier design iteration retained for compatibility and history.
