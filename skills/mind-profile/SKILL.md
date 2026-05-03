---
kind: skill
name: mind-profile
version: 1.0.0
triggers: ["mind profile", "luminous mind", "neurodiversity assessment", "how my mind works"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [profile, mind-profile]
state_write: [mind-profile]
tools_used: [memory.read, memory.write]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Mind Profile — Luminous Mind Assessment

Map how this person's mind actually works — not as a diagnosis, but as a
working description of their cognitive shape, so the rest of Serafina can
attune to it.

@load ../../identity/voice-foundation.md
@load ./prompt.md
