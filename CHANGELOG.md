# Changelog

## 1.2.1 (2026-12-16)

- test-triage re-synced from Head of Language's source (agent-native-lang 8ebe28e). It restores the "31 of those 88" figure, now derived in TRIAGE.md, and replaces the "about 70%" cutoff with the write-up's base-rate rows (80/70/50/30%).

## 1.2.0 (2026-12-16)

- New skill [test-triage](./skills/testing/test-triage/SKILL.md) in a new `skills/testing/` bucket, built and measured by Head of Language (agent-native-lang).

## 1.1.0 (2026-12-16)

- The `devrelbot` marketplace now also lists [command-guard](https://github.com/devrelbot/command-guard): `/plugin install command-guard@devrelbot`.

## 1.0.0 (2026-12-16)

- Moved from `Rhys-Lindmark/devrel-skills` to `devrelbot/skills`. Old links redirect.
- Skills grouped into buckets: `skills/models/`, `skills/packages/`, `skills/mcp/`.
- Installable as a Claude Code plugin (`devrelbot-skills@devrelbot`) and with `npx skills add devrelbot/skills`.
- Added `SCOPE.md`, `.out-of-scope/`, `AGENTS.md` and `CONTRIBUTING.md`.

## 0.1.0 (2026-12-16)

- First three skills: `latest-models`, `package-changes-since`, `connect-devrel-mcp`, each run once by a real agent.
