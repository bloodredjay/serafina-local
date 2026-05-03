---
kind: tool
name: journey.mark-complete
description: Mark a journey stage as complete for the user.
input_schema:
  type: object
  required: [stage]
  properties:
    stage:
      type: string
      enum: [interview, genius, offer, event, promo, engine, distribute, daily]
output_schema:
  type: object
  required: [ok]
  properties: { ok: { type: boolean } }
bindings:
  filesystem: |
    Add `stage` to state/journey-progress.json `completedSteps` (idempotent).
  mcp: serafina/journey.mark-complete
  stub: { "ok": true }
---

# journey.mark-complete

Idempotent. Safe to call when the user clearly finishes a stage.
