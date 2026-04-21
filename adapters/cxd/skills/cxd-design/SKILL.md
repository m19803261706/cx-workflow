---
name: cxd-design
description: "Codex 侧 CXD 技术设计。基于 PRD 生成设计文档与契约，并与共享 cx core 保持一致。"
---

# CXD Design (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


先阅读：

- `$CXD_SHARED/core/workflow/README.md`
- `$CXD_SHARED/core/workflow/protocols/design.md`
- `$CXD_SHARED/references/codex-skill-contract.md`
- `$CXD_SHARED/references/templates/design.md`

## Worktree 检测（强制）

<HARD-GATE>
禁止在主分支（main/master）上执行设计阶段。必须在 feature worktree 中。
</HARD-GATE>

执行前检测：

```bash
check_output=$(bash "$CXD_SHARED/scripts/cx-worktree.sh" check \
  --project-root "$(git rev-parse --show-toplevel)" 2>&1) || true
```

如果返回 `on_main=true`：

```
当前在主分支上，无法执行设计阶段。请先创建 feature worktree：

1. 运行 cxd-prd 创建新功能的 worktree
2. 手动进入已有 worktree

请回复编号：
```

**不要继续执行设计阶段。**

## 目标

- 生成 `开发文档/CX工作流/功能/<标题>/设计.md`
- 明确 API、状态枚举、字段映射、测试重点
- 保持共享 `cx core` 的 docs 元信息与 feature 标题一致

## 规则

- 设计阶段不抢 lease
- 如果 feature 已由 `cc` 执行中，允许补设计文档，但不要改执行 owner
- 设计文档只沉淀决策与契约，不改动 runtime lease

优先调用：

```bash
bash "$CXD_SHARED/scripts/cx-workflow-design.sh" \
  --feature <feature-slug> \
  --runner codex \
  --session-id "$CXD_SESSION_ID"
```
