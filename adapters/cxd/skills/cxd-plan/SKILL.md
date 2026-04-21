---
name: cxd-plan
description: "Codex 侧 CXD 任务规划。读取 PRD/Design，生成任务清单、任务文档与共享状态。"
---

# CXD Plan (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


先阅读：

- `$CXD_SHARED/core/workflow/README.md`
- `$CXD_SHARED/core/workflow/protocols/plan.md`
- `$CXD_SHARED/references/codex-skill-contract.md`
- `$CXD_SHARED/references/templates/task.md`

## Worktree 检测（强制）

<HARD-GATE>
禁止在主分支（main/master）上执行规划阶段。必须在 feature worktree 中。
</HARD-GATE>

执行前检测：

```bash
check_output=$(bash "$CXD_SHARED/scripts/cx-worktree.sh" check \
  --project-root "$(git rev-parse --show-toplevel)" 2>&1) || true
```

如果返回 `on_main=true`：

```
当前在主分支上，无法执行规划阶段。请先创建 feature worktree：

1. 运行 cxd-prd 创建新功能的 worktree
2. 手动进入已有 worktree

请回复编号：
```

**不要继续执行规划阶段。**

## 目标

- 生成任务拆分与 `开发文档/CX工作流/功能/<标题>/任务/任务-*.md`
- 更新 feature 的任务状态与共享 core 任务列表
- 给出 preferred worktree 建议，但不自动 claim

## 规则

- 只有当 PRD 明显引入新技术时，才额外做技术识别
- 规划阶段不应偷偷拿 lease
- 需要在共享 feature 记录中维护 task ids、task status、preferred worktree 信息

## worktree

- 新 feature 默认建议 `/worktrees/<slug>`
- 默认建议分支 `codex/<slug>`
- 这只是建议，不代表已经绑定或已经执行
