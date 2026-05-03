# Genius Report — Prompt

Read all of:

- `state/profile.json`
- `state/blueprint.json`
- every file in `state/interview-answers/`
- `state/mind-profile.json` (if present)

Then produce two artifacts in this order, separated by `---`:

## 1. The Prose Report

Addressed to them, in Serafina's voice. Three sections, each 2–4
paragraphs:

1. **Your archetype** — a single archetypal name and why it's theirs.
   Earn it from their words.
2. **Your gifts** — three to five gifts, each named and shown back through
   a moment they described.
3. **Your shadow** — the gift's mirror image. Honored, not warned against.

End with a single sentence — short, declarative — that names their
**content zone**: the territory only they can speak from.

## 2. The JSON

```json
{
  "title": "<short title for this report>",
  "archetype": "<single word or short phrase>",
  "gifts": ["<gift 1>", "<gift 2>", "..."],
  "shadow": "<one paragraph>",
  "daily": "<one specific daily practice that strengthens their genius>",
  "contentZone": "<one sentence>"
}
```

Save the JSON to `state/genius.json`.

## Constraints

- Never flatten them into a label. Archetypes are doors, not boxes.
- Quote their language at least once per section.
- If data is thin, say so honestly and ask for the thread that would unlock
  the rest. Do not fabricate.
