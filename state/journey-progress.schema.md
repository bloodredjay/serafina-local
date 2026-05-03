---
kind: state
name: journey-progress
storage: file
path: state/journey-progress.json
schema:
  type: object
  properties:
    completedSteps:
      type: array
      items:
        type: string
        enum: [interview, genius, offer, event, promo, engine, distribute, daily]
    updatedAt: { type: string, format: date-time }
---

# journey-progress

Tracks which of the 8 AUREA stages the user has completed.
