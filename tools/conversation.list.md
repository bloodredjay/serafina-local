---
kind: tool
name: conversation.list
description: Look up recent Oracle conversations with Serafina.
input_schema:
  type: object
  properties:
    limit:
      type: integer
      minimum: 1
      maximum: 15
      default: 5
output_schema:
  type: array
  items:
    type: object
    properties:
      date:     { type: string, format: date }
      question: { type: string }
      response: { type: string }
      themes:   { type: array, items: { type: string } }
bindings:
  filesystem: |
    Read state/conversations/*.json, sort by date descending, take first `limit`.
    Filter out entries whose question starts with "[BREAKTHROUGH" unless the
    caller asks for them explicitly.
  mcp: serafina/conversation.list
  stub: []
---

# conversation.list

Use when the user references something said in a past session, or when
looking for patterns in what they've been asking about.
