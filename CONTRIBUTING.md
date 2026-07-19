# 贡献指南 / Contributing Guide

感谢你帮助改进这个开源机械设计。为避免 CAD 二进制文件难以审查或装配引用被意外破坏，请遵循以下约定。

## 提交问题

Issue 请尽量包含：

- 涉及的完整相对路径；
- 使用的 SolidWorks 或其他 CAD 软件版本；
- 问题截图、错误信息或干涉位置；
- 期望行为，以及是否已经在实体样机上验证。

安全相关问题（例如夹伤、结构失效或限位缺失）请在标题中明确标注 `[Safety]`。

## 修改 CAD

1. 安装 Git LFS，确认 `git lfs pull` 已下载所有源文件。
2. 从新分支开始工作，不要批量重命名或移动现有 CAD 文件。
3. 在 SolidWorks 中执行完整重建、干涉检查和引用检查。
4. 若修改会影响非 SolidWorks 用户，请同步更新 STEP/STL 或工程图。
5. 在 Pull Request 中说明修改日期、CAD 软件版本、受影响的装配体、制造影响和验证方式。
6. 对修改后的 Covered Source 保留原有通知，并按 CERN-OHL-P-2.0 第 3.3 节添加修改说明。

## Git 提交建议

- 一个提交只处理一个清晰的结构改动。
- 不要提交 `.bak`、自动恢复文件、锁文件或与设计无关的临时导出。
- 大文件应继续由 `.gitattributes` 中配置的 Git LFS 管理。
- 示例提交信息：`Improve gripper linkage clearance`、`修正压缩板限位干涉`。

## Pull Request 检查清单

- [ ] 装配体能够完整重建，引用没有意外丢失。
- [ ] 已检查静态干涉和必要的运动行程。
- [ ] 已说明 SolidWorks 版本和验证方法。
- [ ] 已更新受影响的 STEP/STL/图纸或解释未更新原因。
- [ ] 已加入清晰的修改通知和日期。

## English summary

Use Git LFS, work on a dedicated branch, preserve the current file layout, and include the exact affected paths and CAD version in every pull request. Rebuild assemblies, check references and interference, update neutral exports when appropriate, and add the modification notice required by CERN-OHL-P-2.0 section 3.3.
