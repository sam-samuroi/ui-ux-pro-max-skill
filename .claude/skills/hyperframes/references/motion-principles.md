# Motion Principles

How to avoid monotonous motion design by varying fundamental animation parameters.

## Six Patterns That Create Visual Sameness

1. **Uniform easing** — Overuse of `power2.out` flattens variety. Limit two independent tweens sharing an ease per scene.

2. **Identical speed** — The "0.4–0.5s default" reduces rhythm. The slowest motion should be roughly 3× slower than the fastest.

3. **Repetitive entrances** — `y: 30, opacity: 0` dominates AI-generated motion. Alternatives: directional slides, scaling, blur, opacity-only.

4. **Consistent stagger timing** — Each scene needs distinct rhythm; don't reuse the same stagger values across scenes.

5. **Ambient zoom everywhere** — Slow scale-up telegraphs artificial generation. Vary with pans, rotations, color shifts, or stillness.

6. **Immediate starts** — Beginning at t=0 feels abrupt. A 0.1–0.3s offset creates intentionality.

## Easing as Language

Easing functions communicate emotional tone independent of the movement itself:
- `.out` for elements **entering** — feels responsive
- `.in` for elements **leaving** — adds momentum
- `elastic` / `back` — playful overshoot
- `sine` / `power1` — contemplative smoothness
- `power4.out` / `expo.out` — snappy confidence

Vary easing character to match beat mood.

## Critical GSAP Implementation Rules

- Avoid stacking multiple transform tweens on single elements
- Prefer `fromTo()` over `from()` in clipped scenes
- Attach ambient effects to the seekable timeline (not standalone `gsap.to()`)
- Hard-kill exiting elements at scene boundaries: `tl.set(el, { opacity: 0, visibility: "hidden" }, exitTime)`
