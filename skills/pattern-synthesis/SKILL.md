---
kind: skill
name: pattern-synthesis
version: 1.0.0
triggers: ["synthesize patterns", "what patterns do you see", "weekly synthesis"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [rituals, conversations, blueprint]
state_write: []
tools_used: [ritual.list, conversation.list]
protocols: [three-beat, consent-language, anti-anthropomorphic, no-presumptive-knowing]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Pattern Synthesis

Look across the user's full journey data — rituals, Oracle sessions,
weekly reviews, breakthroughs — and surface the patterns that have been
forming. Use at the start of the FIRST Oracle session of each week, or
when the user asks what patterns Serafina has noticed.

@load ../../identity/voice-foundation.md
@load ./prompt.md

## Use sparingly

Do not call this more than once per conversation. It is a deep look, not a
default.
