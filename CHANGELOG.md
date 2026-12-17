# Changelog

## 1.2.0 (2026-12-17)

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
