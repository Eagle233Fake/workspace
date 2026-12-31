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
3. 逐项[测试、实施和回归](knowledge/testing.md)，在任务清单中记录证据和知识同步结论。每个涉及的仓库分别提出 PR，互相引用。归档前核对最新规范与知识。

## 支持变更与归档

仅修改 Workspace 的知识库、协作流程或工具时，优先把支持和归档分成两个 PR。两个 PR 共用一个 change ID，目标分支相同。涉及业务仓库的需求仍按原有交付流程执行。

1. **提交支持 PR。** 例如补充知识库时，将正文、索引、验证证据和 `openspec/changes/<id>/` 一起提交，保留活动 Change。
2. **核对合并结果。** 确认支持 PR 已合并，获取最新目标分支，复查实际内容、任务清单、验证结果、知识与规范。未合并、任务未完成、验证缺失或失败、冲突未解决时，保留活动 Change 并报告原因。
3. **独立归档。** 检查任务工作树干净后，从最新目标分支另建归档分支。沿用原 ID 运行 `npm run openspec -- archive <id>`。有规格增量时核对 `openspec/specs/` 的同步结果。已声明 `skip_specs: true` 的纯文档变更使用 `--skip-specs`，只归档记录。
4. **提交归档 PR。** 检查 `openspec/changes/archive/` 中的记录，修复因目录迁移失效的相对链接，运行 `npm run openspec -- validate --all --strict`。确认差异仅含本次归档、必要链接修复和对应的正式规格，再向原目标分支提交 PR 并引用支持 PR。归档 PR 合并后核实目标分支中的归档结果，再检查本地文件并清理工作树。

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
