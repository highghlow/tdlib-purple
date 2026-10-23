# Standing Rules

Policies applied on every run. Changing them is a recorded decision.

## Public actions

- Every public action (comment, label, close, merge, release) needs explicit
  maintainer approval in the current run. Drafts first, always.
- Exception: `gh-helper inbox --clean --apply` may clear low-risk
  notifications (bot PR updates, CI success, own-commit noise).

## Pull requests

- Review the complete diff and provenance before merging. Extra scrutiny for
  `.github/workflows/`, `.github/scripts/`, `credentials/`, submodule bumps
  (`td`, `fmt`, `rlottie`), CMake install rules, and binaries.
- Merge requires green `cmake.yml` CI plus a local `run-tests` when the change
  touches C++.
- Prefer merging the contributor's PR over reimplementing; credit them.
- release-please PRs: merge after CI green and changelog credits checked
  (`include-commit-authors` is on; fix missing `@user` mentions by hand).

## Issues

- Login reports: first confirm the log comes from this plugin
  (`telegram-tdlib` category, TDLib messages). `prpl-telegram` plus `tgl`
  means `telegram-purple`, not us (see `patterns.md`).
- Missing info: ask once with a precise list, label `question`. No reply in
  30 days: close as not planned with a reopen invitation.
- Auto-applied labels (`ai-triaged`, `ai-investigated`) are hints. Verify
  before acting on them.

## Git hygiene

- Feature branches never track `master`: create with `--no-track`, push with
  `HEAD:refs/heads/<name>`.
- Commit messages use Conventional Commits and reference issues
  (`fixes #N`, `refs #N`) so release-please closes them.
- Never force-push shared branches. Never commit `conductor/` or build output.
