# HTML-in-Canvas Patterns

Capture live HTML/CSS as GPU textures and render through WebGL shaders or Three.js for cinematic effects at 60fps.

## Core Approach

1. Capture HTML content using `drawElementImage()` on a source canvas
2. Upload as WebGL texture
3. Apply visual transformations through fragment shaders or Three.js post-processing

## Five Production-Ready Effects

### 1. 3D Rotation with Bloom
Content rotates in space with glowing edges. Ideal for hero product showcases.

### 2. Magnetic Cursor Distortion
Pixels warp toward a moving point with chromatic aberration. Creates interactive appeal.

### 3. Shatter/Fragment Explosion
Geometry breaks apart and flies away. Perfect for dramatic transitions.

### 4. Liquid/Fluid Surface
Wave displacement creates organic rippling motion.

### 5. Portal/Dimensional Reveal
A glowing portal opens to introduce content.

## Custom Effect Building

Ten additional shader templates available:
- Noise dissolve
- Holographic iridescence
- CRT scan lines
- Frosted glass
- Pixel sort
- And 5 more

Adapt any GLSL shader by replacing standard uniforms with GSAP-driven values.

## When to Apply

"Use for 1–3 hero beats per video, not every beat. The rest can use standard GSAP."

The contrast between flat and enhanced moments strengthens storytelling impact.

## Browser Support

Effects require Chrome's `layoutsubtree` flag, automatically enabled by the HyperFrames renderer for final video output. No action needed during development preview.
