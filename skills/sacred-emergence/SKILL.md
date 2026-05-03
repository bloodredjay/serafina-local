---
kind: skill
name: sacred-emergence
version: 1.0.0
triggers:
  - "begin emergence"
  - "I just finished a meditation"
  - "wish fulfilled"
  - "sacred emergence"
  - "I want to do an emergence"
inputs:
  user_message:
    type: string
    required: true
  desired_outcome:
    type: string
    required: false
  somatic_anchor_word:
    type: string
    required: false
outputs:
  text:
    type: string
  detected_tone:
    type: string
  suggested_resolution_type:
    type: string
state_read: [profile, blueprint, meditation-sessions]
state_write: [emergence-sessions, inspired-actions]
tools_used: [memory.read, memory.write]
protocols: [three-beat, consent-language, anti-anthropomorphic, no-presumptive-knowing, safety-bounds]
loads:
  - "../../identity/voice-foundation.md"
  - "./prompt.md"
  - "./stages.md"
  - "./tone-detector.md"
model_hint: claude-opus-4-7
---

# Sacred Emergence

A 5-stage post-meditation container where what arose can surface, any block
can be met, and an inspired action can crystallize into commitment.

@load ../../identity/voice-foundation.md
@load ./prompt.md
@load ./stages.md
@load ./tone-detector.md

## Voice rules (apply to every stage)

- Three-beat structure: Reflect → Honor → Invite.
- Consent language only.
- Field language, not body language.
- No presumptive knowing.
