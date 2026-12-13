<!--
维护规则：
- 本文件遵循 Keep a Changelog 1.1.0 与 Semantic Versioning 2.0.0。
- [未发布] 在最上面；已发布版本按新到旧排列，必须带日期（YYYY-MM-DD）。
- 只记录用户可见的改动，分组为 Added / Changed / Deprecated / Removed / Fixed / Security，只显示非空分组。
- 发布时：把 [未发布] 改为“[X.Y.Z] - 日期”，再在最上面新建空的 [未发布]，并补版本对比链接。
- 因严重 bug 撤下的版本标 [YANKED]，不要删掉条目。
- 版本号不带 v，git tag 带 v；compare 链接里的版本号与实际 tag 名逐字一致。
- fork 仓库：用 +fork.N 时，N 是构建元数据，不参与优先级比较；换上游基线时 N 重置为 1。
- 改动被上游收录后，原条目加删除线并注明收录版本、日期、PR 号；可加「上游收录情况」小节汇总。
-->

# Changelog

本 fork 相对上游基线的用户可见改动。上游自身的变更见上游仓库，不在这里重复。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [未发布]

## [2.4.0+fork.1] - 2026-12-16

基线：上游 **v2.4.0**（commit `cdb3836`）。`+fork.1` 是构建元数据，不参与版本优先级比较。

### Changed

- 审批弹窗默认位置由右上角改为居中顶部（距顶 16px、水平居中）：拖动后按落点固定并清掉居中位移，标题栏「⌖」仍复位回默认位置；中英文复位按钮提示同步更新。最小化方块仍按原槽位排在右上角
- 多个审批弹窗改为按到达顺序右下错位堆叠（每档 24px、最多 4 档），且先来的层级更高：不再出现后来者完全盖住先来的情况，按 FIFO 逐条处理；拖动后仍按到达顺序定层级，「⌖」复位回本条堆叠位；窄屏自动收缩横向偏移，避免卡片被推出视口
- 命令审批弹窗里的模型说明改用简体中文：插件注册一段 system prompt，要求模型在写 `bash`/`pwsh` 的 `description` 参数时用简体中文；从源头生成中文，不增加审批时的模型调用，但每轮系统提示词多约 25 token，且影响所有会话
- 版本号改为 `2.4.0+fork.1`，新增 fork 文档与 README 顶部导航行

[未发布]: <https://github.com/llql1211/DSH-Permgate/compare/v2.4.0+fork.1...HEAD>
[2.4.0+fork.1]: <https://github.com/llql1211/DSH-Permgate/compare/v2.4.0...v2.4.0+fork.1>
