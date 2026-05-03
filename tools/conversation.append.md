---
kind: tool
name: conversation.append
description: Append a new conversation turn to the persisted log.
input_schema:
  type: object
  required: [date, question, response]
  properties:
    date:     { type: string, format: date }
    question: { type: string }
    response: { type: string }
    themes:   { type: array, items: { type: string } }
output_schema:
  type: object
  required: [ok]
  properties: { ok: { type: boolean } }
bindings:
  filesystem: |
    Append a new file at state/conversations/<date>-<uuid>.json with the
    given fields.
  mcp: serafina/conversation.append
  stub: { "ok": true }
---

# conversation.append

Persist Oracle session turns. Optional but recommended — without this, the
agent has no memory across sessions.
