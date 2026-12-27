# dev-ops

A kit for running AI coding agents across one person's projects — any model, any repo, with or without the owner's laptop running. Each project has a **coordinator** (a long-lived session that briefs, reviews and merges) and **builders** (one per piece of work, each on its own branch and draft pull request). The owner works with each coordinator directly in its claude.ai/code session, often from the mobile app: the coordinator asks there and records every ask on GitHub, builders wake their coordinator when they finish, and the dev-ops coordinator pokes every coordinator when the shared rules change. There is no questions page any more (retired 2026-12-07). A daily **improvement review** measures the work and changes the method.

The kit is written for any owner. Everything about one particular owner — who they are, their environment, their projects — lives in the [`owner/`](owner/) folder, and the kit refers to it by path; [`owner/README.md`](owner/README.md) says whose this copy's is.

## The kit

- [`AGENTS.md`](AGENTS.md) — how any agent works with the owner. Read first; it sends you to the owner's profile.
- [`CONVENTIONS.md`](CONVENTIONS.md) — the protocol between the owner, coordinators and builders: draft pull requests as the conversation, the comment prefixes, who merges.
- [`claude/QUESTIONS-PAGE.md`](claude/QUESTIONS-PAGE.md) and [`claude/questions-page.html`](claude/questions-page.html) — the retired questions page (2026-12-07), kept as a record and as the frozen page's source.
- [`claude/IMPROVEMENT.md`](claude/IMPROVEMENT.md) — the daily improvement review.
- [`claude/SETUP.md`](claude/SETUP.md) — wiring a project for Claude builders on GitHub Actions (`@claude`) and in cloud sessions, and taking on a project.
- [`.github/workflows/claude-builder.yml`](.github/workflows/claude-builder.yml) — the shared builder workflow each project calls, from a copy of [`claude/project-stub.yml`](claude/project-stub.yml).
- [`.claude/settings.json`](.claude/settings.json) — the standing permissions every project copies.
- [`template/owner/`](template/owner/) — a blank `owner/` folder for a new owner.
- [`tools/laptop-ready.ps1`](tools/laptop-ready.ps1) — a read-only check of a few seconds that the owner's Windows laptop is free for an unattended run: the owner idle, no browser open, CPU quiet. Prints READY or NOT READY with the reasons.

## The owner's folder

- [`owner/README.md`](owner/README.md) — whose it is.
- [`owner/PROFILE.md`](owner/PROFILE.md) — who the owner is and how they like to be worked with; wins over the kit where they differ.
- [`owner/PAGE.md`](owner/PAGE.md) — the environment's values, the daily review's schedule, and the retired questions page's link.
- [`owner/projects.md`](owner/projects.md) — which projects use dev-ops.
- [`owner/REGISTER.md`](owner/REGISTER.md) — dev-ops work left undone, with conditions to act.
- [`owner/IMPROVEMENT-LOG.md`](owner/IMPROVEMENT-LOG.md) — the improvement review's numbers, friction and changes.

`q/index.html` forwards an old link to the owner's questions page, now retired and frozen, so it stays at the root (2026-10-23).

## Setting up for yourself

Instructions for an agent setting this copy of dev-ops up for a new owner, in their own fork or copy of the repository. Do them in order, and ask the new owner for anything only they know.

1. **Delete `owner/` entirely**, and `q/index.html` (or re-point it at the new owner's page if they want a forwarding link). Nothing of the previous owner's should remain.
2. **Copy [`template/owner/`](template/owner/) to `owner/`** and fill it in with the new owner: their name and how they like to work in `PROFILE.md` (go through its suggestions with them), and an empty `projects.md`, `REGISTER.md` and `IMPROVEMENT-LOG.md` ready for rows.
3. **Point the workflows at their copy of dev-ops**: each line marked `# owner:` in [`.github/workflows/claude-builder.yml`](.github/workflows/claude-builder.yml) (the `readers` allow-list default `edsaperia,…` and `repository: edsaperia/dev-ops`), [`.github/workflows/claude.yml`](.github/workflows/claude.yml) and [`claude/project-stub.yml`](claude/project-stub.yml) (`uses: edsaperia/dev-ops/…`) names the previous owner's GitHub account; change it to theirs.
4. **Follow [`claude/SETUP.md`](claude/SETUP.md) for each project** they bring in, which also adds it to `owner/projects.md`.
