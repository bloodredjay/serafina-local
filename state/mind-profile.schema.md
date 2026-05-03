---
kind: state
name: mind-profile
storage: file
path: state/mind-profile.json
schema:
  type: object
  properties:
    completed:           { type: boolean }
    focusStyle:          { type: integer }
    sensoryDepth:        { type: integer }
    socialEnergy:        { type: integer }
    emotionalIntensity:  { type: integer }
    patternMind:         { type: integer }
    routineNeed:         { type: integer }
    taskSwitching:       { type: integer }
    timePerception:      { type: integer }
    selfDescription:     { type: string }
    strengths:           { type: string }
    challenges:          { type: string }
    idealEnvironment:    { type: string }
    serafinaSummary:     { type: string }
---

# mind-profile

Luminous Mind assessment results — neurodiversity-aware self-description.
