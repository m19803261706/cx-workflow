---
name: cxd-help
description: "Codex 侧 CXD 工作流帮助。解释共享 cx core、可用 skills、lease/handoff/worktree 规则，以及下一步推荐动作。"
---

# CXD Help (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


这是 Codex 侧的 `cx` 帮助入口。

先阅读：

- `$CXD_SHARED/core/workflow/README.md`
- `$CXD_SHARED/references/codex-skill-contract.md`
- `$CXD_SHARED/references/core-schema-overview.md`

然后按下面的语义回答用户：

- `cxd-init`：初始化项目，并确保共享 `cx core` 已建立
- `cxd-prd`：新建或补充需求文档，并同步 feature 注册信息
- `cxd-design`：写设计文档与契约
- `cxd-adr`：沉淀架构决策
- `cxd-plan`：拆任务并写任务状态
- `cxd-exec`：执行任务，先 worktree 检查，再 claim lease
- `cxd-fix`：修复缺陷，必要时先走 handoff
- `cxd-status`：读取共享状态与运行器持有情况
- `cxd-summary`：在完成后闭环 feature
- `cxd-config`：编辑项目级 `配置.json`
- `cxd-scope`：做项目或功能蓝图讨论

## Codex 侧必守规则

- 共享真相始终在项目里的 `.cx/core`
- `shared workflow core` 才是 phase 规则真相，Codex 只是 adapter
- Codex 运行时临时文件只写 `.cx/runtime/codex/`
- 如果 feature 当前由 `cc` 持有，不要静默覆盖，优先建议 handoff
- 同一 feature 未经 handoff 不得跨 worktree 并发执行
- 新项目如果只有旧版 `.claude/cx`，先迁移到 `开发文档/CX工作流 + .cx`，再进入双运行器协作
