# ISSUE:26 · Scheduling bypasses PurpleEventLoopUiOps

- **Status:** Closed by PR:31 (@KnutMann), released in 2.1.0.
- **Problem:** Plugin attached `GSource`s to GLib's default context. Clients
  that implement `PurpleEventLoopUiOps` without GLib (BitlBee setups) never
  ran them, so the plugin hung silently.
- **Fix:** Plugin GLib context driven from libpurple's event loop
  (`purple2-scheduler.cpp`).
- **Lesson:** See `patterns.md`, libpurple abstraction bypasses.
