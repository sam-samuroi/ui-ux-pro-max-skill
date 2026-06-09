# Scene Transitions

## Non-Negotiable Rules

1. **Transitions are mandatory** — scenes without transitions appear as jarring jump cuts
2. **Entrance animations required** — elements must animate in via `gsap.from()` rather than appearing fully formed
3. **Exit animations prohibited** — except on final scenes; transitions handle the visual handoff
4. **Final scene exception** — only the last scene may fade elements out (e.g., fade to black)

## Choosing the Right Transition

Choose transitions that match what the content is doing **emotionally**, not just technically.

Three factors determine motion character:
- **Brand identity** — what motion quality defines your visual language
- **Narrative position** — opening transitions set expectations; climax transitions should feel earned
- **Content mood** — warm/inviting content needs soft dissolves; clinical content benefits from mechanical precision

## Motion Character Categories

| Character | Duration | Qualities |
|-----------|----------|-----------|
| Soft/organic | 0.5–0.8s | Breathing, dissolving, smooth easing |
| Directional | 0.3–0.5s | Decisive movement, clear momentum |
| Percussive | 0.15–0.3s | Immediate, hard-cut energy |

## CSS vs WebGL Shader Transitions

Both are equally valid approaches:

**CSS transitions** — animate scene containers. Simpler setup, sufficient for most cases.

**Shader transitions** — composite both scene textures per-pixel. Enables warping, dissolve, and distortion effects CSS cannot achieve.

### Shader Rules
- Avoid `transparent` in gradients — use explicit background colors
- Ensure background colors match configuration settings
- Test for rendering artifacts at scene boundaries

## Rhythm Planning

A 5–7 beat reel typically features **1–2 shader transitions max** to preserve impact. Use sparingly.

## Transition Catalog

See `references/transitions/` for implementation patterns:
- CSS: blur, cover, 3D, dissolve, push, scale, grid, radial, mechanical, light, distortion, destruction, other
