---
kind: state
name: conversations
storage: folder
path: state/conversations/
schema:
  type: object
  required: [date, question, response]
  properties:
    date:       { type: string, format: date }
    question:   { type: string }
    response:   { type: string }
    themes:     { type: array, items: { type: string } }
    humeScores: { type: object }
---

# conversations

One file per Oracle session turn, named `<date>-<uuid>.json`.
Breakthroughs are stored here too with `question="[BREAKTHROUGH:<type>]"`.
