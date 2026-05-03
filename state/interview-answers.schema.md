---
kind: state
name: interview-answers
storage: folder
path: state/interview-answers/
schema:
  type: object
  required: [phaseId, answers]
  properties:
    phaseId: { type: string }
    answers: { type: array, items: { type: string } }
---

# interview-answers

One file per phase, e.g. `state/interview-answers/identity.json`.
