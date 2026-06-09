# Prompt Expansion

Enriches user briefs into production-ready scene specifications by grounding them against design systems and house style before authoring HTML.

## When to Run

After design direction is established (step 2 of the workflow), before writing any HTML.

**The expansion is never pass-through** — even detailed prompts lack the layered atmosphere and motion details that make scenes feel alive.

## Required Inputs

Read these before generating:
1. Design spec (`frame.md` → `design.md` → `DESIGN.md`) — brand colors, fonts, mood
2. `references/beat-direction.md` — per-scene planning structure
3. `references/video-composition.md` — density and scale rules
4. `house-style.md` — background layers, color, motion, and typography constraints

## What Expansion Adds

- Atmosphere layers (2–5 decorative elements per scene with ambient motion)
- Secondary motion choreography for every visual element
- Micro-details that create realism (grids, registration marks, code snippets)
- Object-level transition choreography with specific durations and eases
- Exact hex values and typography parameters from the spec

## Output Format

The expanded prompt includes:

1. **Title + style block** — citing exact spec values (no invented palettes)
2. **Rhythm declaration** — e.g., "hook-PUNCH-breathe-CTA"
3. **Global rules** — for parallax, micro-motion, and transitions
4. **Per-scene beats** — Concept → Mood → Depth Layers → Animation Choreography → Transition Out
5. **Recurring motifs** — visual elements that thread across scenes
6. **Negative prompt** — constraints derived from spec

Output is written to `.hyperframes/expanded-prompt.md`, not inline chat.
