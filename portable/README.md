# portable — 跨端（Codex / Cursor / Claude Code）迁移层

把在 CodeBuddy 里沉淀的**跨客户端可复用**部分抽出来，按各家客户端的目录约定挂载。源文件只保留一份，各端通过软链或薄包装复用。

## 内容

| 文件 | 作用 | 来源 |
|------|------|------|
| `AGENTS.md` | 跨端协作规约（提交审核、分支、命令边界、改代码习惯、流程沉淀） | 长期记忆中的 `feedback` 条目 |
| `cursor-personal-agent-conventions.mdc` | Cursor 规则格式（带 frontmatter），正文同 AGENTS.md | 改 AGENTS.md 时两处同步 |
| `commands/*.md` | 5 条个人流程指令：cr-triage / deliver / impact / parallel / tdd-loop | `~/.codebuddy/commands/local/` |
| `install.sh` | 安装脚本 | — |

## install.sh 装了什么

| 类别 | 来源 | 方式 | CodeBuddy | Codex | Cursor | Claude |
|------|------|------|:-:|:-:|:-:|:-:|
| 个人 skills（commit、git-branch、precise-rebase、ship 等） | 本仓库 `*/SKILL.md` | 软链 | ✓ | ✓ | ✓ | ✓ |
| 个人流程指令 | `portable/commands/` | 软链 | ✓ | ✓ | ✓ | ✓ |
| 协作规约 | `portable/AGENTS.md` | 软链 | — | ✓ | ✓（.mdc） | ✓ |
| 第三方 skills（adapt、polish、shadcn 等） | `~/.agents/skills/` 中 `.skill-lock.json` 登记的条目 | 软链，已存在则跳过 | 已有 | ✓ | ✓ | ✓ |
| 本地未入库 skills（如 oci-deploy，含内网信息不公开） | `~/.codebuddy/skills/` 下的实体目录 | 软链，已存在则跳过 | 已有 | ✓ | ✓ | ✓ |
| ardot `/team:*` 指令 | ardot 仓库 `.codebuddy/commands/team/` | 生成薄包装 `team-<name>.md` | 原生 | ✓ | ✓ | — |

各端落点：

| 客户端 | 规约 | skills | 指令 |
|--------|------|--------|------|
| CodeBuddy | 记忆 / 项目 `CODEBUDDY.md` | `~/.codebuddy/skills/` | `~/.codebuddy/commands/local/` |
| Codex | `~/.codex/AGENTS.md` | `~/.codex/skills/` | `~/.codex/prompts/` |
| Cursor | `~/.cursor/rules/personal-agent-conventions.mdc` | `~/.cursor/skills/` | `~/.cursor/commands/` |
| Claude Code | `~/.claude/CLAUDE.md` | `~/.claude/skills/` | `~/.claude/commands/` |

## 安装

```bash
./install.sh            # 全部客户端
./install.sh codex      # 只装一个：codebuddy | codex | cursor | claude
```

- 重复执行安全：软链会更新指向；目标已存在且是实体文件时跳过（输出 `skip`）。
- team 指令来源默认 `~/workspace/ardot/.codebuddy/commands/team`，其他位置用 `ARDOT_TEAM_COMMANDS=<dir> ./install.sh`。
- ardot 新增 team 指令、或 `npx skills add` 装了新的第三方 skill 后，重跑一次即可同步。

## 使用

### 个人指令

| CodeBuddy | Codex | Cursor |
|-----------|-------|--------|
| `/local:impact` | `/prompts:impact` | `/impact` |
| `/local:deliver` | `/prompts:deliver` | `/deliver` |

其余同理（cr-triage、parallel、tdd-loop）。

### ardot team 指令

| CodeBuddy | Codex | Cursor |
|-----------|-------|--------|
| `/team:issue-start 1234` | `/prompts:team-issue-start 1234` | `/team-issue-start 1234` |
| `/team:pr` | `/prompts:team-pr` | `/team-pr` |

包装文件本身不复制指令正文，只让 agent 在**当前 ardot 仓库**读取 `.codebuddy/commands/team/<name>.md`（及 README 中的 Skill 约定、所需的 `.codebuddy/skills/cnb-api`）后执行。因此：

- 必须在 ardot 仓库（或其 worktree）根目录下使用，否则 agent 会停下提示。
- 团队更新 team 指令后无需重装，各端自动读到最新内容。
- 原文 frontmatter 的 `allowed-tools` / `model` 在其他端不生效；权限按各端自身审批策略。
- 依赖 `cnb` CLI 登录态（`cnb status`），与 CodeBuddy 共用 `~/.cnb/token`。

### Skills

各端按 skill 的 description 自动触发，也可显式点名（如「用 precise-rebase 同步 master」）。`git-branch` 等 skill 中提到的 `AskUserQuestion` 在其他端会降级为直接对话提问。

## 不迁移的内容

- ardot 项目专属记忆（业务语义、内部工具用法）与项目级 skills/rules 正文：留在项目仓库。
- 凭据与环境配置（cnb token、Git 凭据、内网 registry）：不跨端，也不写进 AGENTS.md。
- 客户端内置命令（`/clear`、`/model`、`/mcp` 等）。
