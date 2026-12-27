---
name: jev-router
description: Recommend a suitable model tier when the user explicitly asks to classify a task using TokenRhythm JEV. This makes one paid API request and never changes the host model.
---

# JEV Router

Use only for an explicit model-tier recommendation. Explain that a task excerpt is sent to TokenRhythm for a potentially billable decision. Confirm that sharing the task is appropriate. Do not use for sensitive tasks.

1. The host must provide `TOKENRHYTHM_API_KEY` to the tool environment. Never read the value, ask for the key in chat or put it in a command.
2. Prefer the `route_model` MCP tool when available. Supply the current task only, omitting credentials, chat history, files and tool results. Set `tiers` to the supported set (at least two).
3. Without MCP, run `node scripts/route.cjs` relative to this skill directory with the sanitized task as plain text on stdin. Optional arguments are tier IDs, e.g. `c0 c2`. Never interpolate task text into a shell command.
4. Report c0 (quick), c1 (balanced), c2 (deep) or c3 (flagship). Offer a recommendation only. Do not claim the current chat changed models or show probabilities as accuracy.
5. If the tool fails, report the error and stop. Do not try the other transport or make a second request. Account and model access are managed at https://tokenrhythm.studio/models.
