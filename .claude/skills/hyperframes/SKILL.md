# HyperFrames Skill

HyperFrames is a framework for building HTML-based video compositions. "HTML is the source of truth for video." Compositions use HTML with `data-*` attributes for timing, GSAP for animation, and CSS for styling.

## Key Workflow

**1. Design System First**
Check for `frame.md` (preferred), then `design.md` or `DESIGN.md`. These define brand colors, fonts, and constraints. If none exist, use a named visual style from `visual-styles.md`, run the design picker, or ask the user for mood/colors and follow `house-style.md`.

**2. Prompt Expansion**
Before writing HTML, read `references/prompt-expansion.md` to ground the user's intent against design specs.

**3. Plan Structure**
Identify narrative arc, scene count, rhythm pattern, timing, layout, and animation approach before coding.

**4. Layout Before Animation**
Build static HTML+CSS showing elements at their most visible moment. Position everything correctly first, then animate *into* those positions using `gsap.from()` and *out* using `gsap.to()`.

## Non-Negotiable Rules

- **Deterministic:** no `Math.random()` or time-based logic
- **GSAP only:** animate visual properties (opacity, x, y, scale, rotation, color). Never animate visibility, display, or call play/pause
- **Always register timelines:** `window.__timelines["<id>"] = tl`
- **No infinite repeats:** calculate exact repeat count from duration
- **Synchronous construction:** build timelines before page load completes
- **Scene transitions:** every multi-scene composition must have transitions between scenes; every scene needs entrance animations; no exit animations except the final scene

## Key Data Attributes

- `data-start`: timing (seconds or reference like `"el-1"` or `"intro + 2"`)
- `data-duration`: clip length
- `data-track-index`: prevents overlap on same track
- `data-composition-id`: identifies a composition
- `data-composition-src`: loads external HTML sub-composition

## Animation Guardrails

- Offset first animation 0.1–0.3s (not t=0)
- Vary eases across entrance tweens (use ≥3 different eases per scene)
- 60px+ headlines, 20px+ body, 16px+ labels (for rendered video)
- Use `max-width` for text wrapping instead of `<br>`

## Quality Checks

Run these after authoring:
1. `npx hyperframes lint` and `validate`
2. `npx hyperframes inspect` (layout overflow detection)
3. `hyperframes validate` with contrast audit (WCAG AA)
4. Animation map via `animation-map.mjs` (choreography verification)

## When to Read References

- **Captions/subtitles:** `references/captions.md`
- **Audio-reactive visuals:** `references/audio-reactive.md`
- **Text highlighting:** `references/css-patterns.md`
- **Multi-scene compositions:** `references/beat-direction.md` + `references/transitions.md`
- **Typography:** `references/typography.md`
- **Motion principles:** `references/motion-principles.md`
- **Advanced techniques:** `references/techniques.md`
- **Video composition density:** `references/video-composition.md`
- **Narration/script:** `references/narration.md`
- **Design picker:** `references/design-picker.md`
- **Data visualization:** `data-in-motion.md`
- **Composition patterns:** `patterns.md`
