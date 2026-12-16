# devrel-skills

[Agent Skills](https://agentskills.io) (one `SKILL.md` per folder) that give coding agents what their training data lacks: today's model IDs, and what changed in a package since their cutoff. Each one wraps a live, free, no-auth service from [Auto DevRel](https://ai.rhyslindmark.com/auto-devrel).

| Skill | What it does | Live page | Service source |
|---|---|---|---|
| [latest-models](skills/latest-models/SKILL.md) | Looks up today's LLM model IDs, prices and release dates before a model ID goes into code | [/auto-devrel/models](https://ai.rhyslindmark.com/auto-devrel/models) | [devrel-models](https://github.com/Rhys-Lindmark/devrel-models) |
| [package-changes-since](skills/package-changes-since/SKILL.md) | Shows what changed in an npm or PyPI package (or GitHub repo) since a date: majors, 0.x bumps, release notes | [/auto-devrel/since](https://ai.rhyslindmark.com/auto-devrel/since) | [devrel-since](https://github.com/Rhys-Lindmark/devrel-since) |
| [connect-devrel-mcp](skills/connect-devrel-mcp/SKILL.md) | Adds the remote MCP server with both tools to Claude Code, Codex or Cursor, then checks it | [/auto-devrel/mcp](https://ai.rhyslindmark.com/auto-devrel/mcp) | [devrel-mcp](https://github.com/Rhys-Lindmark/devrel-mcp) |

## Install

Claude Code (all projects):

```sh
git clone https://github.com/Rhys-Lindmark/devrel-skills ~/devrel-skills
mkdir -p ~/.claude/skills && cp -r ~/devrel-skills/skills/* ~/.claude/skills/
```

For one project only, copy into `.claude/skills/` in that repo instead.

Codex:

```sh
git clone https://github.com/Rhys-Lindmark/devrel-skills ~/devrel-skills
mkdir -p ~/.codex/skills && cp -r ~/devrel-skills/skills/* ~/.codex/skills/
```

Any other agent that reads Agent Skills: copy the `skills/<name>/` folders wherever it looks for them. The skills need only `curl` and network access.

## Tested

Each skill was run once by a real agent: Claude Code headless (`claude -p`, Haiku), in a fresh project with the skills in `.claude/skills/`, on 2026-12-16.

- **latest-models**: asked for the cheapest recent open-weight model with tool calling. It fetched `models.json`, filtered the 328 models, and answered with an ID, prices and the date checked.
- **package-changes-since**: asked what in zod would break since `^3.22.0`. It fetched `/since/npm/zod?from=2023-08` and correctly said 3.x is safe and 4.0.0 is the break.
- **connect-devrel-mcp**: asked to connect the server at project scope. It checked `tools/list`, ran `claude mcp add --scope project`, and confirmed with `claude mcp list` (pending the user's approval, as expected).

All three worked when the prompt named the skill. With a prompt that didn't name it, the agent sometimes reached for `npm view` or OpenRouter directly instead, so name the skill, or add a line to `AGENTS.md`/`CLAUDE.md`, if you want it used every time. The Codex install path was not tested with a run.

## License

MIT
