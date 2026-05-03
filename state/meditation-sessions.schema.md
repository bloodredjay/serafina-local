---
kind: state
name: meditation-sessions
storage: folder
path: state/meditation-sessions/
schema:
  type: object
  required: [desiredOutcome]
  properties:
    desiredOutcome: { type: string }
    completedAt:    { type: string, format: date-time }
---

# meditation-sessions

One file per Sacred Emergence meditation. Anchors the emergence-session that
follows.
