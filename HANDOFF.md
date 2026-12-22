# Handoff — 2026-12-22 — main — full wrap — written by Claude Code

## Verify first
This note is a hint, not a fact. Before acting on it, check it against fresh output:
- Run `git log --oneline -3`: the latest release commit should be 1.3.0.
- Run `git status`. Uncommitted when written: none.
- Tests when written: `claude plugin validate .` passes with two expected warnings (no icon, root
  `CLAUDE.md`). There is no test suite.
- Any path, function or command named below: confirm it exists before relying on it.

## Resume here
Run `/wrap` in a repo whose tests already passed this session and check that step 1 reuses the
result instead of running them again (new in 1.2.2).

## Deferred
- Plugin icon (validator ICON_MISSING): optional, 512 to 2048 px square PNG.

## Decisions and why
- Claude Code only from 1.3.0: Codex has its own separate wrap plugin, and installing both there was
  confusing. Do not add Codex manifests back.
- `$ARGUMENTS` appears exactly once in the skill: Claude Code substitutes every occurrence. Settled.
- Handoff mode does not commit or push: no red commits on main; work stays on disk. Settled.
- Note and memory sync run before the commit: 1.0.0 wrote the note after the push. Settled.
- `CLAUDE.md` at the repo root is for working on this repo; the validator warns it isn't loaded for
  plugin users, which is intended. Ignore that warning.
- Releases go straight to `main`: the user's choice for this repo.

## Tried and rejected
- `/plugin marketplace update` in the desktop app: doesn't work there; use the shell commands in
  the README's "Getting the new version".

## Next session
Claude Code at medium effort.
