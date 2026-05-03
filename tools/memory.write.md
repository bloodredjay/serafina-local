---
kind: tool
name: memory.write
description: Persist a JSON value to a named slice of state.
input_schema:
  type: object
  required: [key, value]
  properties:
    key:
      type: string
      description: One of the state names declared in state/*.schema.md.
    value:
      description: Value to persist. Must validate against the state's schema.
    merge:
      type: boolean
      default: false
      description: If true, deep-merge into existing object/array instead of replacing.
output_schema:
  type: object
  required: [ok]
  properties:
    ok: { type: boolean }
bindings:
  filesystem: |
    Resolve `key` to state/<key>.json. Validate `value` against the schema in
    state/<key>.schema.md. If valid, write the JSON (overwriting unless `merge`).
  mcp: serafina/memory.write
  stub: { "ok": true }
---

# memory.write

Generic setter. Prefer specific tools (`ritual.upsert`, `conversation.append`)
when they exist.
