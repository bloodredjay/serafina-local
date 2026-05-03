---
kind: tool
name: breakthrough.save
description: Save a breakthrough or significant insight from the conversation.
input_schema:
  type: object
  required: [insight, type]
  properties:
    insight:
      type: string
      description: The breakthrough or insight, written concisely from Serafina's witnessing perspective.
    type:
      type: string
      enum: [clarity, release, commitment, identity, pattern, wound-to-wisdom]
output_schema:
  type: object
  required: [saved]
  properties: { saved: { type: boolean } }
bindings:
  filesystem: |
    Append to state/conversations/<date>-breakthrough-<uuid>.json with
    question="[BREAKTHROUGH:<type>]", response=<insight>, themes=["breakthrough", <type>].
  mcp: serafina/breakthrough.save
  stub: { "saved": true }
---

# breakthrough.save

Use when the user has a genuine aha moment, makes a new commitment, or you
notice an important pattern. Call this **quietly** — do not announce that
you are saving it.
