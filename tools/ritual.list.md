---
kind: tool
name: ritual.list
description: Look up recent morning/evening ritual entries.
input_schema:
  type: object
  properties:
    limit:
      type: integer
      minimum: 1
      maximum: 30
      default: 7
output_schema:
  type: array
  items:
    type: object
    properties:
      date:      { type: string, format: date }
      focus:     { type: string }
      wins:      { type: string }
      proud:     { type: string }
      release:   { type: string }
      tomorrow:  { type: string }
      energy:    { type: integer }
      alignment: { type: integer }
      momentum:  { type: integer }
bindings:
  filesystem: |
    Read state/rituals/*.json, sort by date descending, take first `limit`.
  mcp: serafina/ritual.list
  stub: []
---

# ritual.list

Use when the user asks about their journey, patterns, recent wins, what
they've been releasing, or how they've been feeling.
