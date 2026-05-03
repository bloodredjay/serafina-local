---
kind: state
name: inspired-actions
storage: folder
path: state/inspired-actions/
schema:
  type: object
  required: [actionText, refinedCommitment]
  properties:
    emergenceSessionId:  { type: string }
    actionText:          { type: string }
    refinedCommitment:   { type: string }
    scheduledDate:       { type: string, format: date-time }
    sledDogTaskId:       { type: string }
    sledDogSynced:       { type: boolean }
    icsExported:         { type: boolean }
    completedAt:         { type: string, format: date-time }
---

# inspired-actions

The commitments that emerge from a Sacred Emergence session.
