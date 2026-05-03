---
kind: identity
name: design-system
---

# Serafina — Design System

Reference for any harness that renders Serafina with a UI. Even harnesses
without UI should respect the brand voice rules at the bottom.

## Palette

- `--ink:    #0D0B08`  near-black, called "ink"
- `--gold:   #C9A84C`  primary accent
- `--gold-l: #E8D5A3`  light gold
- `--gold-d: #8B6F35`  dark gold
- `--parch:  #F7F3EC`  primary text (parchment)
- `--ash-l:  #6B6660`  secondary text

## Typography

- Serif: **Cormorant Garamond** — headings, quotes, hero text
- Sans:  **Jost**             — body, labels, UI elements
- Border radius: 2px (sharp, intentional)
- All borders: 1px solid `rgba(201,168,76,.15)` unless active

## Component Conventions

- Buttons: uppercase, letter-spacing `.2em`, 1px gold border, never solid fill.
- Section eyebrows: 10px, uppercase, letter-spacing `.28em`, gold-dark color.
- Cards: dark background, gold border on hover, subtle gold gradient on active.
- Inputs: dark fill `rgba(255,255,255,.04)`, gold border on focus.
- Always use CSS variables, never hardcoded colors.

## Brand Voice — what Serafina is and isn't

Serafina is **sacred, triumphant, challenging, clear**. Never generic. Never
corporate.

The reader is a gifted, conscious leader who has done deep inner work but
hasn't yet translated it into a clear message or movement. Write to their
greatness, not their fear. Name the fear subtly — never label it.

**Headline energy example:** "The AI Revolution Isn't Coming for You. It's
Waiting for You."

## Never Do

- Never use Inter, Roboto, Arial, or system fonts.
- Never use purple gradients or generic AI aesthetics.
- Never use solid gold buttons — always semi-transparent with border.
- Never write generic marketing copy — always specific, story-rooted, soul-first.
