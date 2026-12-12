---
name: do-work
description: Plan a change through spec and tickets or resume an existing task. Hand approved implementation and local acceptance to a fresh chat. Submit a PR when authorized.
---

# Do work

Read the project's `AGENTS.md` and referenced contribution, tracker, triage and domain guides. Invoke required skills or follow their sibling `../<name>/SKILL.md` including nested dependencies. Report missing prerequisites at the affected step.

## Start or resume

Apply [task matching](../sync-dev/task.md) once. Restore scope, dependencies, decisions and delivery limits. Use [session ownership](session.md) to resolve a prior handoff before dispatch or delivery. Skip completed stages and report blockers when nothing can proceed.

- For new or unfinished planning, run [sync-dev](../sync-dev/SKILL.md) before discussion. Use the verified baseline and retain its summary. Stop on failure.
- For approved implementation, hand off local evidence. The selected skill owns the implementation sync. Do not fetch in the sender.
- For verification alone, resume the selected skill at acceptance in the existing owner chat, or here if the prior owner has definitively stopped. Preserve the candidate. Skip coding and the launch step.
- For delivery alone, match the accepted changes to the actual candidate, reconcile any outstanding commit and follow [delivery](../implement/delivery.md) from the applicable step. A PR still requires authorization and a fresh pre-PR check.

## Plan

1. Agree on requirements, domain decisions and test boundaries with `grill-with-docs`.
2. Publish with `to-spec`, revisiting only unresolved or changed test boundaries.
3. Confirm slices and dependencies with `to-tickets`, then publish approved tickets. Show paths, scope and blockers.
4. **Pause after publication.** Ask the handoff question and end the turn. Approval of the breakdown alone never authorizes implementation.

## One handoff decision

Read [session handoff](session.md). Recommend a mode with a reason.

- `implement` uses one development branch. Prefer it for subsets or coupled changes.
- `implement-spec` coordinates the entire authorized spec and its tickets across worktrees. Prefer it for independent tickets. For a subset ask whether to switch to `implement`.

Offer a fresh chat with matching settings, local acceptance and optional push and PR to the project's target, or pause. Ask only for unresolved choices in one question. A direct request naming the mode and existing scope authorizes that work without repeating planning. Implementation alone grants no push or PR.

After approval, hand off once. The implementation chat runs the chosen skill directly and owns acceptance and delivery.
