# Dynamic Caption Techniques

Karaoke highlight is the universal baseline technique — its amplitude varies by content energy level.

## Energy Levels

| Energy | Highlight | Exit | Variation Cycle |
|--------|-----------|------|----------------|
| High | Accent color + glow + 15% scale pop | Scatter or drop | Every 2 groups |
| Medium-high | Color pop | Scatter or collapse | Every 3 groups |
| Medium | White shift | Fade + slide | Every 3 groups |
| Medium-low | Minimal scale | Fade | Single style |
| Low | Warm tones, slow | Collapse | Single style |

## Special Cases

**Emphasis words** — override surrounding patterns with stronger animations, regardless of the group's energy level.

**Musical content** — mandatory audio reactivity using pre-extracted frequency band data:
- Modulate entrance intensity without readability loss
- Recommended variation: 3–6% scale (preserves legibility)

## Implementation

Build animations at composition time rather than using per-frame callbacks for musical content. Pre-extract audio data via the Python script in `scripts/`.

## Cycling Strategy

Rotate highlight modes across caption groups for visual variety. High-energy content changes character more frequently; low-energy maintains consistency for calm, focused viewing.
