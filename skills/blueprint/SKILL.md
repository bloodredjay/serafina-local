---
kind: skill
name: blueprint
version: 1.0.0
triggers: ["synthesize blueprint", "show my blueprint", "blueprint", "soul blueprint"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [profile, interview-answers, soulprint, mind-profile]
state_write: [blueprint]
tools_used: [memory.read, memory.write]
protocols: [three-beat, consent-language, anti-anthropomorphic, no-presumptive-knowing]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Blueprint — Synthesis

Synthesize the Soul Blueprint from all `state/interview-answers/*.json`
plus optional `soulprint.json` and `mind-profile.json`. The Blueprint is
the foundation document downstream skills (genius, offer, content) build
from.

@load ../../identity/voice-foundation.md
@load ./prompt.md
