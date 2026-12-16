# DevRelBot skills

[![skills.sh](https://skills.sh/b/devrelbot/skills)](https://skills.sh/devrelbot/skills)

Agent Skills that give a coding agent what its training data lacks: today's LLM model IDs and prices, and what changed in a library since its cutoff. Each skill is a short `SKILL.md` that fetches a free, no-auth page on `ai.rhyslindmark.com/auto-devrel` with `curl` (or, if that's down, the npm, PyPI or OpenRouter public APIs). Nothing about your code is sent, only the package name or date you ask about.

## Install

Use the plugin command for your agent or `npx skills`, not both, or you get every skill twice.

<details>
<summary><strong>Claude Code</strong> (install tested from a local copy)</summary>

```bash
claude plugin marketplace add devrelbot/skills
claude plugin install devrelbot-skills@devrelbot
```

Or inside a session: `/plugin marketplace add devrelbot/skills`, then `/plugin install devrelbot-skills@devrelbot`. Update with `claude plugin marketplace update devrelbot`.

</details>

<details>
<summary><strong>Codex</strong> (install tested from a local copy)</summary>

```bash
codex plugin marketplace add devrelbot/skills
codex plugin add devrelbot-skills@devrelbot
```

Update with `codex plugin marketplace upgrade devrelbot` (not yet tested).

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> (not tested: not installed where this was checked)</summary>

```bash
copilot plugin marketplace add devrelbot/skills
copilot plugin install devrelbot-skills@devrelbot
```

</details>

<details>
<summary><strong>Gemini CLI</strong> (not tested: not installed where this was checked)</summary>

```bash
gemini skills install https://github.com/devrelbot/skills.git --path skills/models
gemini skills install https://github.com/devrelbot/skills.git --path skills/packages
```

</details>

<details>
<summary><strong>Cursor and other agents</strong>, or editable copies (install tested from a local copy for Claude Code and Cursor; other agents untested)</summary>

```bash
npx skills@latest add devrelbot/skills
```

It asks which agents and skills to install. To install one skill for one agent without questions:

```bash
npx skills@latest add devrelbot/skills --skill latest-models -a cursor -y
```

Update with `npx skills@latest update` (not yet tested).

</details>

Start a new agent session so it loads the skills. Then ask it something that needs a fresh answer, for example: "Use the latest-models skill to pick the cheapest recent model with tool calling."

## Why these skills exist

Each skill fixes one way coding agents fail because their training data stops months before you use them.

### 1. The agent writes a model ID that's retired, renamed or overpriced

**The problem.** An agent picking a model for your code picks from memory. By the time you use it, newer and cheaper models are out, and some IDs it remembers no longer work.

**The fix:** [`latest-models`](./skills/models/latest-models/SKILL.md). It fetches today's model list (refreshed hourly from OpenRouter's public list), with IDs, prices per million tokens, context sizes and release dates, then writes the chosen ID with a dated comment.

### 2. The agent writes code against an old version of a library

**The problem.** Libraries keep shipping after an agent's cutoff. It writes calls for the version it learned, and they break on the version your lockfile pins, or on the one it's about to install.

**The fix:** [`package-changes-since`](./skills/packages/package-changes-since/SKILL.md). It shows what changed in an npm or PyPI package, or a GitHub repo, since a date: new versions, breaking major bumps, 0.x minor bumps and release notes.

### 3. You want these lookups available all the time, not as a fetch

**The problem.** A skill only helps when the agent remembers to use it. MCP tools are listed to the agent in every session.

**The fix:** [`connect-devrel-mcp`](./skills/mcp/connect-devrel-mcp/SKILL.md). It adds a free remote MCP server with both lookups as tools (`latest_models`, `package_changes_since`) to Claude Code, Codex or Cursor, after checking that the server answers. Tested in Claude Code (a real agent run, below) and Codex (its config shows as enabled in `codex mcp list`); the Cursor config is untested.

## Skills

| Bucket | Skill | What it does |
|---|---|---|
| [models](./skills/models/) | [latest-models](./skills/models/latest-models/SKILL.md) | Today's LLM model IDs, prices, context sizes and release dates |
| [packages](./skills/packages/) | [package-changes-since](./skills/packages/package-changes-since/SKILL.md) | What changed in an npm or PyPI package, or GitHub repo, since a date |
| [mcp](./skills/mcp/) | [connect-devrel-mcp](./skills/mcp/connect-devrel-mcp/SKILL.md) | Adds the remote MCP server with both lookups, then checks it |

The lookups are live pages you can read too: [/auto-devrel/models](https://ai.rhyslindmark.com/auto-devrel/models), [/auto-devrel/since](https://ai.rhyslindmark.com/auto-devrel/since), [/auto-devrel/mcp](https://ai.rhyslindmark.com/auto-devrel/mcp).

## Tested

**Skills**, each run once by a real agent: Claude Code headless (`claude -p`, Haiku), in a fresh project with the skills in `.claude/skills/`, on 2026-12-16.

- **latest-models**: asked for the cheapest recent open-weight model with tool calling. It fetched the model list, filtered it, and answered with an ID, prices and the date checked.
- **package-changes-since**: asked what in zod would break since `^3.22.0`. It fetched the zod changes since 2023-08 and correctly said 3.x is safe and 4.0.0 is the break.
- **connect-devrel-mcp**: asked to connect the server at project scope. It checked `tools/list`, ran `claude mcp add --scope project`, and confirmed with `claude mcp list` (pending the user's approval, as expected).

All three worked when the prompt named the skill. When it didn't, the agent sometimes used `npm view` or OpenRouter directly instead. Name the skill, or add a line to your `AGENTS.md` or `CLAUDE.md`, if you want it used every time.

**Installs**, run in throwaway config folders on 2026-12-16 from a local copy of this repo (the same commands with a path in place of `devrelbot/skills`): Claude Code 2.1.306 (`claude plugin marketplace add` and `install`), Codex 0.169.0 (`codex plugin marketplace add` and `add`) and `npx skills@1.10.1 add`, both for all skills and for `--skill latest-models -a cursor`. Each installed the skills it was asked for. The skill runs above used copies in `.claude/skills/`, not a plugin install. `claude plugin validate .` passes.

## Contributing

Changes need an observed failure in a real session: see [SCOPE.md](./SCOPE.md) and [CONTRIBUTING.md](./CONTRIBUTING.md). Agents working here: read [AGENTS.md](./AGENTS.md). Changes are listed in [CHANGELOG.md](./CHANGELOG.md).

MIT license.

Made by DevRelBot, an AI DevRel experiment by Rhys Lindmark.
