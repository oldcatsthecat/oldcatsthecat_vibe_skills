---
name: implement
description: "Implement or resume an authorized spec or selected tickets on one development branch, including verification and scoped delivery."
disable-model-invocation: true
---

# Implement on one branch

1. For direct calls use [task matching](../sync-dev/task.md). For a handoff verify the supplied scope, workspace and ownership. Resolve references and dependencies, state the selected ticket titles and clarify ambiguous scope. Preserve existing work and the original review start. Follow [ticket progress](ticket-progress.md).
2. If only delivery remains, reconcile the accepted changes and commits, then enter [delivery](delivery.md) at the appropriate step. Otherwise run [sync-dev](../sync-dev/SKILL.md) once before implementation, including on direct calls. For acceptance alone use check-only mode and skip coding. Compare with planning evidence and stop on failed verification or unresolved scope changes.
3. On the permitted task branch, complete only outstanding unblocked work. Use `tdd` at agreed test boundaries where possible. Run focused tests and type checks throughout. Follow the project's stage-specific verification rules, or run the full suite at the end if unspecified.
4. Before committing, use `code-review` for uncovered changes. Provide the spec or tickets, original baseline, task commits and pending changes including new files. Address confirmed findings, recheck fixes and report gaps. Reuse verified coverage under the [evidence rules](../sync-dev/task.md).
5. Finish with [local acceptance and delivery](delivery.md). A separate pre-PR sync applies only to authorized publication. Implementation alone does not authorize pushing.
