---
kind: state
name: streaks
storage: file
path: state/streaks.json
schema:
  type: object
  description: Free-form per-habit streak data, keyed by habit id.
  additionalProperties:
    type: object
    properties:
      currentStreak: { type: integer }
      longestStreak: { type: integer }
      lastDate:      { type: string, format: date }
---

# streaks

Per-habit streak counters.
