---
name: cxd-adr
description: "Codex 侧 CXD 架构决策记录。沉淀设计取舍，不改变 lease 与 worktree 持有关系。"
---

# CXD ADR (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


先阅读：

- `$CXD_SHARED/references/codex-skill-contract.md`

## 目标

- 在 feature 目录中写 `adr.md` 或 `架构决策.md`
- 记录架构决策、备选方案和影响范围

## 规则

- ADR 是文档补充，不代表接管 feature
- 如果当前 feature 的执行 owner 是 `cc`，Codex 仍然只能补文档，不能借机改 lease
- 保持 `.cx/core/features/<slug>.json` 中 docs 元信息与文档路径一致
