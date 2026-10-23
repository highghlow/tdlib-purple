# Project Context

## Identity

- **Name:** Telegram for Purple (repo `adrighem/tdlib-purple`).
- **What:** libpurple protocol plugin for Telegram built on TDLib. Runs in
  Pidgin, Finch, BitlBee, and other Purple 2 clients. Purple 3 is a
  developer preview.
- **Lineage:** Fork of `ars3niy/tdlib-purple` (Arseniy Lartsev). Upstream
  history reconciled with an `ours` merge on 2026-09-12; the fork is now the
  maintained line. Not related to the older `majn/telegram-purple` (tgl),
  which Telegram's servers no longer accept.
- **Stable identifiers:** Package and library keep `tdlib-purple`; protocol
  ID stays `telegram-tdlib` so existing accounts survive upgrades. Never
  rename these.

## Priorities (in order)

1. **Login works.** Authentication, onboarding, and session recovery are the
   top support driver. Regressions here block every user.
2. **No data loss.** Contacts, history, and group membership must never be
   deleted as a side effect (see ISSUE:27, PR:25).
3. **Client compatibility.** Respect libpurple abstractions
   (`PurpleEventLoopUiOps`, request UI ops) so headless and non-GLib clients
   such as BitlBee keep working (see ISSUE:26, PR:31).
4. **TDLib currency.** Track TDLib releases; the pinned submodule is the
   supported baseline. Old TDLib means Telegram eventually rejects the client.
5. **Reproducible releases.** release-please, signed APT repository, five
   Linux packages plus complete source archive.
6. **Purple 3 parity.** Important but behind Purple 2 stability.

## Scope Boundaries

- **In:** Purple 2 plugin, Purple 3 preview, packaging for listed distros,
  Nix, Windows cross build docs.
- **Out:** Voice and video calls in project packages, Telegram admin
  features (topic management, notification settings), support for other
  Telegram plugins.
- **Credentials:** The maintained API ID and hash are public by design.
  Never commit login codes, sessions, or auth data.

## Tone

- Friendly, concise, thankful. Assume good faith.
- Explain the cause in one or two sentences, then give numbered steps.
- Remind reporters that debug logs can contain names, numbers, and message
  text, and ask them to redact before posting.
- Credit contributors by GitHub username in changelogs and replies.
