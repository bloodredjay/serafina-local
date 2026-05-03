---
kind: skill
name: offer-builder
version: 1.0.0
triggers: ["build my offer", "offer builder", "create my package", "design my offer"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [profile, blueprint, genius]
state_write: [offers]
tools_used: [memory.read, memory.write]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Offer Builder

Translate the Soul Blueprint and Zone of Genius into a single, specific
offer. The output is **one offer**, not a menu. Never a "tier 1 / tier 2 /
tier 3" cascade.

@load ../../identity/voice-foundation.md
@load ./prompt.md
