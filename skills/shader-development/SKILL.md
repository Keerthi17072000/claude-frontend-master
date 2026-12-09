---
name: shader-development
description: Use when an effect needs custom GLSL - scene transitions, liquid, glass distortion, dissolves, particle motion, fog or displacement - that built-in Three.js materials cannot produce.
---

# Shader Development

Check built-in materials and Drei helpers first. Write GLSL when the effect is part of the concept and they cannot do it.

## Rules

- Keep shaders in `shaders/*.glsl` (import with `?raw`) with typed uniforms.
- Update uniform values in place; never rebuild the material per frame.
- Drive animation from a `uTime` and a `uProgress` uniform so it can be paused and screenshotted at any point.
- To keep PBR lighting and only displace or tint, patch with `onBeforeCompile` instead of rewriting the lighting.
- A `ShaderMaterial` that draws to screen ends with `#include <tonemapping_fragment>` and `#include <colorspace_fragment>`, or its colours will not match the rest of the scene.
- Move work to the vertex shader, use `mediump` where it holds up, avoid loops with many texture reads. Prefer a noise texture over computing octaves per pixel.
- Particles: animate in the vertex shader from attributes, not on the CPU.
- Guard against NaN: `pow(x, y)` is undefined for negative `x`, and `sqrt` or `log` of negative values give NaN. Write `pow(max(x, 0.), y)`. Bloom and mipmaps spread one NaN pixel into black blocks or streaks.
- Full-screen camera effects: [lens-pass.md](lens-pass.md).

## Example: noise-edged transition between two scenes

Render each scene to a target (Drei `useFBO`), then draw a full-screen quad:

```glsl
uniform sampler2D uFrom, uTo, uNoise;
uniform float uProgress;      // 0..1 from scroll
varying vec2 vUv;

void main() {
  float n = texture2D(uNoise, vUv).r;
  float edge = uProgress * 1.2 - 0.1;                 // fully clears both ends
  float m = smoothstep(n - 0.1, n + 0.1, edge);
  vec2 push = vec2((n - 0.5) * 0.08) * sin(uProgress * 3.14159);
  gl_FragColor = mix(texture2D(uFrom, vUv + push), texture2D(uTo, vUv - push), m);
  #include <tonemapping_fragment>
  #include <colorspace_fragment>
}
```

Render both scenes only while `0 < uProgress < 1`.

## Verify

Check the console for compile errors, capture at progress 0, 0.5 and 1, and test on a phone-size viewport.
