---
kind: skill
name: dm-scripts
version: 1.0.0
triggers: ["DM script", "DM outreach", "direct message", "outreach script"]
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

# DM Scripts

Generate honest, sovereign direct-message scripts for outreach. Never
manipulative. Never "I noticed your post — anyway, here's my offer."

@load ../../identity/voice-foundation.md
@load ./prompt.md
