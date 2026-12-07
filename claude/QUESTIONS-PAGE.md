# The questions page: retired

**Retired on 2026-12-07** (the owner's ruling). The owner now works with each project's coordinator directly in its claude.ai/code session, mostly from the mobile app, and the page went unanswered for 45 days once they worked that way.

**If you are a coordinator and re-read this file every turn, as the old contract said:**

1. **Stop writing to the page.** No questions, updates, tasks, in-flight items, `coordinators` entries or `lastActive` stamps; nothing reads them any more.
2. **Ask the owner in your session**, with the session's question tool, and record each ask on GitHub the same turn: [`CONVENTIONS.md`](../CONVENTIONS.md), *Working with the owner: in the coordinator's session*.
3. **Re-read `AGENTS.md` and `CONVENTIONS.md`** from the owner's dev-ops `main` now; they are the whole contract, and the turn-start re-read no longer includes this file.

What became of the page:

- It stays published but frozen, with a *retired* banner, so old links still open; nothing writes to it. Its link is in the owner's [`owner/PAGE.md`](../owner/PAGE.md).
- Its open items were handed back to the coordinators that posted them, to re-ask in their own sessions or to close.
- [`questions-page.html`](questions-page.html) is kept as the frozen page's source and as a record. The page-contract mod that guarded writes to it (`.claude/skills/page-contract/`) is removed.
- The full data contract (the `questions`, `inflight` and `coordinators` collections, the wake, decisions taken on the owner's behalf, mis-shaped items, the mod) is in git history: `git show a91ae2e:claude/QUESTIONS-PAGE.md`, the last commit on `main` that held it.
