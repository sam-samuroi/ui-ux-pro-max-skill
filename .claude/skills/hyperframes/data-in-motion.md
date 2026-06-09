# Data in Motion

Guidance for presenting data and statistics effectively in video compositions.

## Core Principles

### Visual Continuity
When displaying related metrics sequentially, maintain consistent visual treatment while only the numbers change. "An aesthetic change should signal a new concept, not just a new number."

### Visual Weight for Numbers
Data requires supporting visual elements to feel substantial. Pair metrics with:
- Proportional bars
- Color shifts
- Shapes
- Progress rings

Isolated text numbers feel lightweight.

## What to Avoid

| Avoid | Reason |
|-------|--------|
| Pie charts | Difficult comparisons in video |
| Multi-axis charts | Unclear during brief viewing windows |
| 6+ panel dashboards | Use 2–3 related metrics maximum |
| Gridlines, tick marks, legends | Visual noise in motion |
| Chart library output (D3, Chart.js) | Use GSAP + SVG/CSS instead |

## Implementation

Build custom animations with GSAP + SVG/CSS rather than relying on standard charting libraries. Video storytelling has unique constraints:
- Frames are viewed briefly — clarity wins over density
- Animation drives comprehension — motion must reinforce the data's message
- Scale matters — numbers need visual weight at video resolution
