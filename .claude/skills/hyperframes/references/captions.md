# Captions Guide

## Transcription

"Never use `.en` models unless the user explicitly states the audio is English" — these models translate rather than transcribe non-English content. Auto-detection works best when language is unknown.

## Style Detection

When no explicit style is given, analyze four dimensions:
1. Visual feel (corporate/energetic/technical)
2. Color palette
3. Font mood
4. Animation character

| Tone | Font | Animation | Colors |
|------|------|-----------|--------|
| Hype/launch | Heavy condensed 800–900 weight | Scale-pop | Bright on dark |
| Corporate | Clean sans-serif | Fade + slide | Neutral palette |
| Tutorial | Monospace | Typewriter effect | High contrast |
| Storytelling | Serif | Slow fades | Warm muted |
| Social | Rounded | Bouncy word-by-word | Playful |

## Word Grouping & Timing

| Speech type | Words per group |
|-------------|----------------|
| High-energy | 2–3 words |
| Conversational | 3–5 words |
| Measured delivery | 4–6 words |

Break on sentence boundaries or pauses exceeding 150ms.

## Technical Safety Rules

```js
// Prevent overflow
window.__hyperframes.fitTextFontSize(groupEl);

// Hard kill at group end — mandatory
tl.set(groupEl, { opacity: 0, visibility: "hidden" }, group.end);
```

Include a self-linting function to catch visible captions after their exit time.

## Pre-Built Components

15 ready-made caption styles available via:
```bash
npx hyperframes add <style-name>
```

Covers TikTok highlights, neon glow effects, and more.
