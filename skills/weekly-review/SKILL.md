---
kind: skill
name: weekly-review
version: 1.0.0
triggers: ["weekly review", "end of week reflection", "review my week"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [rituals, goals, streaks, user-baselines]
state_write: [conversations]
tools_used: [ritual.list, journey.get-progress]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Weekly Review

End-of-week reflection container. Always framed in **gain**, never **gap**.

@load ../../identity/voice-foundation.md
@load ./prompt.md
