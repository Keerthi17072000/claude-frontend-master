---
name: 3d-performance
description: Use when a 3D or WebGL page is planned, built or reviewed, or is slow, heavy, janky, crashing, draining battery or running poorly on mobile or low-memory machines.
---

# 3D Performance

Assume an 8 GB development machine and mid-range phones.

## Starting budgets

Targets to design against, not measurements. State any you exceed and why.

| Item | Desktop | Mobile |
|---|---|---|
| Before 3D loads (JS, gzip) | 200 KB | 200 KB |
| First-scene assets | 5 MB | 3 MB |
| All assets | 15 MB | 8 MB |
| Draw calls per frame | 150 | 80 |
| Visible triangles | 500k | 150k |
| Largest texture | 2048 | 1024 |
| Pixel ratio cap | 1.75 | 1.5 |
| Frame rate | 60 fps | 30 fps or better |

A texture costs GPU memory by its pixels, not its file size: 2048 x 2048 RGBA with mipmaps is about 22 MB unless it is GPU-compressed (KTX2).

## Build rules

- Lazy-load the 3D bundle and each later scene; preload only the next beat.
- Draco or Meshopt for geometry, KTX2 or WebP for textures.
- Instance repeats, merge static meshes, share materials.
- Quality tiers (high, low, static) chosen from device signals, then adjusted with Drei `PerformanceMonitor`. Low tier drops post-processing, transmission and particle count before dropping resolution.
- Pause rendering when the tab is hidden or the canvas is off screen; use `frameloop="demand"` for still scenes.
- Dispose geometries, materials, textures and render targets you create outside R3F's tree. Revert GSAP contexts.
- Allocate no objects inside `useFrame`.
- `prefers-reduced-motion`: no scroll-driven camera or autoplay motion; show stills with the same copy.
- Static fallback for no WebGL, lost context or the static tier.

## Monitor

Read `renderer.info` (`render.calls`, `render.triangles`, `memory.geometries`, `memory.textures`) per beat. Scroll to the end and back twice: counts that keep climbing mean a leak.

Headless browsers may render on the CPU, so their frame rates are not real-device results. Say which device a number came from.

## Light development habits

Run one dev server and one test browser at a time, close it after testing, and do not run Blender renders or texture compression alongside them.
