# Workspace

为多仓库项目提供统一的 AI 开发入口。每个需求有独立的 OpenSpec 变更、工作树和 Workspace PR，业务代码在各自仓库开发和审查。

## 首次接入

1. 为项目准备独立的 Workspace 仓库。使用 Git 和 Node.js 22.20.0 或更高版本，在仓库根目录执行 `npm ci`。项目锁定 OpenSpec 2.5.0，无需全局安装。
2. 在 [知识索引](knowledge/index.md) 记录项目背景、仓库职责、各仓库开发基线和 PR 目标。确认 Workspace 已有包含配置文件的基线提交。
3. 将业务仓库克隆到本地，按下面的示例接入。已有仓库可以直接复用。主仓库与任务工作树中的 `repository/` 都由 Workspace 的 Git 忽略。
4. 在 Workspace 根目录打开 Codex 或 Claude Code，确保工具可以访问业务仓库和同级的 `.worktrees/`。直接描述需求。若工具未自动加载项目指令，请让它先读 [AGENTS.md](AGENTS.md)。

以下示例假定业务仓库名为 `service`，已经克隆在 Workspace 旁边。在 macOS 或 Linux 上从主 Workspace 根目录执行。

```sh
mkdir -p repository ../.worktrees
ln -s ../../service repository/service
npm run openspec -- list
```

```text
project/
├── workspace/                    # 日常打开这里
│   ├── repository/service        # 指向原始仓库的软链接
│   ├── knowledge/
│   └── openspec/
├── service/                      # 业务主仓库
└── .worktrees/
    └── <change-id>/              # 当前需求的 Workspace 工作树
        ├── openspec/changes/<change-id>/
        └── repository/service/   # 设计获批后创建的业务工作树
```

## 从需求到交付

1. AI 按需查阅项目知识和相关代码，创建独立的 Workspace 工作树。先写提案、行为规范和实现设计，再按[中文模板](openspec/schemas/workspace/templates/tech-design.md)生成技术设计。
2. 需求提出人审阅并明确批准后，AI 才能拆分任务和创建业务工作树。批准前可以提出修改意见。OpenSpec 根据文件判断任务是否就绪，人工批准由执行者核对，CLI 不验证审批身份。
3. 逐项[测试、实施和回归](knowledge/testing.md)，在任务清单中记录证据和知识同步结论。先完成各业务仓库 PR 的验收与合入，核对最新规范与知识并完成 OpenSpec 归档后，再提交 Workspace PR 并关联业务 PR。

## Git 与 OpenSpec 操作示例

以下命令供 AI 或维护者参考。替换示例 ID 和基线为项目约定值，先检查 `git worktree list` 和 `git status`。已有任务直接复用。示例假设远端名为 origin。

```sh
change=add-export
task="$PWD/../.worktrees/$change"
base=origin/main
git fetch origin &&
git worktree add --no-track -b "feat/$change" "$task" "$base" &&
(cd "$task" && npm ci && npm run openspec -- new change "$change")
```

确认设计获批并生成任务清单后，为每个需要改动的业务仓库执行一次。业务基线独立选择。

```sh
repo=service
service_base=origin/main
mkdir -p "$task/repository"
git -C "repository/$repo" fetch origin &&
git -C "repository/$repo" worktree add --no-track -b "feat/$change" \
  "$task/repository/$repo" "$service_base"
```

新工作树不会自动复制未提交文件、依赖和本地环境配置。并行运行时隔离端口和测试数据。合并归档后，确认无未保存的文件和本地配置，再依次清理业务工作树和 Workspace 工作树。

## 来源

项目工作流基于 [OpenSpec](https://github.com/Fission-AI/OpenSpec) 2.5.0 的 `spec-driven` 修改，保留[原始 MIT 许可声明](openspec/schemas/workspace/LICENSE)。
