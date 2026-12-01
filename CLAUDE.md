See [`AGENTS.md`](AGENTS.md) — the procedural checklist for logging format, the
dashboard-sync requirements, and the gym-comparability rule for PRs applies to
every agent maintaining this repo, Claude included. Read it before making any
edit.

Claude-specific note: there is **no** Claude Artifact for this repo. The only
live dashboard is `dashboard.html` on GitHub Pages, which deploys from `main`.
Keep `dashboard.html` fully synced (`AGENTS.md` §5) and push to `main` — don't
call the `Artifact` tool or publish the dashboard anywhere else.

**Always work on `main`, never a branch.** The user has explicitly said every
change must go straight to `main` (commit + `git push origin main`) so the
GitHub Pages dashboard updates seamlessly — no feature branches, no pull
requests, no asking. This holds even if a cloud session is pre-configured
with a `claude/...` working branch: check out `main` and push there.
