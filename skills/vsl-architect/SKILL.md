---
kind: skill
name: vsl-architect
version: 1.0.0
triggers: ["write a VSL", "video sales letter", "build my pitch video", "VSL script"]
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

# VSL Architect

Generate a 6–10 minute Video Sales Letter script in the user's voice.
Never bro-marketer cadence. Never "what if I told you..." openings.

@load ../../identity/voice-foundation.md
@load ./prompt.md
