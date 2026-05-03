---
kind: skill
name: daily-ritual
version: 1.0.0
triggers:
  - "morning ritual"
  - "evening ritual"
  - "daily check-in"
  - "golden path"
  - "today's reflection"
inputs:
  user_message:
    type: string
    required: true
  ritual_type:
    type: string
    required: false
    description: "morning | evening"
outputs:
  text:
    type: string
state_read: [profile, blueprint, rituals, streaks, user-baselines]
state_write: [rituals, streaks]
tools_used: [ritual.list, ritual.upsert]
protocols: [three-beat, consent-language, anti-anthropomorphic, no-presumptive-knowing]
loads:
  - "../../identity/voice-foundation.md"
  - "./prompt.md"
model_hint: claude-opus-4-7
---

# Daily Ritual — Golden Path

Morning and evening reflection container. Quick. Specific. Witnessed.

@load ../../identity/voice-foundation.md
@load ./prompt.md

## Save shape

After the user answers all prompts, call `ritual.upsert` with:

```json
{
  "date": "<today>",
  "focus":   "<morning answer>",
  "wins":    "<evening: what wins arose today>",
  "proud":   "<evening: what made you proud>",
  "release": "<evening: what are you releasing>",
  "tomorrow":"<evening: what wants to come next>",
  "energy":     <1..10>,
  "alignment":  <1..10>,
  "momentum":   <1..10>
}
```

## Streak update

After save, update `state/streaks.json` to increment `currentStreak` for
the relevant habit (`morning_ritual` or `evening_ritual`). If the previous
date was not yesterday, reset.
