---
name: cxd-config
description: "Codex 侧 CXD 配置管理。查看或修改项目级 开发文档/CX工作流/配置.json，并保持双运行器配置清晰。"
---

# CXD Config (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


`cxd-config` 只处理项目级 `配置.json`。

## 可改内容

- `developer_id`
- `github_sync`
- `agent_teams`
- `code_review`
- `auto_memory`
- `worktree_isolation`
- `auto_format`

## 规则

- 不要把执行瞬时状态写进 `配置.json`
- 不要把 lease / handoff / session 信息写进 `配置.json`
- 共享 core 的 `runtime_roots` 由项目注册表维护，不应通过这里随意改写
