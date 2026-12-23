---
description: Git workflow rules for DocuMe — commits, force-push, releases
---

# Git Workflow Rules

- **§8.1 [CONVENTION]** Interactive work goes on a branch and merges to `main` by pull request. Only the autonomous loop commits to `main` directly. Messages are descriptive and prefixed with the milestone or area, e.g. `M2: publish pipeline — upsert + attachment hashing` or `Release: v0.3.1, ...`.
- **§8.2 [ENFORCED — loop-settings deny + protocol]** NEVER force-push or rewrite history. The deny list and hook in `tools/loop/loop-settings.json` cover loop runs only; in any other session nothing stops you but this rule.
- **§8.3 [CONVENTION]** Never commit red builds: `dotnet build` + `dotnet test` green before every commit (iteration protocol; MTK verification-before-completion).
- **§8.4 [CONVENTION]** Branch names for PR flows use slash grouping: `docs/loop-<date>`, `docs/processes-<date>`, `docs/feedback-<date>`, `docs/refresh-<date>`, `docs/sync` (`PLAN.md` §6.3, §9, §10; coding guidelines "Git branch naming").
- **§8.5 [ENFORCED — `release.yml`]** A release is one commit on `main` that bumps `<Version>` in `Directory.Build.props`, `version` in `plugin/.claude-plugin/plugin.json` and the `ref` in `plugin/README.md`, with a `CHANGELOG.md` heading for that version; then a `vX.Y.Z` tag, pushed by a human or on their request. nuget.org uses trusted publishing (`NuGet/login`, OIDC, secret `NUGET_USER` is the account name): no API key is stored, so do not add one. The nuget.org policy names this repository and the file `release.yml`; renaming either breaks the release.
