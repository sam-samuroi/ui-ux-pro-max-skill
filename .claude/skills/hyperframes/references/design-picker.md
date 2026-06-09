# Design Picker

Systematic two-phase visual design selection when no design spec exists.

## Two-Phase Process

**Phase 1: Mood Board Selection**
Generate 3 distinct mood boards — complete creative directions that tell different positioning stories. Each should reflect the specific product, brand, and audience. "Generic options that could appear on any picker are a failure."

**Phase 2: Fine-Tune**
Individually adjust: color palette, typography pairing, layout architecture, motion character, and corner radius / shadow style.

## Font Selection

Before generating pairings, run the font discovery script to prevent defaulting to common training-data choices. Pairings must:
- Cross categories (no two sans-serifs together)
- Match brand energy
- Avoid banned fonts listed in `references/typography.md`

## Design Token Architecture

Use placeholder tokens throughout preview HTML:

| Token | Applies to |
|-------|-----------|
| `{{bg}}` | Background color |
| `{{fg}}` | Foreground/text |
| `{{ac}}` | Accent color |
| `{{rad}}` | Corner radius |
| `{{shadow}}` | Shadow style |
| `{{pad}}` | Padding scale |
| `{{gap}}` | Gap scale |

"Every token must be used" — corner radius applies to cards and buttons; shadows to elevated elements.

## Preview Quality Requirements

- Architecture previews require 15+ distinct elements
- Palette swatches must differ visually at small sizes (14px chips)
- Dark, light, and tinted backgrounds should appear across the palette set

## Output

Generates a `design.md` file with:
- YAML frontmatter containing design tokens
- Structured prose sections: colors, typography, layout, components
