# Workspace 开发约定

用户可直接描述需求。你负责识别任务、选择仓库并执行以下流程。无需用户提供 OpenSpec、Worktree 或 TDD 命令。

## 先定位

- 问答、调研和评审默认只读。查 `knowledge/index.md`，只读相关条目。结合代码、规范和维护者文档核实，区分已有行为与计划。
- 主 Workspace 是会话入口。先读 README，检查工作树、分支、未提交修改和涉及仓库的本地指令。主目录的 `repository/` 仅用于调研。按项目约定确定各仓库的基线和 PR 目标，无法确认时先问，保留已有修改。

## 变更与审批

1. 每个需求使用独立 change ID 和 Workspace PR。先找已有工作树与 Change。新任务从 Workspace 约定基线创建外部工作树，按 README 初始化。在任务根目录执行项目的 OpenSpec CLI，确认 schema 为 `workspace`。缺少访问权限或基线时说明阻碍，不能直接在主目录实施。
2. 用 `npm run openspec -- status --change <id>` 和 `npm run openspec -- instructions <阶段> --change <id>` 读取当前进度与要求。依次完成 proposal、specs 和 design、中文 tech-design。小改动可精简，但仍需审阅。
3. 展示技术设计并暂停。需求提出人明确批准当前版本后，才能生成 tasks、创建业务工作树和编码。文件存在、CLI 就绪、修改意见或批量生成要求均不代表批准。审批不明或方案实质变化时重新送审。
4. 仅为受影响的仓库在任务目录的 `repository/<仓库名>/` 下创建独立工作树。先核对真实路径、基线和分支，读取对应仓库约定。只在本任务的工作树内修改和验证。
5. 按 `knowledge/testing.md` 测试先行。在 tasks.md 记录验证证据、知识更新路径或无需更新的依据。归档前检查未完成项、规范和知识冲突。分别提交各仓库的 PR 时互相引用，遵守用户授权范围。Workspace PR 可随业务 PR 提前开启（建议先设为 Draft）供评审互链，但不得提前提示合并；须等所有受影响业务 PR 合并到目标主干、完成 OpenSpec 归档并更新到该分支后，再提示合并。
