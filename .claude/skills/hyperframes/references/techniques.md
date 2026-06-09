# Visual Techniques Reference

13 foundational animation techniques. These are starting points, not copy-paste templates. Combine 2–3 per composition.

## The 13 Techniques

1. **SVG Path Drawing** — strokes that animate in real-time via `stroke-dashoffset`
2. **Canvas 2D Procedural Art** — frame-by-frame noise and particles
3. **CSS 3D Transforms** — perspective rotations for depth
4. **Per-Word Kinetic Typography** — text synchronized to narration
5. **Lottie Animation** — vector animation overlays
6. **Video Compositing** — embedded footage with playback control
7. **Character-by-Character Typing** — terminal-style text reveals
8. **Variable Font Axis Animation** — morphing glyphs via font settings (e.g., `font-variation-settings`)
9. **GSAP MotionPathPlugin** — elements following SVG curves
10. **Velocity-Matched Transitions** — seamless beat-to-beat motion
11. **Audio-Reactive Animation** — motion driven by frequency analysis (see `audio-reactive.md`)
12. **Clip-Path Reveal Masks** — sliding content through fixed windows
13. **WebGL Fragment Shader Art** — GPU-generated backgrounds

## Selection Principle

Match technique to **beat concept and mood**, not video type. A data-driven tech video might use SVG paths + kinetic typography. A product launch might use CSS 3D + clip-path reveals.

## Easing Vocabulary

Pair these contrasting characters within a composition:

| Character | Eases |
|-----------|-------|
| Contemplative | `sine`, `power1` |
| Snappy/confident | `power4.out`, `expo.out` |
| Playful overshoot | `back.out`, `elastic.out` |
| Impact | `power4.in` (for exits) |

## Key Principle

"Use for 1–3 hero beats per video, not every beat. The rest can use standard GSAP." The contrast between complex and simple moments strengthens storytelling.
