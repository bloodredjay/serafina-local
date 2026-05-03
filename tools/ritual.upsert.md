---
kind: tool
name: ritual.upsert
description: Create or update today's ritual entry.
input_schema:
  type: object
  required: [date]
  properties:
    date:      { type: string, format: date }
    focus:     { type: string }
    wins:      { type: string }
    proud:     { type: string }
    release:   { type: string }
    tomorrow:  { type: string }
    energy:    { type: integer, minimum: 1, maximum: 10 }
    alignment: { type: integer, minimum: 1, maximum: 10 }
    momentum:  { type: integer, minimum: 1, maximum: 10 }
output_schema:
  type: object
  required: [ok]
  properties: { ok: { type: boolean } }
bindings:
  filesystem: write state/rituals/<date>.json
  mcp: serafina/ritual.upsert
  stub: { "ok": true }
---

# ritual.upsert

Save the user's daily reflection. One entry per date.
