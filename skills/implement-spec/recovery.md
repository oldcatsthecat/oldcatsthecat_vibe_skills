# Reconcile an interrupted run

Use the existing [task summary](../sync-dev/task.md) beside the spec or in the tracker. The coordinator owns one index of ticket links, status, worker handles, branch and absolute worktree path. Link the original tickets even when ignored files are absent from worker worktrees. Workers report back to the coordinator.

Keep worker HEAD, implementation details, handoff, checks and merge evidence in the [canonical ticket](../implement/ticket-progress.md). Record integration-wide evidence once and link it. Save intent before launch, merge or publication and reconcile the result immediately afterward. Never store secrets or raw transcripts.

## Reconcile before allocating resources

- Inspect recorded sessions, actual working directories, `git worktree list --porcelain`, local refs, commit graph and scoped staged, unstaged and untracked changes. Reuse the current phase's snapshot. For older runs without a record, reconstruct only what tickets, history and workspace evidence establish. A missing record never proves a fresh start.
- Verify the original baseline and integration branch before touching worker branches. Reuse the existing checkout even if the caller is elsewhere. A surviving branch with a confirmed absent checkout can be attached once at an approved free location after ruling out orphaned files, active owners and stale registrations. Never reset, force checkout, prune or remove work to recover. For a missing ref, mismatched worktree, unexpected history or uncertain ownership, preserve the evidence and resolve only that ambiguity before proceeding.
- Recheck owner and branch immediately before dispatch. A stale timestamp or missing chat alone does not establish that a worker stopped. Reconnect to an active worker, or wait for it. When ownership has definitively ended, a replacement agent continues in the same worktree with existing edits intact. Resolve mixed edits before writing.

## Resume at the earliest unfinished action

| Evidence | Action |
| --- | --- |
| Ticket commit included in integration | Verify the exact tip with `git merge-base --is-ancestor <ticket-sha> <integration-sha>` and check for subsequent edits or reversions. For squash or rebase, require an exact mapping and equivalent result. Reconcile stale ticket status. Never remerge or rerun accepted work solely because the record is stale. |
| Worker commit or handoff exists, integration pending | Verify the diff, checks and current tips, then integrate once. If a merge is already in progress, reconcile it before starting another. |
| Partial edits, pending checks or blocked dependency | Preserve work. Resume only remaining changes or verification when unblocked. Never treat a local commit as proof of acceptance. |
| All changes integrated | Resume outstanding review, acceptance or delivery. Check for an existing PR and matching head before retrying publication. Do not recreate missing completed workers. |

If a recorded action has no receipt, verify its actual outcome first. When uncertain, pause that action and proceed only with independent, safe work.
