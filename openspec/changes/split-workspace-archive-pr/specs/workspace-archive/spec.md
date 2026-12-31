## Purpose

允许仅涉及 Workspace 的支持变更在交付合并后独立归档，并保持同一需求可追溯。

## ADDED Requirements

### Requirement: 支持变更可分两次提交审查

Workspace SHALL 允许仅修改知识、流程、工具等支持内容的需求沿用同一个 change ID，优先分开提交支持 PR 和归档 PR。

#### Scenario: 支持改动准备交付

- **WHEN** 仅 Workspace 的支持改动已通过验证
- **THEN** 默认先交付改动、活动 Change 和验证记录，保留后续独立归档的入口

#### Scenario: 涉及业务代码

- **WHEN** 需求还需改动业务仓库
- **THEN** 继续遵循各仓库现有的分支和 PR 规则

### Requirement: 独立归档须核实合并结果

执行者 SHALL 在支持 PR 已合并、核验通过后才提交对应归档 PR，归档操作沿用原 Change。

#### Scenario: 尚未具备归档条件

- **WHEN** 支持 PR 尚未合并、任务未完成、验证缺失或存在未解决的规范与知识冲突
- **THEN** 保留活动 Change，报告待处理项，不提交归档 PR

#### Scenario: 合并结果通过核验

- **WHEN** 最新目标分支包含支持 PR 的合并结果且归档前检查通过
- **THEN** 从该基线单独归档原 Change，检查归档记录和适用的正式规格差异，向同一目标分支提交引用原 PR 的归档 PR

#### Scenario: 完成清理前检查

- **WHEN** 归档 PR 已合并
- **THEN** 核实归档结果并检查未提交文件和本地配置，再按仓库约定清理任务工作树
