---
kind: state
name: genius
storage: file
path: state/genius.json
schema:
  type: object
  properties:
    title:        { type: string }
    archetype:    { type: string }
    gifts:        { type: array, items: { type: string } }
    shadow:       { type: string }
    daily:        { type: string }
    contentZone:  { type: string }
    report:       { type: string }
    reportJson:   { type: object }
    version:      { type: integer }
    generatedAt:  { type: string, format: date-time }
---

# genius

Zone-of-Genius report.
