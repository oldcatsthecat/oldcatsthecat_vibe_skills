# Resume or hand off implementation

## Resolve ownership first

Check the task record, launch receipt and current owner. Use the first applicable action.

- If running or waiting for input, continue with the existing owner. Pass the answer or report the pending decision. Never dispatch a second coordinator.
- If ownership or delivery is uncertain, reconcile the receipt and live session before any retry. A missing reply is insufficient evidence of termination.
- For acceptance or delivery alone, use the corresponding [resume step](SKILL.md) without launching.
- If never started or confirmed stopped with implementation outstanding, launch one fresh chat. For recovery retain the original workspace, branch, review baseline, task record and prior worker locations. Reconcile surviving workers before assigning work.

## Launch once

Resolve provider, model ID and reasoning effort from current-session metadata or visible controls. Include missing values in the approval question. Never guess or downgrade. In Orca follow `orca-cli` and pass the brief as one literal argument to its resolved executable.

```text
agent launch --agent <provider> --worktree path:<absolute-path> --surface chat --model <model-id> --effort <level> --prompt <brief> --json
```

Include only the following in the brief.

- Include the chosen skill name and its verified absolute `SKILL.md` path. Invoke it explicitly or read and follow that file if absent from the chat's skill list. Stop if unavailable. No recursive handoff. Confirm chat surface, workspace, branch, settings and authorization before editing. Stop on a terminal fallback or mismatch. Disclose unverifiable settings.
- Supply requested settings, original review baseline, current HEAD, prior verified SHA if available, explicit base, unrelated changes, scope, mode, accessible spec, ticket and recovery paths, decisions, acceptance criteria, blockers, project guide and delivery authorization. Exclude secrets and transcript history.
- Use the selected skill's entry checks. Preserve the original review baseline and stop on unresolved changes in scope.

Record the operation ID when available, receiving chat handle and delivery status in the task record. Verify the receipt and prompt delivery, report the receiving chat and verified settings, then stop editing in the sender. Launch is not completion.

Retry an uncertain Orca launch only with the original `--retry-launch <operationId>`. If no matching chat can start, provide a copyable brief after ruling out an existing recipient. Never substitute a terminal, a fork with history or the planning chat.
