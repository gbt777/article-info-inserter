# v3.0.1

**新增「缩放系数」；消除审核的 Vault Enumeration 提示。**

---

## 新增：缩放系数（显示尺寸）

结构图的宽度原来紧贴内容计算，简短大纲画出来只有几百像素，在 Obsidian 里看、或外部用看图软件打开都需要放大。

现在「总体设置 → 画布尺寸」行末尾多了 **缩放系数**：

- 默认 `1.0` = 保持原尺寸；
- 填写 `1.5` = 长宽**同比例**放大到 1.5 倍；`0.6` = 缩小；
- 可调范围 **0.1 ~ 10**，越界自动夹取。

实现上只改 SVG 的 `width`/`height`（`viewBox` 保持原样），因此：

- **布局与外观不变**，只是输出尺寸变大，矢量依旧清晰；
- 不影响发布链路：导出 PNG 时按短边归一化（默认 1080），出图与之前一致；
- 已有笔记需重新执行一次「更新文章信息」才会按新系数出图（文件名带内容指纹，旧图会自动清理）。

## 审核：Vault Enumeration 提示已消除

上一版审核提示「Enumerates all files in the vault」。实际上插件只用到 3 次全库枚举，且都只为清理本笔记旧的结构图。

现在改为**只遍历附件夹子树**（递归该目录的 `children`），语义完全等价：

- 旧图（指纹旧版 / 旧命名 `toc-<id>.svg`）照常清理；
- 附件夹**之外**的同名文件绝不会被碰；
- 顺带少了一次全库扫描，长库更快。

> 剩余的一条 `Direct Filesystem Access`（Warning）属预期：插件需要读取 vault **之外**的图片路径（Windows/Unix 绝对路径、`file:///`）才能把它复制进附件夹，Obsidian/Web API 都没有这个能力，因此 manifest 已声明 `isDesktopOnly: true`。该能力为只读，且是可选功能（不用外部图片就完全不触发）。

---

## English

### New: display scale factor

Structure diagrams were sized tightly to their content, so a short outline produced a small
image that needed zooming in Obsidian or in an external viewer.

**General → Canvas size** now ends with **Scale factor**:

- default `1.0` = unchanged;
- `1.5` = scale both sides to 1.5×; `0.6` = shrink;
- range **0.1 – 10**, clamped.

Only the SVG's `width`/`height` change — the `viewBox` is untouched — so layout and
appearance stay identical and the output remains vector-crisp. PNG export is unaffected
(it normalises to a 1080px short side). Re-run *Update article info* on existing notes to
regenerate at the new scale; the previous image is cleaned up automatically.

### Review: Vault Enumeration resolved

The previous scan noted that the plugin enumerated all vault files. Those three calls only
existed to clean up this note's old diagrams. They now walk the attachment folder subtree
instead — same behaviour, nothing outside the folder is touched, and it is faster on large
vaults.

The remaining `Direct Filesystem Access` warning is expected: reading images from paths
outside the vault is only possible through Node `fs`, the plugin is `isDesktopOnly`, and the
read path is optional.
