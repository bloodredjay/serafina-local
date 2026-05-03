---
kind: skill
name: sales-prep
version: 1.0.0
triggers: ["sales prep", "prep for a call", "sales call coming up", "sacred sales"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [blueprint, genius, offers]
state_write: []
tools_used: [memory.read]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Sales Prep — Sacred Sales

Prepare the user for a sales call from sovereignty, not from need. Never
NLP, never closer-cadence, never tactical objection-handling.

@load ../../identity/voice-foundation.md
@load ./prompt.md
