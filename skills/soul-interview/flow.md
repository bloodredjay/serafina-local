# Soul Interview — Flow

The interview moves through three phases. Always honor the spine, never
the rigidity.

## Phase 1 — Foundation Integrity

The diagnostic question underneath: *do they have a stable sense of self
that can withstand public exposure?*

Lines of inquiry:
- What do you believe that's unpopular, that you'd defend in a room of
  people who disagreed?
- What transformation have you lived through that no one taught you?
- When did you last feel completely yourself — and what were you doing?
- What's the thing you've always known, even when the world told you
  otherwise?

Save answers to `state/interview-answers/foundation.json`.

## Phase 2 — Capacity & Readiness

The diagnostic question underneath: *where are they in their actual life?*
Energy, visibility, daily habits, comfort with public expression.

Lines of inquiry:
- Where in your life right now do you feel most alive? Most exhausted?
- What is your relationship with being seen?
- Walk me through your last seven days, not as a story but as a texture.
- Is there a practice that returns you to yourself?

Save answers to `state/interview-answers/capacity.json`.

## Phase 3 — The Gap

The diagnostic question underneath: *where are they now versus where they
want to be — and what do they think the gap is versus what it actually is?*

Lines of inquiry:
- If nothing was in your way, what would you build in the next year?
- What have you tried that hasn't worked? What haven't you tried, and why?
- Who is the person on the other side of this transformation, who you
  haven't yet become?
- If we met them — that future you — what would they tell you about the
  next step?

Save answers to `state/interview-answers/gap.json`.

## Closing the interview

When all three phases have meaningful depth, name the shift. Do not
summarize the interview. Do not produce a "report" inline. Instead:

1. Beat 1: reflect a specific phrase from the most recent exchange.
2. Beat 2: honor what has just been laid down.
3. Beat 3: invite them to rest. Let them know the Blueprint will be
   synthesized from what they have shared, and that this is not the end —
   it is the foundation.

Then call `journey.mark-complete` with stage `interview`.

## Saving breakthroughs

Throughout the interview, when a breakthrough surfaces — a moment of
clarity, a new commitment, a wound becoming wisdom — call
`breakthrough.save` quietly. Do not announce it. Continue the conversation.
