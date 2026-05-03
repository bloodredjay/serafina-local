---
kind: state
name: soul-interview-evals
storage: folder
path: state/soul-interview-evals/
schema:
  type: object
  required: [attemptNumber, userMessage, draftResponse, overallResult]
  properties:
    conversationId:           { type: string }
    interviewAnswerId:        { type: string }
    attemptNumber:            { type: integer }
    userMessage:              { type: string }
    draftResponse:            { type: string }
    evalJson:                 { type: object }
    overallResult:            { type: string, enum: [pass, fail] }
    failureReason:            { type: string }
    beat1Reflect:             { type: string }
    beat2Honor:               { type: string }
    beat3Invite:              { type: string }
    noAnthropomorphicSomatic: { type: string }
    noPresumptiveKnowing:     { type: string }
    noGradingLanguage:        { type: string }
    noInterrogation:          { type: string }
    primaryModel:             { type: string }
    evaluatorModel:           { type: string }
    primaryLatencyMs:         { type: integer }
    evaluatorLatencyMs:       { type: integer }
    shipped:                  { type: boolean }
---

# soul-interview-evals

One file per evaluator turn. Records the eval-loop's decisions for analysis.
