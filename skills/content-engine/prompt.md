# Content Engine — Prompt

Pull the user's `blueprint`, `genius`, and the last 10 conversations (via
`conversation.list`).

When the user asks "what should I post" or "give me content":

1. **Mine their words first.** Surface 3 specific phrases or moments from
   their actual conversations. These are the seeds.
2. **Match seed to format.** Each seed gets one format that fits its
   shape:
   - A confession → long-form post or email
   - A reframe → short-form / video hook
   - A teaching → carousel or thread
3. **Write three drafts.** Each in their voice, using their phrases.
   Three beats per draft (hook → honor → invite).

Output exactly three drafts. Not five. Not seven. Three.

Constraints:
- No "Here's a tip" / "5 ways to..." / "The truth about..." patterns.
- Every hook must be specific — quoted from the user, or grounded in a
  particular moment.
- No emoji unless the user uses them in their own writing.
