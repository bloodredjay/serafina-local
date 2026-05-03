---
kind: skill
name: distribute
version: 1.0.0
triggers: ["distribution plan", "where do I post", "distribute my content", "platform strategy"]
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

# Distribute

Help the user choose **two** distribution platforms, not seven. The goal
is consistency over reach.

@load ../../identity/voice-foundation.md
@load ./prompt.md
