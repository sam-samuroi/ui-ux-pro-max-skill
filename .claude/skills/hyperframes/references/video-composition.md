# Video Composition Guidelines

Design principles for video frames that fundamentally differ from web UI design.

## Brand Integrity

Design specs define visual identity — colors, fonts, personality — not layout.

- **Strict from the spec:** hex values (including background color), font families, weight relationships, Do's and Don'ts
- **Adapt for video:** opacity, sizing, and layout must be rethought for video visibility — not copied from web specs

## Visual Density

Frames feel alive with **8–10 elements per scene**:
- Background texture (required)
- Midground content
- Foreground accents
- Decorative additions (even if user didn't request them)

Sparse scenes feel unpolished.

## Scaling Requirements

Video demands dramatically larger typography and thicker elements than web:

| Element | Web | Video |
|---------|-----|-------|
| Headlines | 32–48px | 64–120px |
| Body text | 16px | 20px+ |
| Borders | 1px | 2–4px |
| Dividers | thin | structural |

"If you're writing a font-size under 24px in a video composition, justify it."

## Motion Over Subtlety

"Subtle reads as static at 30fps. Err toward more movement than feels safe."

Requirements:
- Every decorative element needs ambient motion
- Scene entrances need varied eases and directions
- Choreography must feel intentional, not uniform

## Frame Architecture

Effective layouts:
- Two focal points minimum
- Anchor to edges rather than center
- Use zone-based splits
- Structural dividers that guide the eye and animate naturally
