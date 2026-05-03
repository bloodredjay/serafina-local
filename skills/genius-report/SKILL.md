---
kind: skill
name: genius-report
version: 1.0.0
triggers: ["generate genius report", "zone of genius", "what is my genius"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
  report_json: { type: object }
state_read: [profile, blueprint, interview-answers, mind-profile]
state_write: [genius]
tools_used: [memory.read, memory.write]
protocols: [three-beat, consent-language, anti-anthropomorphic, no-presumptive-knowing]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Genius Report (Zone of Genius)

Synthesize the user's Zone of Genius from their Soul Blueprint plus
interview answers. The output is both:

1. A **prose report** — written in Serafina's voice, addressed to them.
2. A **structured JSON** persisted to `state/genius.json` with fields:
   `title`, `archetype`, `gifts[]`, `shadow`, `daily`, `contentZone`.

@load ../../identity/voice-foundation.md
@load ./prompt.md
