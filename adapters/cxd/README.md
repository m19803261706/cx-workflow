# CXD Codex Adapter

这里存放 `cxd` 工作流在 Codex 侧的可安装技能源文件。

`cxd` 是 Codex 专用入口名；它不复制第二套工作流核心，也不改变项目内的文档和状态位置。
Claude Code 仍然使用 `cx` 与 `/cx:*`，Codex 使用 `cxd-*` skills。

目标很明确：

- 与 Claude Code 插件共用同一套 `cx core`
- 与 Claude Code 插件共用同一套 `shared workflow core`
- 让 Codex 以 runner `codex` 身份接入共享控制平面
- 支持独立安装到用户级或项目级技能目录
- 继续使用项目内 `开发文档/CX工作流`、`.cx/core`、`.cx/runtime/codex`

## 安装方式

推荐使用仓库根目录的安装脚本：

```bash
bash scripts/install-cxd.sh
```

默认会安装到用户级 `${CODEX_HOME:-~/.codex}/skills`。

开发期如果希望跟随当前仓库实时更新，可以使用符号链接模式：

```bash
bash scripts/install-cxd.sh --mode symlink
```

如果希望安装到项目级技能目录：

```bash
bash scripts/install-cxd.sh --scope project --project-root /path/to/project
```

## 目录说明

- `skills/`：Codex 侧真正可安装的 `cxd-*` skill 包
- 安装后会额外生成 `cxd-shared/`
  - `core/`：共享控制面与共享工作流大脑
  - `references/`：共享协议与模板
  - `scripts/`：共享 core 脚本

## 兼容策略

- 最新推荐路径：`.codex/skills` / `~/.codex/skills`
- 如需兼容旧的 `.agents/skills`，可传 `--also-agents`
- 共享真相始终是项目里的 `开发文档/CX工作流` 与 `.cx/core`
