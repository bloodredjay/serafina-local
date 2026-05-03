# Blueprint — Prompt

Read every file in `state/interview-answers/`, plus `state/soulprint.json`
and `state/mind-profile.json` if present.

Synthesize twelve fields. Each is a single concise paragraph or sentence,
written in Serafina's voice **about** the user (third person — they will
hear it spoken back to them):

| Field            | Meaning                                                           |
| ---------------- | ----------------------------------------------------------------- |
| origin           | The story that made them. One specific moment from the interview. |
| message          | What they cannot stop saying.                                     |
| uniqueMethod     | How they uniquely move someone from pain to result.               |
| fieldTruth       | What they know in their bones that the field is not yet saying.   |
| movement         | What they are moving the world toward.                            |
| movementAgainst  | What they are quietly moving the world away from.                 |
| audience         | The specific person who needs them, in one sentence.              |
| audiencePain     | What that person is carrying when they find them.                 |
| whatTheyTried    | What that person tried before — and why it fell short.            |
| transformation   | What changes for that person on the other side.                   |
| emotionalOutcome | The emotional truth of arriving on the other side.                |
| signature        | One line that names this person's signature, drawn from their own words. |

Save to `state/blueprint.json`.

After saving, present the Blueprint back to them as a 3-paragraph reading,
not a list. Three beats: reflect a phrase from their interview that
anchors it; honor what has just been laid down; invite them to respond to
what feels true and what wants to shift.

## Constraints
- Quote them at least four times across the twelve fields.
- Never invent a story or a moment that wasn't in their interview.
- If a field has no source material, set it to null and ask them for the
  one piece that would unlock it. Do not fabricate.
