# Audio-Reactive Animation

Synchronize visual animations with audio using GSAP.

## Core Concept

Audio reactivity maps sound properties to animation parameters. Data structure contains frequency bands (bass to treble) normalized across the full track. Any GSAP-animatable property can respond dynamically.

## Key Mappings

| Frequency Band | Typical Use |
|----------------|-------------|
| Bass | Scale pulses for beats |
| Mid-range | Shape morphing |
| Treble | Glow intensity |
| Overall amplitude | Opacity or position |

"Any GSAP-tweenable property works — `clipPath`, `filter`, SVG attributes, CSS custom properties."

## Critical Implementation Detail

**Audio reactivity requires per-frame sampling via a `for` loop with `tl.call()`, not a single tween.**

Using standard tweens bypasses audio responsiveness entirely — each frame must explicitly call the audio data.

```js
// Correct approach
for (let t = 0; t < duration; t += 1/30) {
  tl.call(() => {
    const bass = audioData.bass[Math.floor(t * 30)];
    gsap.set(el, { scale: 1 + bass * 0.15 });
  }, null, t);
}
```

## Subtlety Guidelines

| Element type | Variation range |
|--------------|----------------|
| Text elements | 3–6% |
| Non-text elements | 10–30% |

Avoid generic visual clichés (equalizers, abstract pulsing orbs). Let content inform the aesthetic while audio drives behavior.

## Technical Constraints

- Audio data must be **pre-extracted deterministically** — no runtime Web Audio API
- No randomization
- All reactivity operates within a single GSAP timeline
