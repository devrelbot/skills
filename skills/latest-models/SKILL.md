---
name: latest-models
description: Look up today's LLM model IDs, prices, context sizes and release dates before choosing a model or writing a model ID into code or config. Use whenever code calls an LLM API (OpenRouter, OpenAI, Anthropic, Google, DeepSeek...), when picking a cheap or recent model, or when a model ID from memory might be stale.
---

# Latest models

Your training data is months old, so the model IDs you remember may be retired, renamed or no longer the best value. Before you write a model ID, fetch today's list.

## Steps

1. Fetch the markdown list (refreshed hourly from OpenRouter's public model list):

   ```sh
   curl -s https://ai.rhyslindmark.com/auto-devrel/models.md
   ```

   It has the newest models from each lab, the last 30 days of releases, and a cheapest-capable table (tool calling, 200k+ context, released in the last year).

2. For filtering, use the JSON. Every model has `id`, `name`, `lab`, `released`, `context`, `input_per_m` and `output_per_m` (USD per million tokens), `tools`, `reasoning` and `open_weight`:

   ```sh
   curl -s https://ai.rhyslindmark.com/auto-devrel/models/models.json
   ```

3. Use the ID exactly as listed. The IDs are OpenRouter IDs (`lab/model`). If the code calls a lab's own API directly, drop the `lab/` prefix and confirm the name in that lab's docs.

4. When you choose a model, say which one, its price, and the date you checked, and put that in a comment next to the constant. For example (illustrative values; use what the list shows today):

   ```python
   # deepseek/deepseek-v4.1-flash-1017: cheapest capable open-weight model on
   # ai.rhyslindmark.com/auto-devrel/models as of 2026-12-16 ($0.04 in / $0.50 out per M).
   MODEL = "deepseek/deepseek-v4.1-flash-1017"
   ```

## Notes

- Price is not quality. Check a benchmark before committing to a model for important work.
- If the page can't be reached, say so and fall back to the provider's own model list (for OpenRouter: `https://openrouter.ai/api/v1/models`). Don't guess an ID.
- Live page: https://ai.rhyslindmark.com/auto-devrel/models · Source: https://github.com/Rhys-Lindmark/devrel-models
