---
kind: state
name: offers
storage: folder
path: state/offers/
schema:
  type: object
  required: [name]
  properties:
    name:            { type: string }
    headline:        { type: string }
    pitch:           { type: string }
    stack:           { type: array, items: { type: string } }
    avatarOut:       { type: string }
    qualifiers:      { type: string }
    triedOut:        { type: string }
    pricing:         { type: string }
    content:         { type: array, items: { type: string } }
    inputAvatar:     { type: string }
    inputOutcome:    { type: string }
    inputResult:     { type: string }
    inputUnique:     { type: string }
    inputType:       { type: string }
    inputPrice:      { type: string }
    inputProof:      { type: string }
    inputTried:      { type: string }
---

# offers

One file per offer. The user may have multiple drafts.
