# Ping Lab — Design Thinking File

Extracted from conversation on 2026-03-02.
Input for `/create-content`.

---

## 1. Project Identity

A single-page interactive playground for exploring the four notification types the Browser Notifications API exposes on macOS and Chromium — built as research input before a product decision, not as a shipping artifact.

---

## 2. The Spark

A product discussion about improving the notification system in Bharat's product. The discussion raised a question he couldn't answer confidently: what does the browser actually give us at the OS layer? Rather than theorize, he built something to find out firsthand.

The impulse was epistemic before it was creative — he needed to *feel* each notification type, not just read about it.

---

## 3. Intent and Motivation

The project exists to answer one concrete question before a product decision gets made. It's not a side project for portfolio purposes. It's not a library. It's a research artifact — something you build to understand a constraint before designing around it.

Bharat's relationship to the problem: he's working on a product where notifications matter to real users, and he didn't want to design from assumptions about what the platform offers. He wanted to start from the actual surface area.

Scope was deliberately narrow: macOS, Chromium, four notification types. No ambitions beyond that.

---

## 4. Decision Log

**Decision:** How to frame the project's footnote copy
**Considered:** Philosophical/reflective tone; warmer but still abstract options
**Chose:** Direct, honest, conversational — "This started as a product conversation about improving how we notify people. Before jumping to solutions, I wanted to understand what the browser actually gives us to work with..."
**Why:** When presented with options that were "too philosophical," he immediately redirected. He wanted copy that told the truth about what the project is, not copy that made it sound more profound than it was.

---

**Decision:** Platform focus
**Considered:** Multiple platforms, general browser coverage
**Chose:** macOS only, Chromium only
**Why:** He was in a specific product context on a specific platform. Scoping narrowly made the research more useful and the project more completable.

---

**Decision:** How to preserve the stagger animation for reuse across projects
**Considered:** Rebuilding from memory each time using VS Code + GitHub Copilot
**Chose:** A PRD-style markdown document capturing the full animation system — timing, easing, fill mode, and the reasoning behind each
**Why:** Copilot wasn't preserving his intent when he rebuilt from scratch. It would produce code that looked similar but lost the details that made it feel right. He needed something that communicated *why* decisions were made, not just *what* the code was.

---

## 5. Scope Evolution

Nothing surfaced about scope changing mid-build. The project appears to have been built with clear, narrow scope from the start and stayed there. The footnote copy and animation PRD work in this conversation were post-build additions — knowledge extraction, not scope expansion.

---

## 6. Craft Moments

**The stagger animation system.** Bharat explicitly said he loves the timing and smoothness. The key craft decision: stagger delays are not uniform — each interval grows by 20ms (200, 220, 240, 260ms...), creating a stagger that itself decelerates. This mirrors the easing of the individual animation at a macro level. He recognised this as the detail that makes the rhythm feel organic rather than robotic.

**The easing curve.** `cubic-bezier(0.16, 1, 0.3, 1)` — expo-out — used consistently across all animated elements including transitions and collapses. The choice to use one curve everywhere was deliberate. Consistency in easing is what makes motion feel cohesive rather than accidental.

**200px starting translateY.** Not a subtle nudge. A deliberate arrival with energy, absorbed gracefully by the expo-out curve. Changing this value produces a qualitatively different effect, not just a scaled version of the same one.

**The DynamicShadowCard.** Cursor-tracking 3D tilt that intentionally avoids React re-renders by writing directly to DOM refs. Three-layer DOM structure. Smooth intensity ramping on hover entry/exit via a cubic ease-out curve. Tiered parallax so inner elements (header, content, footer) lift at different heights. Dynamic shadow shifts opposite the tilt. Specular shine overlay based on cursor position. This is the most technically involved piece in the project and it received real care.

**`animation-fill-mode: both`.** Documented in the PRD specifically because Copilot consistently drops it — elements flash at their final position before their delay elapses without it. Knowing which details get lost in translation is its own form of craft knowledge.

**Footnote copy refinement.** He rejected options that were too philosophical, asked for more length than short one-liners, zeroed in on a specific version, then asked for one small edit: "remove the dashes. Make it normal human." The precision of that instruction — naming exactly what was wrong with minimal words — is itself a craft note.

---

## 7. Tensions and Trade-offs

**Research artifact vs. polished product.** The project is framed as utilitarian research but built with real craft — OKLCH theming, 3D card effects, ref-based animation to avoid re-renders, service worker, staggered entry animation. The polish wasn't in conflict with the purpose; he just builds things well regardless.

**Reusability vs. specificity.** The animation was built for this one project. The PRD moment in this conversation is where he decided it needed to be portable. The tension: the animation works as well as it does because specific timing decisions were made for this specific layout. Extracting it required documenting the *why*, not just the *what*.

---

## 8. Surprises

Nothing explicitly surfaced. Implied: the non-uniform stagger intervals may have emerged from iteration rather than upfront design — the PRD captures them as a feature worth preserving, which suggests they were noticed as working well rather than planned as a system from the start.

---

## 9. Dead Ends

Nothing surfaced in this conversation.

---

## 10. The Vibe Coding Story

The explicit friction point: Bharat tried to recreate the stagger animation from scratch in other projects using VS Code and GitHub Copilot, and Copilot kept getting it wrong.

His diagnosis: Copilot wasn't understanding his *intent*. It would produce code that looked similar but lost the details that made it feel right — likely the non-uniform intervals, the fill mode, the specific easing curve, the duration tail.

His solution: write a PRD-style document that explains the reasoning behind each decision, not just the code. He's using the document to transfer intent, not just implementation.

The embedded insight: LLMs work better when they understand *why* a decision was made. Code without rationale gets rebuilt wrong. Code with rationale gets rebuilt correctly.

This project was built with AI assistance in VS Code. This conversation represents the post-build reflection and documentation phase — extracting learnable, reusable knowledge from a finished project.

---

## 11. The Game Designer's Fingerprint

Strongly present in the animation work.

The stagger animation is fundamentally about **pacing** — the same judgment a game designer applies to how information is revealed in a cutscene or how a level unfolds. The decision to decelerate the stagger intervals (not just the individual animations) shows thinking at two timescales simultaneously: the motion of each element, and the rhythm of the page filling in.

The 200px starting offset and the expo-out curve together produce **arrival with momentum** — objects that feel like they've traveled to reach you, not just materialised. This is game design instinct applied to a web UI.

The DynamicShadowCard with its cursor-tracking tilt, tiered parallax, and specular shine simulation is **environmental responsiveness** — the page reacts to the user's presence, not just their clicks.

The consistent use of one easing curve across all motion is **world coherence** — the same principle that makes a game's physics feel believable when all objects share the same gravity.

---

## 12. Friction Moments

**Copilot rebuilding the animation wrong.** Specific enough that he decided to document the system as a PRD rather than keep rebuilding it. The friction wasn't difficulty — it was intent getting lost in translation.

**"Too philosophical" copy.** In the footnote suggestions, he immediately identified and named what was wrong. The friction was copy that reached for depth it hadn't earned. He wanted honesty, not elevation.

**Placeholder notification copy.** Implied rather than stated — when looking at the notification card copy in the table, the titles are identical across all four cards and the bodies describe themselves technically rather than usefully. He didn't flag this explicitly but it surfaced as an open thread.

---

## 13. Taste References

**macOS notification system at the OS layer.** The primary reference point for the project — he wanted to understand what native OS notifications look and feel like before designing product notifications. The OS is the taste reference, not other web apps or design systems.

No explicit cross-domain references surfaced beyond his background in animation, game development, and 3D modeling.

---

## 14. Design Principles Activated

**Intent before interface.**
The entire project is this principle made literal. He ran a product conversation, identified that he didn't know what the browser actually offered, and built a playground to understand the surface area before designing anything. Research preceded design.

**Details are where intent becomes visible.**
The decision to document the animation as a PRD rather than a code snippet was specifically because the details (fill mode, non-uniform intervals, specific easing) are what make it feel right — and those details are the first things Copilot drops. He knows that the detail *is* the intent.

**Simplicity is the result, not the starting point.**
The stagger system is simple in use — add two CSS classes. Getting there required resolving real complexity: which intervals, which easing, which duration, which fill mode. The simplicity of the output is the result of those decisions, not the starting condition.

**Constraints are design partners.**
macOS only, Chromium only. This wasn't a failure of ambition — it made the research more focused and the project more completable. He seemed entirely comfortable with the narrow scope.

**Products exist in time, not just in screenshots.**
The stagger animation is explicitly about the experience of a page loading — the first seconds of user contact. He loves the timing. He's designing the *arrival*, not the steady state.

---

## 15. Honest Scope and Timeline

Not surfaced. The project appears to be a short-cycle build — the kind of thing made in a focused session or over a weekend. No timeline data appeared in the conversation.

---

## 16. Open Threads

**Notification copy.** The placeholder copy across all four cards is worth revisiting. Each card could demonstrate something real about good notification copy, not just label itself technically.

**The animation PRD in other projects.** The PRD was created to enable reuse, but it hasn't been tested yet. Open question: does the document successfully transfer intent to Copilot, or does it need more?

**The larger product notification problem.** This project is research input for a product decision. That decision hasn't been made yet. The playground answers "what can the browser do" — the design question of "what *should* we do" remains open.

---

## 17. Raw Quotes

> "I focusod on mac for now."

> "I really like the stagger animation we have built for the cards here. I love the timing and all the smoothness."

> "when I am trying to make this from scratch every time with vs code and github copilot, it is messing it up and not really understanding my intent well"

> "I want you to analyze this project and create me a content loading transition animation PRD for me. A simple md file that captures the concept well."

> "too philosophical"

> "you can be longer in a short paragraph"

> "remove the dashes. Make it normal human"

> "Sometimes the best research is just making the thing."
*(from the footnote copy he approved)*

> "This started as a product conversation about improving how we notify people. Before jumping to solutions, I wanted to understand what the browser actually gives us to work with, specifically on macOS and Chromium."
*(the footnote copy he ultimately approved — worth noting he approved language that was direct and honest, not elevated)*

---

## 18. What Else

**The project is a thinking tool, not a shipping artifact.** Everything about it — the narrow scope, the research framing, the footnote that explains the motivation — positions it as a step in a larger process. This explains why he could build it polished without needing it to be comprehensive.

**The PRD request reveals a meta-concern.** He's not just building projects — he's thinking about how to preserve and transfer what he learns from building them. The animation PRD is knowledge management as much as documentation. He noticed that vibe coding loses intent across sessions and projects, and he's developing a system to prevent that.

**He builds things well even when he doesn't have to.** The project is framed as utilitarian research but includes OKLCH theming, ref-based animation to avoid re-renders, a service worker, and a carefully tuned 3D card effect. This is a character note: craft is a default, not a decision.

**The footnote copy iteration is a small window into how he thinks about voice.** He knew what was wrong with each suggestion and could name it simply. "Too philosophical." "Make it normal human." He has a clear, calibrated sense of tone — and he corrects toward honesty and directness when copy drifts toward significance.

**Contradiction worth noting.** He frames the project as quick, utilitarian research. The level of craft in the implementation says otherwise. He may not experience these as contradictory — building well might just be the way he works, regardless of stakes.

---

**If I were writing this story, I'd lead with the PRD moment** — not the project itself. The real story is a builder who cared enough about a 1.4-second CSS animation to stop, reverse-engineer what made it work, and write a document so the intent survives the next AI rebuild. That's specific, human, and says something true about how good builders think. The notifications playground is the context. The PRD is the insight.
