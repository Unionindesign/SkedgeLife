# Pull requests: this repo's checks

Linked from [CLAUDE.md](../../CLAUDE.md). The general rules (one feature branch and one PR, stacking with care, never pushing code to `main`, small docs straight to `main` when the user says so, commits) are shared across the user's projects: [workbench rules/pull-requests.md](https://github.com/Unionindesign/workbench/blob/main/rules/pull-requests.md). This file adds what's specific to SkedgeLife.

## Stacking

Before #84, PRs #81 and #83 were stacked and merged into each other's branches instead of `main`, which took a catch-up PR to untangle. Say what a PR is stacked on and the merge order, and retarget it to `main` (`gh pr edit <n> --base main`) when the lower one merges.

## Before opening or updating a PR

Run these locally first; don't rely on CI to catch what a minute of local checking would:

- `npm run typecheck` from the repo root (covers all workspaces).
- `npx expo-doctor` from `apps/mobile` when Expo config or dependencies changed.
- `npm run lint`, `npm run format:check` (or `npm run format` to fix), and `npm test`.
- `npm run test:db` when migrations or database functions changed (local Supabase running).
- CI runs all of these on every PR (`.github/workflows/ci.yml`); a red CI run blocks merging. Details in [docs/dev/testing.md](../dev/testing.md).
- Manual verification appropriate to the change: native/web export, and a browser check against the **local** Supabase instance for anything touching data. Any test build's `.env` must point at local, never hosted. This is a hard security rule, not a convenience default.

## PR description

Include: what changed, how it was tested (which of the checks above, and what you verified manually), which issues it closes, and the "on the phone" checklist from [milestones.md](milestones.md). End with the attribution footer from the current session's system reminder.

## After a PR merges

- If it adds migrations, the user runs `npx supabase db push`: add a board item for them (Who = Me), per [database.md](database.md).
- Browser checks with the Playwright tool leave screenshots and logs in its output folder. Clear the `page-*` and `console-*` files there once the PR merges. Where that folder is is set in the shared rules, not here.
