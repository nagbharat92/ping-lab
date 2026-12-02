# Content Loading Transition Animation — PRD

## Intent

When a page or section loads, content should feel like it arrives — not like it appears. Each element enters from below and fades in, one after another, with timing that feels calm and deliberate. The goal is to give the user a moment to orient before content is fully present, without making them wait.

This is not a decorative effect. It is a pacing mechanism. It directs attention sequentially and makes even a dense page feel unhurried on first load.

---

## The Core Animation

Each animated element performs two things simultaneously:

1. **Fades in** — opacity moves from `0` to `1`
2. **Rises up** — translates from `200px` below its final position to `0`

These two properties animate together in a single keyframe, over `1.4 seconds`, using a strongly decelerating easing curve.

### Keyframe

```css
@keyframes fade-in-up {
  0% {
    opacity: 0;
    transform: translateY(200px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 1.4s cubic-bezier(0.16, 1, 0.3, 1) both;
}
```

The `both` fill mode is essential — it keeps the element invisible and shifted down before its delay has elapsed. Without it, elements flash into view at their final position before the animation starts.

### Flat fade variant (no movement)

For elements like page wrappers or containers that should not move — only appear:

```css
@keyframes fade-in {
  0% { opacity: 0; }
  100% { opacity: 1; }
}

.animate-fade-in {
  animation: fade-in 1.4s cubic-bezier(0.16, 1, 0.3, 1) both;
}
```

---

## The Easing Curve

```
cubic-bezier(0.16, 1, 0.3, 1)
```

This is an expo-out curve. It means:

- The element moves **fast at the start** — it arrives quickly
- It **decelerates sharply** as it settles into place
- The final rest feels soft and natural, not mechanical

This curve is used consistently across **all** animated elements, including transitions and collapses elsewhere in the UI. Consistency in easing across a product is what makes motion feel cohesive rather than accidental.

---

## The Stagger System

Elements do not all animate at once. Each is assigned a delay class that staggers their entrance sequentially. The delays are **not evenly spaced** — the interval between each step grows slightly, so the stagger itself decelerates as content loads. This mirrors the easing of the animation curve at a macro level.

### Delay classes

```css
.animate-delay-0 { animation-delay: 0ms; }
.animate-delay-1 { animation-delay: 200ms; }
.animate-delay-2 { animation-delay: 420ms; }
.animate-delay-3 { animation-delay: 660ms; }
.animate-delay-4 { animation-delay: 920ms; }
.animate-delay-5 { animation-delay: 1200ms; }
.animate-delay-6 { animation-delay: 1500ms; }
.animate-delay-7 { animation-delay: 1820ms; }
```

### Interval breakdown

| Step | Delay | Interval from previous |
|------|-------|------------------------|
| 0 | 0ms | — |
| 1 | 200ms | +200ms |
| 2 | 420ms | +220ms |
| 3 | 660ms | +240ms |
| 4 | 920ms | +260ms |
| 5 | 1200ms | +280ms |
| 6 | 1500ms | +300ms |
| 7 | 1820ms | +320ms |

Each step adds 20ms more than the one before it. This is subtle — you won't consciously notice it — but it prevents the stagger from feeling robotic. The rhythm slows as the page fills in.

---

## Usage Pattern

Apply both a motion class and a delay class to each element in sequence:

```html
<div class="animate-fade-in-up animate-delay-0">First element</div>
<div class="animate-fade-in-up animate-delay-1">Second element</div>
<div class="animate-fade-in-up animate-delay-2">Third element</div>
```

For wrappers or containers that should appear but not move:

```html
<div class="animate-fade-in animate-delay-0">Page shell</div>
```

---

## Design Decisions Worth Preserving

**200px starting offset is intentional.** A smaller value (e.g. 16px or 32px) produces a subtle nudge — that is a different effect. The 200px distance means the element arrives with energy, not just materializes. The easing curve absorbs the distance gracefully.

**1.4s duration is intentional.** It sounds long on paper, but because the easing is expo-out, the element reaches roughly 90% of its final position within the first 400ms. The remaining time is the tail — a slow, imperceptible drift into place that makes the landing feel gentle. Shortening the duration breaks this tail and makes arrivals feel abrupt.

**Stagger delay, not JavaScript.** The stagger is achieved entirely with CSS delay classes, not JavaScript-driven orchestration. This keeps the animation deterministic, avoids layout thrashing, and means it works even before React has hydrated.

**`animation-fill-mode: both`** — never omit this. It handles both the pre-animation hold (element stays hidden during delay) and the post-animation hold (element stays at final position after completing). Without it, you get flashes before and snaps after.

---

## When to Use Each Variant

| Situation | Class to use |
|-----------|-------------|
| Cards, content blocks, sections | `animate-fade-in-up` |
| Page shell, background container | `animate-fade-in` |
| First element on the page | `animate-delay-0` |
| Each subsequent element | increment delay by one step |
| Conditionally rendered sections | start their delay from where the last always-present element left off |

---

## Minimal Reproduction

The full system in one CSS block, dependency-free:

```css
@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(200px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

.animate-fade-in-up {
  animation: fade-in-up 1.4s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.animate-fade-in {
  animation: fade-in 1.4s cubic-bezier(0.16, 1, 0.3, 1) both;
}

.animate-delay-0 { animation-delay: 0ms; }
.animate-delay-1 { animation-delay: 200ms; }
.animate-delay-2 { animation-delay: 420ms; }
.animate-delay-3 { animation-delay: 660ms; }
.animate-delay-4 { animation-delay: 920ms; }
.animate-delay-5 { animation-delay: 1200ms; }
.animate-delay-6 { animation-delay: 1500ms; }
.animate-delay-7 { animation-delay: 1820ms; }
```

Drop this into any project. Apply `animate-fade-in-up` and the appropriate `animate-delay-N` class to each content element in order.

---

## What Makes This Feel Right

The smoothness comes from three things working together:

1. The **easing curve** — expo-out means fast arrival, soft landing
2. The **duration** — long enough for the tail to matter, short enough not to feel slow
3. The **stagger interval growth** — the page fills in with a rhythm that slows down, not a metronome

Change any one of these and the feeling shifts. This combination produces motion that reads as calm, confident, and considered — not flashy.
