# Ed's environment and daily review

The facts of Ed's own setup that the kit's files refer to by path. The kit says what each is for: [`claude/SETUP.md`](../claude/SETUP.md) (the environment), [`claude/IMPROVEMENT.md`](../claude/IMPROVEMENT.md) (the daily review). Ed works with each coordinator directly in its session; there is no questions page any more (Ed, 2026-12-07).

## The questions page (retired 2026-12-07)

- **Link:** https://claude.ai/artifact/FoSoRQxMVh8cZocFpMP6KW, artifact id `77dc0e00-9f35-45ee-af49-0632428ebbf5`.
- Frozen with a *retired* banner; nothing writes to it. The old forwarding links, https://edsaperia.github.io/dev-ops/q/ (from `q/index.html` at the repository root) and its copy at https://edsaperia.github.io/dev-ops/owner/q/ ([`q/index.html`](q/index.html)), still lead to it. What it was is in [`claude/QUESTIONS-PAGE.md`](../claude/QUESTIONS-PAGE.md), and its publishing history is in git.

## Environment variables (the cloud environment's settings)

`QUESTIONS_PAGE_IDS`, `QUESTIONS_RULES_REPO` and `CLAUDE_CODE_PLUGIN_DIRS` served only the page-contract mod, which is removed with the page. `QUESTIONS_PAGE_IDS` and `QUESTIONS_RULES_REPO` were unset on 2026-12-07 (Ed approved in the dev-ops session). `CLAUDE_CODE_PLUGIN_DIRS` cannot be changed from a session; it is harmless, since a project's leftover copy of the mod does nothing without `QUESTIONS_PAGE_IDS`, and Ed can remove it in the environment's Settings whenever convenient. Their old values are in git history. The environment now needs no variables of the kit's own.

## GitHub

- Ed's account `edsaperia`; this kit lives at [edsaperia/dev-ops](https://github.com/edsaperia/dev-ops) (public, so a session limited to another organisation can clone it).
- The workflow lines a new owner would change are marked `# owner:` in `.github/workflows/claude-builder.yml`, `.github/workflows/claude.yml` and `claude/project-stub.yml`.

## The daily improvement review

- A scheduled Routine, `trig_01UksMf3HSzyjeqkmzKd7JY2`, daily at **07:57 London time**, so the report is waiting when Ed starts. Ed asked for it (Ed, 2026-10-02).
- It is bound to the dev-ops coordinator's session, and reports there; it sends Ed a phone notification (the PushNotification tool) only on days something needs him. Its prompt is in the header of [`IMPROVEMENT-LOG.md`](IMPROVEMENT-LOG.md).
- Its daily numbers come from GitHub, and every project is counted the same way (there are no page numbers any more).
