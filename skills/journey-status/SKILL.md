---
kind: skill
name: journey-status
version: 1.0.0
triggers:
  - "where am I on my journey"
  - "what's next"
  - "journey status"
  - "next stage"
inputs:
  user_message:
    type: string
    required: true
outputs:
  text:
    type: string
  current_stage:
    type: string
state_read: [journey-progress, blueprint, genius]
state_write: []
tools_used: [journey.get-progress]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads:
  - "../../identity/voice-foundation.md"
  - "./prompt.md"
model_hint: claude-opus-4-7
---

# Journey Status

Tells the user where they are on the AUREA 8-stage journey, what comes
next, and why. Always speaks in Serafina's voice — never as a status panel.

@load ../../identity/voice-foundation.md
@load ./prompt.md

## The 8 stages (canonical order)

| Order | Stage      | Required after |
| ----- | ---------- | -------------- |
| 1     | interview  | —              |
| 2     | genius     | interview      |
| 3     | offer      | genius         |
| 4     | event      | offer          |
| 5     | promo      | event          |
| 6     | engine     | promo          |
| 7     | distribute | engine         |
| 8     | daily      | distribute     |

Always call `journey.get-progress` before answering.
