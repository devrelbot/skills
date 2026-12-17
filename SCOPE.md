# Scope

These skills exist to fix specific ways coding agents fail. Each change is judged against the bar below.

## The bar

A change to a skill, or a new skill, needs **both**:

1. **An observed failure.** Something that went wrong in a real agent session: what the agent was asked, what it did, and what it should have done. "It would be nicer if…" doesn't clear this part.
2. **A fit.** It isn't in [`.out-of-scope/`](./.out-of-scope/), and it isn't a config option, a branch for one agent, or a tweak for one person's workflow. Those belong in your own `CLAUDE.md` or `AGENTS.md`, or in a copy you edit (`npx skills add` gives you one).

Size doesn't matter: a one-word fix and a rewrite face the same bar. Reactions and +1 comments don't count toward it.

## What a skill here is

- It either wraps one live, free, no-auth lookup that an agent can't do from memory, or it is a procedure whose effect was measured (with the numbers and limits in the skill).
- Its `SKILL.md` is short enough to read in a minute and needs nothing beyond `curl`, network access and the agent itself. No API keys.
- It has been run by a real agent at least once, and the result is written in the README's "Tested" section.

## Already decided

Each file in [`.out-of-scope/`](./.out-of-scope/) records one rejected idea and why:

- [`api-keys.md`](./.out-of-scope/api-keys.md)
- [`per-repo-setup-skill.md`](./.out-of-scope/per-repo-setup-skill.md)
