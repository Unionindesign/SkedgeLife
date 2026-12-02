# Planning and larger tasks: this repo

Linked from [CLAUDE.md](../../CLAUDE.md). The workflow (an uncommitted plan the user reviews, then on greenlight one feature branch and one PR with everything) is shared: [workbench rules/planning.md](https://github.com/Unionindesign/workbench/blob/main/rules/planning.md). This file adds what's specific to SkedgeLife. The user hands over large, end-to-end tasks (planning, database, backend, frontend, docs) rather than small slices.

## What a plan here covers

Written as `docs/plans/<date>-<topic>.md`, uncommitted until approved:

- Scope issue by issue, and what's out of scope.
- Schema changes (migrations, row-level security), `packages/data` changes, and screens.
- The test plan, including what has to be checked on a phone.
- Decisions the user needs to make, each with a recommendation. Stop and ask on pricing, product scope, privacy and vendors.

## On the branch

Migrations, `packages/data`, screens, and docs (decisions, README, `docs/dev/`). Tasks for the user (accounts, dashboard settings, `npx supabase db push`) go on the board as **Who = Me** items, not in a file.

## The PR

Besides the shared contents, include an **"on the phone" checklist** for what the browser can't cover (gestures, camera and photo pickers, PDF and printing, maps), so review is a few minutes of tapping through. Finish with anything the user must do after merging (for example `npx supabase db push`).
