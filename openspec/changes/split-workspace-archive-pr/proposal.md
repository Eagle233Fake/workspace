# Proposal

## Why

Workspace 支持变更合并后才能核验合并结果。若没有单独的归档路径，维护者容易提前归档或把已完成的变更长期留在活动目录。

## What Changes

- 仅修改 Workspace 的支持类需求优先拆成支持 PR 和后续归档 PR，沿用同一个 change ID。
- 明确归档前提、差异范围和清理时机，保留原有业务仓库流程。

## Capabilities

### New Capabilities

- `workspace-archive` 规定支持变更的交付、合并核验和独立归档。

### Modified Capabilities

无。

## Impact

同步 AGENTS.md、README.md 和 knowledge/index.md 的流程入口。无需业务仓库、接口或部署变更。
