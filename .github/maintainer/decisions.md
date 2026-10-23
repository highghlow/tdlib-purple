# Decisions

Newest first. Each entry: date, item, decision, reasoning.

## 2026-10-23 · ISSUE:33 closed as invalid (wrong plugin)

- **Decision:** Replied, labelled `invalid`, removed `bug` and `ai-triaged`,
  closed as not planned.
- **Reasoning:** Log lines `prpl-telegram: tgl requests user input` come from
  `telegram-purple` (tgl). This plugin logs as `telegram-tdlib`.
  `API_64BIT_LOGIN_APP_OUTDATED_*` is Telegram rejecting that dead client.
  +888 Fragment numbers are handled by TDLib (`fragment_prefixes`).
- **Follow-up:** Bug report form that asks for the log category, so this
  class of report is caught at filing time (`work/opportunities.md`).

## 2026-10-23 · Full maintainer state initialised

- **Decision:** Added context, standing rules, config, patterns,
  contributors, notes, work backlog, index, and state.
- **Reasoning:** Earlier runs kept only a decision log and ledger, so every
  run re-derived project priorities and policies from scratch.

## 2026-09-12 · Upstream history reconciled

- **Decision:** Merged `upstream/master` (ars3niy) with strategy `ours`.
- **Reasoning:** Makes GitHub recognise shared ancestry without changing
  the tree. Side effect: about 535 upstream commits now count as reachable
  from `master`, which inflates "commits behind" numbers on stale clones.

## 2026-08-15 · Changelog author credits

- **Decision:** `"include-commit-authors": true` in
  `release-please-config.json`.
- **Reasoning:** Every changelog bullet touched by an external contributor
  must credit their GitHub username. Corrected PR:28 by hand for
  @KnutMann.

## 2026-08-15 · PR:29, PR:30, PR:31 merged (@KnutMann)

- **Decision:** Merged after local build and tests.
- **Reasoning:** PR:31 drives the plugin's GLib context from libpurple's
  event loop, fixing ISSUE:26 for non-GLib clients (BitlBee). PR:29 and
  PR:30 harden request UI ops checks and disconnect cleanup.

## 2026-08-14 · ISSUE:27 fixed in-house

- **Decision:** Restore contact deletion confirmation via
  `purple_request_action`, only when request UI ops exist.
- **Reasoning:** Interactive clients get a safety prompt; headless and
  scripted clients keep working. Covered by `DeleteContactWithPrompt` in
  `test/private-chat-test.cpp`.

## 2026-08-14 · PR:24, PR:25 merged (@KnutMann)

- **Decision:** Merged.
- **Reasoning:** PR:24 stops username lookups when filing a known contact
  into a group (and fixes `purpleBuddyNameToSecretChatId` parsing). PR:25
  only deletes a contact when it is removed from its last group.
