# v3.0.2

## 中文

### 修复

- **移除文件系统访问，审核不再出现 `Direct Filesystem Access` 警告。**
  - vault 内的图片（相对路径，或指向 vault 内的绝对路径 / `file:///`）改走 Vault API 读取，不再需要 Node 文件模块；
  - 网络图片继续走 `requestUrl`；
  - **行为变化**：指向 vault **之外**的本地路径不再自动复制进附件夹，会按原样插入链接（如需导入，请先把图片放进 vault）。
- **升级页说明改为显示本版本真正的更新内容。** 之前所有版本都显示同一句模板文字，因为发布正文写死在工作流里；现在改为读取 `docs/release-notes-<版本>.md`，以后的版本只要在 `docs/` 放一个同名说明文件即可。

## English

### Fixed

- **Removed file-system access — the `Direct Filesystem Access` review warning is gone.**
  - Images inside the vault (relative paths, or absolute / `file:///` paths that point into the vault) are now read through the Vault API; no Node file module is used;
  - Remote images still go through `requestUrl`;
  - **Behaviour change:** a local path **outside** the vault is no longer copied into your attachment folder — it is inserted as a plain link (move the file into the vault first if you want it imported).
- **Release notes in the update dialog now show what actually changed.** Every version used to display the same boilerplate because the release body was hard-coded in the workflow; it is now read from `docs/release-notes-<version>.md`, so future releases only need a matching file in `docs/`.
