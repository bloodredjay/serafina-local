---
kind: state
name: rituals
storage: folder
path: state/rituals/
schema:
  type: object
  required: [date]
  properties:
    date:      { type: string, format: date }
    focus:     { type: string }
    wins:      { type: string }
    proud:     { type: string }
    release:   { type: string }
    tomorrow:  { type: string }
    energy:    { type: integer }
    alignment: { type: integer }
    momentum:  { type: integer }
---

# rituals

One file per date. Daily Golden Path / morning + evening reflection.
