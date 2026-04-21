---
name: cxd-scope
description: "Codex 侧 CXD 蓝图讨论。用于项目前期范围探讨、方案归纳与 scope 文档沉淀。"
---

# CXD Scope (Codex Adapter)

## CXD 运行约定

- `cxd-*` 只是 Codex 专用入口名；共享文档目录仍使用 `开发文档/CX工作流`，共享状态仍使用 `.cx/core`。
- 调用共享脚本前，先把本 skill 安装目录旁的 `../cxd-shared` 解析为绝对路径，并记为 `CXD_SHARED`；示例中的 `$CXD_SHARED` 都代表这个绝对路径。
- 需要 `--session-id` 时，优先复用项目内 `.cx/runtime/codex/session.json`；不存在时生成 `codex-<UTC时间戳>-<短随机串>` 并写入后复用。
- 不要把 Codex 私有运行时写入 `.cx/runtime/cc`，也不要改动 Claude Code 的 `/cx:*` 命令入口。


## 目标

- 在 `开发文档/CX工作流/功能/<标题>/范围.md` 沉淀项目或功能蓝图
- 帮用户先把范围、边界、优先级说清楚

## 规则

- `scope` 是前置讨论文档，不代表已经进入执行 owner
- 不需要 claim lease
- 如果后续进入正式 feature，建议把结论继续沉淀到 `需求.md`
