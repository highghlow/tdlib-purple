# Opportunity Backlog

Ranked. Each item: impact, effort, source.

1. **Issue forms** (`.github/ISSUE_TEMPLATE/bug.yml`, `config.yml`).
   Ask for plugin version, client, distro, TDLib version, and redacted
   `telegram-tdlib` log lines; link to "using telegram-purple?" check.
   Impact high (prevents ISSUE:33 class), effort low. Source: ISSUE:33.
2. **SECURITY.md.** Private reporting via GitHub advisories; scope covers
   credential handling and session data. Impact medium, effort low.
3. **Dependabot for GitHub Actions** (`.github/dependabot.yml`, monthly,
   grouped). Keeps workflow actions current. Impact medium, effort low.
4. **README troubleshooting section.** "Outdated app" error, wrong plugin,
   remote logout recovery. Impact medium, effort low.
5. **Split `td-client.cpp`** per `IMPROVEMENT_AND_MODERNIZATION_PLAN.md`.
   Impact high for contributors, effort high.
6. **TDLib bump cadence.** Check TDLib releases monthly; outdated layers
   eventually get rejected server-side. Impact high, effort medium.
7. **Purple 3: contacts and messages.** Moves preview to usable. Impact
   medium, effort high.
