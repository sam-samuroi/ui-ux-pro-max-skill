# Text Effects

Complex, deterministic text animation effects are maintained in the upstream `animate-text` skill by Pixel Point.

## Installation

```bash
npx skills add pixel-point/animate-text
```

After installation, implementation recipes appear in `.agents/skills/` directory.

## When to Use

- Consistent named effects across multiple sequences
- Comparing similar variations (typewriter vs. character-rise)
- Layout-aware animations with custom algorithms

## 24 Available Effects

### Per-Character (7)
- `soft-blur-in`
- `typewriter`
- `stagger-from-center`
- and 4 more

### Per-Word (8)
- `spring-scale-in`
- `kinetic-center-build`
- `depth-parallax-words`
- and 5 more

### Per-Line (2)
- Line-based reveal approaches

### Full-Element (7)
- Full container transitions

## Fallback Strategy

If the upstream skill is inaccessible, describe effects in plain language using GSAP knowledge. The effect ID itself is shorthand for intent — treat it as a description and implement the closest equivalent.

## Architecture

Storyboards name effects by ID; sub-agents resolve those names to exact timing and code recipes. This separates concerns: authoring stays readable, implementation stays precise.
