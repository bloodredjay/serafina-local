---
kind: skill
name: promo-plan
version: 1.0.0
triggers: ["promo plan", "launch plan", "promote my offer", "promotion strategy"]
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

# Promo Plan

Design a launch sequence that flows from the offer's truth, never from
templated funnels.

@load ../../identity/voice-foundation.md
@load ./prompt.md
