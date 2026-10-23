# ISSUE:33 · API_64BIT_LOGIN_APP_OUTDATED with +888 number

- **Status:** Closed 2026-10-23, `invalid`, not planned.
- **Evidence:** `prpl-telegram: tgl requests user input`; this plugin logs as
  `telegram-tdlib` (`config.cpp.in`) and has no tgl code.
- **Answer given:** Remove `telegram-purple`, install tdlib-purple, create a
  new account with the Telegram (tdlib) protocol. Reopen with
  `telegram-tdlib` log lines if it still fails.
- **Reopen trigger:** A log showing `telegram-tdlib` with +888 failure would
  be a real Fragment-number bug.
