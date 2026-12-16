# Skills that need an API key

Every skill here works with no account and no key, so an agent can use it the first time, in any project, without asking the user for a secret.

## Why this is out of scope

A skill that needs a key fails silently for most people who install it, and asking an agent to find or handle a key is a security risk. If a lookup is only possible with a key, it belongs in your own skill, where you control how the key is stored.
