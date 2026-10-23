# Patterns

## Wrong-plugin login reports

- **Signal:** Log category `prpl-telegram`, phrases like `tgl requests user
  input`, `API_64BIT_LOGIN_APP_OUTDATED_<n>`.
- **Cause:** User runs `majn/telegram-purple`, which Telegram no longer
  accepts. Both plugins call themselves "Telegram" in client UIs.
- **Response:** Explain, give uninstall + install + new account steps, close
  as invalid. Seen: ISSUE:33.
- **Prevention:** Issue form asks for the `telegram-tdlib` log lines and
  plugin version.

## Auth and session recovery dominate bug reports

- ISSUE:11, ISSUE:19, ISSUE:33, PR:12, PR:20. Login, API ID errors, remote
  logout, and onboarding restarts are where users get stuck.
- Any change in `td-auth-controller.cpp` or `td-client-auth.cpp` needs
  tests for the restart and recovery paths.

## libpurple abstraction bypasses break non-Pidgin clients

- ISSUE:26 (GLib sources instead of `PurpleEventLoopUiOps`), ISSUE:27 and
  PR:29 (request UI ops assumed present). BitlBee and headless clients
  surface these first.
- Review rule: never assume a GLib main loop or a request UI.

## Destructive contact operations

- PR:24, PR:25, ISSUE:27. Group edits in Purple map to contact deletion on
  Telegram if handled naively. Treat any server-side delete as data loss.

## Auto-triage labels misfire

- ISSUE:33 got `bug`, `authentication`, `phone-number` from automation, but
  was a wrong-plugin report. Verify before trusting labels.
