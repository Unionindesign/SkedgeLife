# Rules

Binding conventions for SkedgeLife, linked from [CLAUDE.md](../../CLAUDE.md). Plans in `docs/plans/` describe what we intend to build; rules describe how everything must be built. When a rule changes, edit it here, and log it in `docs/DECISIONS.md` if it reverses an earlier decision.

When existing code breaks a rule, the rule lists it under "Known gaps", and an issue tracks the fix.

The general rules shared by all of the user's personal projects (pull requests, planning, docs system, security, model selection) are in a private repo: [workbench/rules](https://github.com/Unionindesign/workbench/blob/main/rules/). The rules here add to them and win where they disagree.

| Rule | Summary |
|---|---|
| [Pull requests](pull-requests.md) | Checks to run before pushing, the PR description, after a merge. |
| [Planning and larger tasks](milestones.md) | What a plan covers here, and the "on the phone" checklist. |
| [Time](time.md) | UTC `timestamptz` for moments, an IANA zone on every event, ISO 8601 on the wire, local display. |
| [Database](database.md) | Migrations, row-level security, queries in `packages/data`, hosted project left to the user. |
| [Code](code.md) | Patterns already used in the mobile app. |
