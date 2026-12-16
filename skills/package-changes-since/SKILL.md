---
name: package-changes-since
description: Check what changed in an npm or PyPI package (or a GitHub repo) since a date, usually your training cutoff, before writing code against it. Shows new versions, breaking major bumps, 0.x minor bumps and release notes. Use when adding or upgrading a dependency, when an API you remember might have changed, or when code fails against a newer version.
---

# Package changes since

Libraries keep shipping after your training cutoff. Before writing code against a library you learned about in training, check what changed since then.

## Steps

1. Pick the date. Use your training cutoff, or the version date the project pins. `YYYY-MM` and `YYYY-MM-DD` both work, and it defaults to one year ago.

2. Fetch the change summary for the registry:

   ```sh
   curl -s "https://ai.rhyslindmark.com/auto-devrel/since/npm/<package>?from=YYYY-MM"
   curl -s "https://ai.rhyslindmark.com/auto-devrel/since/pypi/<package>?from=YYYY-MM"
   curl -s "https://ai.rhyslindmark.com/auto-devrel/since/github/<owner>/<repo>?from=YYYY-MM"
   ```

   Scoped npm packages work as-is (`/npm/@scope/name`). Add `&format=json` for structured output.

3. Read it in this order:
   - **Breaking bumps** (new majors, and minor bumps on 0.x): open their release notes and look for renamed or removed APIs before writing calls.
   - **Latest version**: compare it to what the project's lockfile pins. Write code for the pinned version, not the latest, unless you're upgrading.
   - **Release notes**: the response includes GitHub release notes when the project publishes them.

4. If a breaking change affects the code you're about to write, say which version introduced it and follow the new API.

## Notes

- Data comes live from the npm and PyPI registries and GitHub release feeds, with no API key. If the service is down, query the registry directly (`https://registry.npmjs.org/<pkg>` or `https://pypi.org/pypi/<pkg>/json`).
- Live page: https://ai.rhyslindmark.com/auto-devrel/since · Source: https://github.com/Rhys-Lindmark/devrel-since
