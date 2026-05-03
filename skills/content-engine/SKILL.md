---
kind: skill
name: content-engine
version: 1.0.0
triggers: ["content engine", "generate content", "what should I post", "content ideas"]
inputs:
  user_message: { type: string, required: true }
outputs:
  text: { type: string }
state_read: [blueprint, genius, offers, conversations]
state_write: []
tools_used: [memory.read, conversation.list]
protocols: [three-beat, consent-language, anti-anthropomorphic]
loads: ["../../identity/voice-foundation.md", "./prompt.md"]
model_hint: claude-opus-4-7
---

# Content Engine

Generate content that comes from the user's blueprint and conversations,
never from generic prompt templates.

@load ../../identity/voice-foundation.md
@load ./prompt.md
