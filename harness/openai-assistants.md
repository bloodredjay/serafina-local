---
kind: harness
name: openai-assistants
binds_tools_via: inline
notes_for_user: |
  Paste the bundled SKILL.md into the Assistant's system instructions.
  Tools must be registered via the function-calling API or the model
  emits inline JSON tool calls.
---

# Harness: OpenAI Assistants / ChatGPT Custom GPTs

## Install

```bash
bin/serafina bundle agent
```

Open the OpenAI Assistants playground (or a Custom GPT config). Paste the
contents of `dist/serafina.SKILL.md` into **Instructions**.

## Tool binding

Two paths:

### A. Function calling (preferred)
Register each tool in `tools/*.md` as a function with the matching
`input_schema`. Implement them server-side reading/writing `state/*.json`.

### B. Inline JSON (fallback)
The bundled prompt instructs the model to emit:

```json
{ "tool": "<name>", "input": {...} }
```

when no function-calling is available. Your wrapper parses this JSON,
executes the tool, and feeds the result back.

## Token budget

`dist/serafina.SKILL.md` is ~25–40k tokens depending on how many skills
are bundled. For tighter contexts, bundle only the skill you want:

```bash
bin/serafina bundle skill soul-interview
```
