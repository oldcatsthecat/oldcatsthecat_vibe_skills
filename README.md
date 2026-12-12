# Oldcat 的开发 Skills

这套 Codex Skills 用于两类日常开发任务。要把一个需求拆成可验收的工单，用 `$do-work`。已经有可运行的页面，想边看边改，用 `$frontend-ui-adjust`。

| 入口 | 工作方式 | 什么时候会停下来 |
| --- | --- | --- |
| [`$do-work`](skills/do-work/SKILL.md) | 澄清需求、编写规格说明（Spec）、拆分工单，也能恢复已有任务 | 发布工单后等你选择实施方式。确认后才交给新会话实施和验收 |
| [`$frontend-ui-adjust`](skills/frontend-ui-adjust/SKILL.md) | 在同一工作树里收集页面或截图批注，可指定某项先预览 | 每轮等你整体验收，通过后做一次本地提交。提交 PR 需另行确认 |

## 安装到 Codex

两个入口都依赖 `sync-dev`。它在启动工作流时会核验**目标项目的 `origin/dev` 分支**。如果项目只用 `main`，请先按项目规范调整同步规则，否则工作流会在这里停止。

### 1. 安装本仓库的 Skill

复制下面这段话到 Codex。只做界面调整时，可以只保留 `frontend-ui-adjust` 和 `sync-dev` 两行路径。

```text
$skill-installer 请从 GitHub 仓库 oldcatsthecat/oldcatsthecat_vibe_skills 的 main 分支安装以下目录。
将它们放在同一个 skills 目录下，保留各自的子目录。跳过已安装的同名 Skill，并列出跳过的路径。
skills/do-work
skills/frontend-ui-adjust
skills/sync-dev
skills/implement
skills/implement-spec
```

其中 [sync-dev](skills/sync-dev/SKILL.md) 负责同步开发分支，并提供[任务识别规则](skills/sync-dev/task.md)。[implement](skills/implement/SKILL.md) 在一个分支上实施指定工单，[implement-spec](skills/implement-spec/SKILL.md) 用多个工作树并行实施整份规格。前端批注始终使用原工作树。

<details>
<summary>其他安装方式（Windows PowerShell 或手动复制）</summary>

需要 Python 3.10+（含 Windows 的 `py` 启动器）和 Codex 自带的 `skill-installer`。下面的命令适用于首次安装。若已有同名目录，先从 `--path` 后移除对应路径，避免安装中断。

```powershell
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME\.codex" }
$installer = Join-Path $codexDir 'skills\.system\skill-installer\scripts\install-skill-from-github.py'
py -3 $installer --repo oldcatsthecat/oldcatsthecat_vibe_skills --path skills/do-work skills/frontend-ui-adjust skills/sync-dev skills/implement skills/implement-spec
```

手动安装时可[下载 ZIP](https://github.com/oldcatsthecat/oldcatsthecat_vibe_skills/archive/refs/heads/main.zip)，将 [skills](skills) 下的各个文件夹完整复制到 `$CODEX_HOME/skills`（默认 `~/.codex/skills`）。例如 `do-work/session.md` 和 `sync-dev/task.md` 都要保留，避免多套一层 `skills/`。

</details>

### 2. 按需补齐第三方依赖

完整流程还用到 [mattpocock/skills](https://github.com/mattpocock/skills) 的以下 Skill。本仓库未打包这些依赖。只做前端批注时，改动共享组件、多个页面或业务逻辑需要其中的 `code-review`。

| 用途 | Skill |
| --- | --- |
| 梳理需求与领域术语 | `grill-with-docs`、`grilling`、`domain-modeling` |
| 发布规格与工单 | `to-spec`、`to-tickets` |
| 实施、测试与审查 | `tdd`、`codebase-design`、`code-review` |

将下面的请求发给 Codex，可从上游安装这些依赖。

```text
$skill-installer 请从 mattpocock/skills 安装以下目录，跳过已安装的同名 Skill，保留本地定制。
skills/engineering/grill-with-docs
skills/productivity/grilling
skills/engineering/domain-modeling
skills/engineering/to-spec
skills/engineering/to-tickets
skills/engineering/tdd
skills/engineering/codebase-design
skills/engineering/code-review
```

### 3. 准备目标项目

- **需求开发**前，在项目的 `AGENTS.md` 或贡献指南中说明工单存放位置、标签、分支和验收规则。缺少工单约定时，可参考上游的 [setup-matt-pocock-skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills)。在 Orca 中自动交接新会话还需 `orca-cli`。
- **前端调整**需要本地启动命令、可访问的后端和浏览器操作能力。登录由你完成。可按需选用项目提供的 `matvenus-ui` 或 [Impeccable](https://github.com/pbakaus/impeccable)。
- **提交 PR** 需要目标仓库的平台工具和权限。使用 Gitee 时可通过 [Gitee CLI](https://gitee.com/oschina/gitee-cli) 的 `gitee skills install` 安装 `gitee-pr`。

## 试用

在目标项目新开一个会话。在 [Codex CLI 或 IDE 扩展](https://developers.openai.com/codex/skills/) 中输入 `$` 或用 `/skills` 检查已安装的入口是否可见。任选一条发送即可。

```text
$do-work 给订单列表加一个按日期导出 CSV 的功能。先和我确认需求和测试范围，拆好工单后停下来。
```

```text
$frontend-ui-adjust 打开本地订单列表页。我会分批发截图，先收集批注。筛选栏的间距先改给我看。
```
