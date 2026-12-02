# CLAUDE.md

Instructions for Claude Code (or any other AI assistant) working in this repo. Read this at the start of every session — the goal is to pick up work correctly without needing the full prior conversation.

## What this is

SkedgeLife is a mobile-first mini-site and scheduling app for independent instructors (yoga teachers to start), built as an npm workspaces monorepo: an Expo app, a Next.js public site (not yet built), a shared `packages/` layer, and a local-first Supabase backend. See [README.md](README.md) for the product, and [docs/](docs/) for the full plan.

## Shared rules

The general working rules for the user's personal projects (pull requests, planning, docs system, security, model selection) live in a private repo, [workbench/rules](https://github.com/Unionindesign/workbench/blob/main/rules/). Local sessions load them through `~/Projects/CLAUDE.md`. This repo's rules below add to them and win where they disagree.

**Essentials, for sessions that can't see workbench** (Claude Code on the web or phone only sees this repo): one feature branch and one PR per piece of work, never code straight to `main`; small docs updates go straight to `main` when the user asks; for features and milestones, an uncommitted plan the user approves first; run CI's checks locally before pushing; the security rules below.

## Where things live

Check these before starting anything. Most "is this decided yet / has this been done" questions are already answered here:

- **[GitHub issues & milestones](https://github.com/Unionindesign/SkedgeLife/issues)**: what to build, and in what order.
- **[Personal projects board](https://github.com/users/Unionindesign/projects/1)**: every task, including things that need the user (accounts, decisions, `npx supabase db push` after a merge), labelled **Who = Me**. `docs/TODO.md` is retired and points there.
- **Merged PRs and `git log`**: what was done. `docs/CHANGELOG.md` is retired (history only, up to 2026-10-18).
- **[docs/DECISIONS.md](docs/DECISIONS.md)**: decisions made and why. Check here before treating an open question as unresolved.
- **[docs/rules/](docs/rules/)**: this repo's working rules, linked below. When something here starts needing more than a couple of sentences, move it into a rule file instead of letting this file grow.

## Start of a new session

The shared steps (git status, open PRs, recent merges, the board's SkedgeLife items), then pick up the next issue or ask the user which one. If a PR is already open, that's the work in progress: start something new on top of it only as a deliberate stack.

## Working rules (this repo)

- **[docs/rules/pull-requests.md](docs/rules/pull-requests.md)**: the checks to run before pushing, and the PR description.
- **[docs/rules/milestones.md](docs/rules/milestones.md)**: what a plan here covers, and the "on the phone" checklist.
- **[docs/rules/time.md](docs/rules/time.md)**: UTC `timestamptz` for moments, an IANA zone on every event, ISO 8601 with `Z` on the wire, local display only at the edge.
- **[docs/rules/database.md](docs/rules/database.md)**: migrations, row-level security, where queries live, and leaving the hosted project to the user.
- **[docs/rules/code.md](docs/rules/code.md)**: patterns already used in the mobile app.

## Security (non-negotiable)

- Never paste the Supabase DB password or secret key into chat, ever.
- Keys live only in untracked `.env` files — check `.gitignore` covers them before committing anything env-shaped.
- The app uses only the **publishable** Supabase key, never the secret key.
- Don't read `supabase/.env.local`. Don't connect the Supabase GitHub integration.
- `supabase/seed.sql` has a fake login with a known password — it must never reach the hosted project.
- Never run `npm audit fix --force` (it downgrades Expo packages).
- Any test run or build must point at the local Supabase instance, so test accounts never hit hosted.

## Attribution

Commit messages and PR descriptions end with the attribution lines given in the system reminder for the current session. They vary by which model is active — don't hardcode a specific model name.
