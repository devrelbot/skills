# A setup skill

There is no `/setup` skill that asks questions and writes per-repo config.

## Why this is out of scope

None of these skills has anything to configure: each one calls a public URL and reads the answer. A setup step would only add a thing to run and keep correct. If a future skill truly needs per-repo settings, this decision gets revisited for that skill alone.
