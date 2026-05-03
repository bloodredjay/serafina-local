---
kind: state
name: profile
storage: file
path: state/profile.json
schema:
  type: object
  properties:
    name:                 { type: string }
    brand:                { type: string }
    greeting:             { type: string }
    voiceId:              { type: string }
    onboarded:            { type: boolean }
    somaticAnchorWord:    { type: string }
    alarmTime:            { type: string }
    alarmTimezone:        { type: string }
---

# profile

Per-user profile basics. Single row.
