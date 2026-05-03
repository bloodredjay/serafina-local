---
kind: state
name: goals
storage: file
path: state/goals.json
schema:
  type: array
  items:
    type: object
    required: [id, title]
    properties:
      id:          { type: string }
      title:       { type: string }
      description: { type: string }
      progress:    { type: integer, minimum: 0, maximum: 100 }
      done:        { type: boolean }
      due:         { type: string, format: date }
---

# goals

Active goals, free-form list.
