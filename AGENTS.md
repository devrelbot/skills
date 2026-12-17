# For agents working in this repo

Skills live in bucket folders under `skills/`:

- `models/`: model IDs and prices
- `packages/`: library and package versions
- `mcp/`: connecting the MCP server
- `testing/`: how an agent checks its own work

Rules:

- Every skill in a bucket must be listed in that bucket's `README.md`, in the top-level `README.md`, and in the `skills` array of `.claude-plugin/plugin.json`, with its name linked to its `SKILL.md`.
- Keep each `SKILL.md` short: frontmatter with `name` and `description`, then steps an agent can follow with `curl`. No API keys (see `.out-of-scope/api-keys.md`).
- After touching either manifest, run `claude plugin validate .` and fix what it reports.
- A change needs an observed failure (see `SCOPE.md`). Say what the agent did wrong in the commit message.
- Add a line to `CHANGELOG.md` for every change a user would notice, and bump `version` in both manifests when you do.
- Install commands in the README are ones that were actually run. Don't add an install method you haven't tested; if you can't test it, say so next to it.
- Pushes to this repo are made by DevRelBot through its GitHub App, so commits show as `devrelbot[bot]`.
