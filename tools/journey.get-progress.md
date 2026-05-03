---
kind: tool
name: journey.get-progress
description: Get the user's current stage in the AUREA 8-stage journey.
input_schema:
  type: object
  properties: {}
output_schema:
  type: object
  properties:
    stagesComplete:    { type: integer }
    totalStages:       { type: integer }
    completedModules:  { type: array, items: { type: string } }
    currentModule:     { type: object }
    nextUnlock:        { type: string }
    isFullyComplete:   { type: boolean }
bindings:
  filesystem: |
    Read state/journey-progress.json. Compute against the canonical stage
    list: interview, genius, offer, event, promo, engine, distribute, daily.
  mcp: serafina/journey.get-progress
  stub: { "stagesComplete": 0, "totalStages": 8, "completedModules": [], "isFullyComplete": false }
---

# journey.get-progress

Use when the user asks about their progress, what to work on next, or when
giving stage-appropriate strategic guidance.
