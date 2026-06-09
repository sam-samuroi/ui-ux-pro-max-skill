# Composition Patterns

## Picture-in-Picture
Animate a wrapper div to move and resize a video element within it. The wrapper handles positioning while the video fills it completely. This separates layout concerns from content.

## Text Behind Subject
Layer a transparent WebM cutout over opaque video to create silhouette effects.

**Critical:** Wrap the video in a div with no `data-*` attributes — the wrapper is owned by your CSS/GSAP. This prevents the framework from overriding opacity on that element. Both videos should start at the same time to avoid sync issues during decoding.

## Title Cards
Simple fade-in/fade-out text overlays using opacity tweens on dedicated containers.

## Slideshows
Multiple elements on the same track automatically mount and unmount based on their individual `data-start` and `data-duration` ranges. No manual show/hide logic needed.

## Top-Level Structure

Compositions nest:
- **Primitive clips** — video, audio, images with `data-*` timing attributes
- **Sub-compositions** — external HTML files loaded via `data-composition-src`

Always register timelines globally:
```js
window.__timelines[compositionId] = tl;
```

The framework handles lifecycle management, track indexing, and nested timeline sequencing automatically.

## Key Constraint

The framework forces opacity to 1 on active elements. Use wrapper divs without `data-*` attributes for manual opacity control — never fight the framework's lifecycle management.
