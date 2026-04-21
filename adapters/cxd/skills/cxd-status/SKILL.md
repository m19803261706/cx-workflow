---
name: cxd-status
description: "Codex 侧 CXD 状态查看。展示共享 core 中的 feature、owner、worktree、lease 与 handoff 状态。"
---

# CXD Status (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


先阅读：

- `$CXD_SHARED/core/workflow/README.md`
- `$CXD_SHARED/core/workflow/protocols/status.md`

优先读取：

```bash
bash "$CXD_SHARED/scripts/cx-workflow-status.sh" \
  --runner codex
```

- `.cx/core/projects/*.json`
- `.cx/core/features/*.json`
- `.cx/core/worktrees/*.json`
- `.cx/core/handoffs/**/*.json`

## 输出重点

- 当前 `current_feature`
- 当前 owner 是 `cc` 还是 `codex`
- 当前 lease session
- preferred / bound worktree
- 是否存在待处理 handoff
- 当前任务完成度与阻塞原因

## 规则

- 如果 feature 当前由 `cc` 持有，要明确告诉用户，不要假装 Codex 可以直接继续
- 如果存在 `reason_type`，要把阻塞原因结构化展示出来
