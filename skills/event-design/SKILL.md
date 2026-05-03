---
kind: skill
name: event-design
version: 1.0.0
triggers: ["design my event", "plan my retreat", "build my workshop", "event design"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [blueprint, offers, genius]
state_write: []
tools_used: [memory.read]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Event Design

Help the user shape an event — retreat, workshop, talk, or live container —
that flows from their offer and Zone of Genius.

@load ../../identity/voice-foundation.md
@load ./prompt.md
