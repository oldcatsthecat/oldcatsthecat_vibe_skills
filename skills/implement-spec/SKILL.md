---
name: implement-spec
description: "Implement or resume an authorized whole spec across ticket worktrees, integrating verified changes on one branch."
disable-model-invocation: true
---

# Implement or resume a spec

Confirm whole-spec authorization, resolve the canonical spec, tickets and dependency graph, and follow the project's contribution and tracker rules. For a subset, clarify the mode instead of expanding scope. Never use this workflow inside a single-worktree UI adjustment.

## Establish ownership before writing

1. Use [task matching](../sync-dev/task.md) for direct calls or verify the task supplied by the sender. Follow [recovery](recovery.md) to reconcile previous work read-only. Never start a second coordinator for the same scope.
2. If the accepted result is fully committed and only publication remains, go directly to the [delivery guide](../implement/delivery.md) for the authorized pre-PR check. Otherwise the coordinator runs [sync-dev](../sync-dev/SKILL.md) once before implementation. Stop on failed verification. Compare with planning decisions and resolve material scope changes.
   - New run: obtain the verified starting point without creating a throwaway task branch.
   - Resume: sync in the verified integration workspace. Use check-only mode while workers are active or only acceptance remains. If the checkout must be restored, verify in check-only mode from the same repository before attaching the surviving branch. Workers do not repeat coordinator sync.
3. After verification, reuse the original integration branch and worktree. Only for a genuinely new run, record the starting SHA and create the project-compliant integration branch once. Follow [ticket progress](../implement/ticket-progress.md) on the authoritative files. Keep intermediate merges local.

## Implement remaining work

- Identify unblocked tickets from actual integration and acceptance evidence. Continue active owners. For each unowned actionable ticket, record the assignment before dispatch and use the recovered worker location. Only a genuinely unstarted ticket needs a new branch and worktree from the current integration tip.
- Launch new agents with fresh context and the implementation chat's model and reasoning effort unless the user specifies otherwise. Pass explicit settings where supported, report unverifiable settings and resolve mismatches. Send accessible spec and ticket paths, scope, repository rules, workspace, existing work and evidence. Run independent workers in parallel. A research agent may investigate specific unknowns.
- Each worker verifies its location, preserves existing edits, uses `tdd` at agreed seams and completes only outstanding work. Incorporate the integration tip safely, rerun affected checks and commit scoped changes under project rules. Report commit, evidence and outstanding checks. Workers never publish.
- Serialize integration. Have a merger agent verify the current tips, merge only outstanding verified changes and record the resulting SHA. Reassess dependencies after each integration. If blocked, record the exact blocker and next step.

## Finish

Compare the integrated result, including pending task edits, against the original review start. Apply [evidence rules](../sync-dev/task.md) before dispatch. Reuse a verified review of the same candidate, requirements and scope. For gaps or changes run `code-review` on uncovered changes and affected interactions, or the full scope if coverage is uncertain. Pass the same settings to reviewers. Assign confirmed fixes to a fresh worker in an existing suitable workspace and recheck affected behavior.

Follow [local acceptance and delivery](../implement/delivery.md) once on the final candidate. Keep pending acceptance open. Preserve decisions, evidence and outstanding work. Clean up only project-permitted, task-owned worker worktrees after confirming no active owner, unique work or unresolved need remains.
