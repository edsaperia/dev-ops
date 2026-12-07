# Dev-ops register: work left undone, and when to do it

Each entry: the item, why it waits, the condition to act (checkable without judgement), and where. Re-read at the end of every task: condition met and trivial, do it; met and not trivial, offer it to Ed; not met, leave it.

| Item | Why it waits | Condition to act | Where |
|---|---|---|---|
| Apply "The deploy never queues behind PR checks" to mergetournament's workflows | Its coordinator sleeps by Ed's choice; nothing runs there now, so nothing queues | Ed sends mergetournament's coordinator (session_01Dq6CRUAYmqDd8rbetqudCg) a message, waking it | `mergetournament/.github/workflows/`, by Ed's word to merge in that session |
| Review the subagent model (owner/PROFILE.md: Opus 5.5) and put the choice to Ed | Ed keeps Opus 5.5 by name as the best balance of quality and cost; a newer Opus may not be (Ed, 2026-10-03). The helper-agent setting accepts only "opus" (no pinned version), which follows the newest Opus, so a release changes what helpers run on: do this review the day the condition is met | A Claude model newer than Opus 5.5 is listed by the Models API or offered in Claude Code | `owner/PROFILE.md`, *Subagents*, by a question in the dev-ops coordinator's session |
