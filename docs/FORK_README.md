# DSH-Permgate Fork 用户指南

> 一句话：这是 [MrWeiCodes/dsh-permgate](https://github.com/MrWeiCodes/dsh-permgate) 的 fork，在保留上游全部权限网关能力的基础上，按本机习惯调整了审批弹窗的呈现：**默认居中顶部**、**多条审批按到达顺序错位堆叠且先来者居上**，并要求模型用**简体中文写命令说明**。

本 fork 由 llql1211 维护，基于上游 **v2.4.0**（commit `cdb3836`）。上游 README、README_EN 与发布资产保持原样；本文件只写 fork 特有的内容，逐版改动见 [FORK_CHANGELOG.md](FORK_CHANGELOG.md)。

---

## 一、与上游的差异

| 项目 | 上游 2.4.0 | 本 fork |
|---|---|---|
| 审批弹窗默认位置 | 右上角 | 居中顶部（距顶 16px、水平居中）；拖动后按落点固定，标题栏「⌖」复位回居中顶部 |
| 多个审批弹窗 | 完全重叠，后来者盖住先来的 | 按到达顺序右下错位 24px 堆叠（最多 4 档），且**先来的层级更高**，按 FIFO 逐条处理；拖动后仍按到达顺序定层级，「⌖」复位回本条堆叠位 |
| 命令说明语言 | 模型写什么就显示什么（通常是英文） | 插件注册一段 system prompt，要求模型在写 `bash`/`pwsh` 的 `description` 参数时用简体中文；审批弹窗「意图说明」显示的就是它 |

这段提示词是全局的（约 25 token/轮），只约束命令说明的书写语言，不改变权限判定、自动审批与配置；没有 system-prompt 服务的宿主会静默跳过。

其余行为与上游一致：分类审查、例外与自定义规则、自动审批与决策留痕、设置面板、沙箱升级流程、配置路径 `$DSH_HOME/dsh-permgate/config.json` 均未改动。最小化后的方块仍按原槽位排在右上角，只有展开的审批弹窗改了默认位置。

---

## 二、安装与使用

- 从本地 checkout 安装：`dsh plugin --profile <profile> add -w link:D:\Coding\Program\DSH-Permgate`（桌面端可在**插件面板**里选本地目录安装）。
- 改完插件需要**重启 DSH 应用 / `dsh web`** 才会生效；运行中不要把新代码热替换进已加载的插件。
- 配置文件路径不变：`$DSH_HOME/dsh-permgate/config.json`；升级不会重置既有规则。
- 会话权限选择器里选 **「自定义审查」**，权限网关才会接管工具调用。

---

## 三、版本与来源

- 当前版本：`2.4.0+fork.1`。`2.4.0` 是上游基线，`+fork.1` 是 SemVer 构建元数据，不参与版本优先级比较。
- 上游项目：[MrWeiCodes/dsh-permgate](https://github.com/MrWeiCodes/dsh-permgate)，MIT 许可证。
- 逐版更新记录见 [FORK_CHANGELOG.md](FORK_CHANGELOG.md)。

---

## 维护者参考（用户可忽略）

- **基线**：当前为上游 `v2.4.0`（commit `cdb3836`）。合并新的上游提交时更新基线，并把 `+fork.N` 的 N 重置为 1。
- **版本号方案**：跟随上游小补丁，用 `X.Y.Z+fork.N`；若出现不兼容改动或被他人依赖，再切换到独立演进档 `A.B.C+upstream.X.Y.Z`，并在 changelog 里写明迁移说明。
- **fork-only 边界**：第一节的两处行为改动、`package.json` 的版本号、`docs/` 下的 fork 文档、README 顶部的导航行。上游 README 其余部分、README_EN、上游发布资产与测试基线不重写；上游收录某项改动后，给 changelog 对应条目加删除线并注明收录版本、日期与 PR 号。
- **逐版记录**：写在 `docs/FORK_CHANGELOG.md`；只记用户可见改动，发布前把「未发布」整理成版本节。
- **许可证**：沿用上游 MIT。
