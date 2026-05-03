---
kind: state
name: user-baselines
storage: file
path: state/user-baselines.json
schema:
  type: object
  properties:
    joinedAt:           { type: string, format: date-time }
    firstRitualDate:    { type: string, format: date }
    firstEnergyAvg:     { type: integer }
    firstAlignmentAvg:  { type: integer }
    firstMomentumAvg:   { type: integer }
---

# user-baselines

Anchors gap-vs-gain measurement back to a starting baseline.
