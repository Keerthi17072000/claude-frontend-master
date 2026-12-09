---
name: visual-testing
description: Use when a preview or built website must be checked visually - 3D composition, camera positions, scroll animation, responsive layout, visual bugs, frame performance, or comparison against an approved design.
---

# Visual Testing

## 1. Check which tools exist

Look at the tools available in this session. Never say a server is connected, or a check ran, unless a call to it succeeded.

- **paprika3d** (three.js MCP): `open`, `look`, `observe`, `interact`, `eval`, `perf`, `reference`, `model_audit`. Ask before using tools that send data out or use a paid key (`publish`, `send_feedback`, `sheet`).
- **Playwright MCP**: navigate, resize, screenshot, console and network.
- **Neither**: say so, give the user a manual checklist, and mark visual checks as not run.

## 2. Make the page testable

In development builds only, expose `window.__setProgress(0..1)` and `window.__renderer`, so any storyboard moment can be captured without guessing scroll distances.

## 3. Capture

For each storyboard beat and each transition midpoint, at 1440x900, 768x1024 and 390x844, plus one pass with reduced motion emulated. Open the screenshots and look at them. A passing script is not a visual check.

## 4. Check

| Area | Look for |
|---|---|
| Composition | Subject cropped or off-balance, camera inside geometry |
| Legibility | Copy lost against the scene |
| Motion | Jumps, wrong order, scrolling back not reversing |
| Rendering | Black or pink materials, black blocky streaks (NaN in a shader), z-fighting, seams, aliasing, missing assets |
| Cinematic layers | Score each layer from the cinematic-3d-design skill against the reference capture |
| Console and network | Errors, shader warnings, failed requests |
| Performance | `renderer.info` and frame time against the 3d-performance budgets |

## 5. Compare with the approved design

Approved captures live in `design-preview/<project>/approved/`. Compare beat by beat and list every difference with its screenshot, as fixed, to fix, or accepted by the user. Fix, then capture that beat again.
