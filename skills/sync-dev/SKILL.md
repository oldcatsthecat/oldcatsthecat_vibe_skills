---
name: sync-dev
description: 获取并核验最新 origin/dev，安全快进本地 dev，判断当前任务分支是否需要同步。用于单独同步 dev、工作流初始化、实施交接及提 PR 前检查。
---

# 同步开发基线

按项目 `AGENTS.md` 和贡献指南执行。调用方提供任务范围、同步阶段、指定基线和工作树限制，本技能只负责 Git，不扫描任务记录或派发工作。单独调用时默认只安全更新本地 dev，报告当前分支状态，不改动其他分支。

## 核验远端

1. 核对远端身份，隐藏凭据。用 `git rev-parse --show-toplevel --absolute-git-dir`、`git status --long --branch --untracked-files=all`、`git worktree list --porcelain` 和 `git rev-parse HEAD` 核对工作树、分支、改动及未完成的 Git 操作。按项目要求检查本地独有提交、远端任务分支和相关 PR。
2. 执行 `git fetch --no-prune origin`。用 `git rev-parse --verify refs/remotes/origin/dev` 对比 `git ls-remote --exit-code --refs origin refs/heads/dev` 返回的完整 SHA。并发更新时重新获取并核对一次。获取失败、远端缺失、仍不一致或历史不足时报告原因并停止依赖此基线的阶段，禁止使用旧缓存。
3. 明确指定的其他远端基线、非 dev 的 PR 目标也须同样核验。区分远端 dev、实际起点和 PR 目标，不擅自把 dev 合入指定基线。用 `git rev-list --left-right --count HEAD...<比较SHA>` 计算领先与落后数，本地 dev 另与远端 dev 比较。

**仅检查**完成核验即返回，不移动本地分支或改动工作区。其他模式按下列规则处理。

## 安全更新

以下限制适用于同步操作本身。只在当前工作树原地操作，不创建、切换、复制或清理工作树。后续实施沿用调用方限制。保护已有改动，遇到未结束的 Git 操作暂停写入。禁止强制重置、自动 stash、清理文件、强推或擅自改写历史。

- **本地 dev** 仅在严格落后时快进。当前处于干净的 dev 时用 `git merge --ff-only <已核验的devSHA>`。未被任何工作树使用时可用 `git fetch --no-tags --no-write-fetch-head . refs/remotes/origin/dev:refs/heads/dev`，前后核对 SHA。被其他工作树占用、领先、分叉或受本地改动阻挡时保留并报告。缺失时按需建立跟踪分支。仍可安全使用已核验的远端 SHA。
- **新任务** 按项目规范从已核验的起点准备开发分支，避免夹带无关提交。规划只需基于已核验版本分析，可推迟建分支。无独有提交的现有任务分支仅落后且干净时原地快进。由调用方管理集成分支时只返回起点。禁止在受保护分支开发。
- **续作** 保留当前任务分支、未提交成果及原始审查起点。已包含基线无需合入。任务分支仅落后且干净时可原地 `git merge --ff-only <基线SHA>`。无法安全更新时说明阻塞。
- **分叉或提 PR 前** 对照实际基线或 PR 目标。分叉时用 `git merge-tree --write-tree HEAD <目标SHA>` 预检，退出码 1 表示冲突，其他非零表示检查失败。无冲突且项目要求合入、符合用户基线选择时，在干净任务分支按规范非改写式合并。允许直接提 PR 时无需制造合并提交。冲突、历史改写风险或依赖不明时保留现场，说明风险并询问必要选择。同步不授权推送或合并 PR。

## 返回同步摘要

供调用方复用：仓库、工作树和 Git 目录、分支及 HEAD、改动与占用、远端 dev SHA、实际基线与目标、本地 dev 及任务分支领先/落后数、动作与阻塞。面向用户只汇报关键变化。若候选或目标变化，发布前重新审查并验证受影响范围。
