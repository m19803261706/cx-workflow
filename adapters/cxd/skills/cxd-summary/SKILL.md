---
name: cxd-summary
description: "Codex 侧 CXD 汇总闭环。汇总 feature 结果、更新共享状态，并保持 docs 元信息一致。"
---

# CXD Summary (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


先阅读：

- `$CXD_SHARED/core/workflow/README.md`
- `$CXD_SHARED/core/workflow/protocols/summary.md`
- `$CXD_SHARED/references/codex-skill-contract.md`
- `$CXD_SHARED/references/templates/summary.md`

## 目标

- 生成 `开发文档/CX工作流/功能/<标题>/总结.md`
- 把 feature 状态推进到 completed / archived / summarized

## 规则

- 只有在 Codex 合法持有该 feature lease，或已经完成 handoff 后，才能推进执行闭环状态
- 如果 feature 当前属于 `cc`，Codex 只能给出建议，不要直接改共享完成态
- `GitHub` 仍然只是同步镜像，`开发文档/CX工作流` 与 `.cx/core` 才是真相

## 分支整合（Worktree 模式）

如果当前在 feature worktree 中（非 inline 模式），summary 完成后提供整合选项。

Codex 没有 `AskUserQuestion` 工具，**必须（MUST）用编号文字列表 + 等待用户回复**：

```
所有任务已完成，如何处理这个 feature 分支？

1. Merge 回主分支（合并后清理 worktree）
2. Push + 创建 Pull Request
3. 保留分支（稍后处理）
4. 丢弃（需确认）

请回复编号：
```

**选项 1 — Merge：**
```bash
git checkout main && git pull && git merge {feature-branch}
# 验证测试通过后
bash "$CXD_SHARED/scripts/cx-worktree.sh" cleanup --feature {slug}
git branch -d {feature-branch}
```

**选项 2 — PR：**
```bash
git push -u origin {feature-branch}
gh pr create --title "{feature-title}" --body "..."
```

**选项 3 — 保留：**
不执行任何操作。

**选项 4 — 丢弃：**
用编号文字列表二次确认后：
```bash
bash "$CXD_SHARED/scripts/cx-worktree.sh" cleanup --feature {slug} --force
git branch -D {feature-branch}
```

如果 `isolation_mode = "inline"`，跳过此步。

## 生成总结

优先调用：

```bash
bash "$CXD_SHARED/scripts/cx-workflow-summary.sh" \
  --feature <feature-slug> \
  --runner codex \
  --session-id "$CXD_SESSION_ID"
```
