# Idea: Living Breathing Background Ecosystem

Captured: 2026-03-02

---

## The Concept

The app background becomes a living cartoon world. A small town ecosystem with people and animals going about their day. The world reacts to the app's light/dark theme state — it's not decorative, it's alive and responsive.

---

## The World

- Small town, human scale, not dense
- People and animals doing everyday activities
- Enough life to feel inhabited, not cluttered

---

## The Day/Night Cycle

The ecosystem responds to the theme toggle:

- **Light mode** — daytime, sun visible, people and animals are out and active
- **Dark mode** — night falls, moon appears, people and animals head home
- The transition between states should feel like watching a town wind down, not just a color swap

The sun and moon are visible in the scene, tracking the current state.

---

## Ambient Sound

- Background city/town ambience (birds, distant chatter, footsteps, etc.)
- **Off by default** — user opts in
- Sound also responds to day/night state (daytime ambience vs. quiet night sounds)

---

## Tone

Cartoon, warm, a little playful. The notifications playground already has craft in the UI — this makes the whole experience more alive and fun without undermining the purpose.

---

## Open Questions

- SVG animation vs canvas vs CSS? What's the right rendering approach for this many moving elements?
- How many characters/animals before it feels busy?
- Does the ecosystem interact with notifications firing? (People look up, a light turns on in a window, etc.)
- How does this layer behind the existing centered card layout without competing with it?
