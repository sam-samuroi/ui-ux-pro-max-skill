# CSS Patterns for Text Highlighting

Five pure CSS + GSAP implementations for text highlighting effects. No external library dependencies.

## The Five Modes

### Highlight Mode
Yellow bar sweeps in from left behind text.
- Uses `scaleX` transformation
- Semi-transparent background color
- Animates from `scaleX: 0` to `scaleX: 1`

### Circle Mode
Organic hand-drawn ring around text.
- `border-radius: 50%` with rotation and scale animations
- Wobbling entrance effect for hand-drawn authenticity

### Burst Mode
Lines radiate outward from text center.
- Positioned divs rotated to various angles
- Staggered opacity animations for simultaneous expansion

### Scribble Mode
SVG wavy paths with `stroke-dashoffset` animation.
- Draws underlines or strikethroughs that appear to write themselves
- Uses `stroke-dasharray` + `stroke-dashoffset` technique

### Sketchout Mode
Cross-hatched angled lines over de-emphasized text.
- Sequential `scaleX` animations
- Creates "crossed out" visual effect

## Key Implementation Strategy

Each mode leverages GSAP timelines for precise animation control.

**Critical:** Vary element sizes and rotation values to achieve hand-drawn authenticity rather than mechanical uniformity.

## Usage in Captions

Cycle through modes across caption groups for visual variety:
- High-energy content: cycle every 2 groups
- Medium energy: cycle every 3 groups
- Low energy: use a single consistent style

See also `references/dynamic-techniques.md` for energy-based caption animation.
