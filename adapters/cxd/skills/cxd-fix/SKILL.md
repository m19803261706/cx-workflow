---
name: cxd-fix
description: "Codex 侧 CXD 缺陷修复。调查、定位、修复、测试，并在需要时遵守共享 lease 与 handoff 规则。"
---

# CXD Fix (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


先阅读：

- `$CXD_SHARED/core/workflow/README.md`
- `$CXD_SHARED/core/workflow/protocols/fix.md`
- `$CXD_SHARED/references/codex-skill-contract.md`
- `$CXD_SHARED/references/templates/fix.md`

## Worktree 检测

cxd-fix 对 worktree 的要求比其他 skill 宽松：

- **小修复（bug fix、hotfix）**：允许在当前分支直接修复（`--inline` 模式）
- **大修复（涉及多文件重构）**：建议创建 worktree 隔离

执行前检测：

```bash
check_output=$(bash "$CXD_SHARED/scripts/cx-worktree.sh" check \
  --inline \
  --project-root "$(git rev-parse --show-toplevel)" 2>&1) || true
```

默认 inline 模式，不强制 worktree。

## 目标

- 生成 `开发文档/CX工作流/修复/<问题标题>/修复记录.md`
- 修完后更新相关 feature 或 fix 状态

## 规则

- 如果问题明确归属某个活跃 feature，先检查 owner
- 如果该 feature 由 `cc` 持有，先建议 handoff，再决定是否继续
- 如果是独立 fix，可以单独记录，不必强行占用无关 feature 的 lease
- 修复后的运行时临时说明写入 `.cx/runtime/codex/`

优先调用：

```bash
bash "$CXD_SHARED/scripts/cx-workflow-fix.sh" \
  --title "<问题标题>" \
  --runner codex \
  --session-id "$CXD_SESSION_ID"
```
