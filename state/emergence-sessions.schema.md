---
kind: state
name: emergence-sessions
storage: folder
path: state/emergence-sessions/
schema:
  type: object
  properties:
    meditationSessionId:  { type: string }
    desiredOutcome:       { type: string }
    transcript:           { type: array }
    blockNamed:           { type: string }
    resolutionType:       { type: string, enum: [breathwork, somatic, reframe, declaration] }
    resolutionScript:     { type: string }
    emotionalTone:        { type: string }
    tribalPromptShown:    { type: boolean }
    tribalPromptText:     { type: string }
    closingBlessing:      { type: string }
---

# emergence-sessions

One file per Sacred Emergence transcript.
