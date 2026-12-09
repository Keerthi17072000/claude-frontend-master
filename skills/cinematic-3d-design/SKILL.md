---
name: cinematic-3d-design
description: Use when a website should feel immersive, cinematic or 3D (creative-studio or igloo.inc-level ambition, scroll storytelling, WebGL worlds), before any prototype or code is written.
---

# Cinematic 3D Design

Design a world with a story, not a page with a 3D decoration behind it.

Read [reference-notes.md](reference-notes.md) for what makes a top-tier reference work. Borrow principles only: never its code, assets, branding or layout.

## Concept document (all parts required)

1. **World idea** - one sentence tying the brand to a place or object. "A freight company as a night port that loads itself" is a concept; "dark site with floating shapes" is not.
2. **Hero subject** - what it is, why it belongs to this brand, and how it *changes* during the story.
3. **Art direction** - realistic, stylised or abstract; palette as hex values with one accent and the moment it appears; materials; key, fill and environment light; fog and depth.
4. **Typography and layout** - fonts, scale, where text sits against the scene, how contrast is guaranteed.
5. **Storyboard** - one row per beat:

| Beat | Scroll range | Camera (from, to, lens) | What changes in the world | DOM copy | Transition out |
|---|---|---|---|---|---|

6. **Interaction** - pointer, hover, click, optional sound (off by default).
7. **Loading** - what shows in the first second and how it hands over to the scene.
8. **Mobile and reduced motion** - reframed camera and cut effects; a still-image story for reduced motion.
9. **Asset list** - each model, texture and HDRI: source (procedural, Blender, licensed), licence, size budget (see 3d-performance).

## Quality bar

Reject the concept and redo it if any of these is true:

- The main visual is one rotating primitive or crystal.
- Floating shapes or particles carry no meaning.
- It is a dark background with purple gradients by default.
- Sections scroll normally while a 3D object sits behind them.
- Swapping the logo would make it fit any other company.
- The camera never moves with intent, or nothing in the world changes.

Particles, bloom and aberration are allowed only when a storyboard row says what they communicate.

## Cinematic layers (the preview needs every one)

A good scene with a moving camera still reads as an ordinary 3D website. What makes it cinematic is these layers working together. Add a column to the storyboard saying which layers each beat uses.

| Layer | Required in the preview |
|---|---|
| Camera | One continuous spline through all beats, never straight lerps between keys. Lens (FOV) changes between beats. Slight handheld drift and roll. A short camera move on load. |
| Hero that transforms | The hero changes form at least twice, such as assembling, breaking apart, or turning into particles and back. It ends in a form that frames the call to action. |
| Hidden cuts | Every beat change happens inside a physical event: something crossing the lens, a distortion or light pulse, a flash. No crossfades. |
| Depth | Foreground elements pass close to the lens, the subject sits in the midground, fog fills the background. |
| Lens | One full-screen pass with bloom, a little chromatic aberration, vignette, film grain and tone mapping. Distortion grows with scroll speed and at cuts. See [lens-pass.md](../shader-development/lens-pass.md). |
| Life | Something moves when the user stops scrolling: creatures, dust, cloth, water. No frozen frames. |
| World UI | Readouts and copy belong to the world, such as depth, time or coordinates. Text reveals are timed to beats. |
| Loader and sound | The loader uses the site's visual language, and the camera move starts as it fades. Sound is opt-in, and can be synthesised when there are no audio files. |

## Critique before showing

1. Capture the reference site (the user's, or igloo.inc) and the preview at matching beats with the visual-testing skill.
2. Put them side by side and score each layer above from 0 to 2, with one line on what is missing.
3. Fix the two weakest layers, capture again, and repeat once.
4. Show the user the scores with the preview. Never call it cinematic when a layer scores 0.

## Be honest about assets

Premium scenes depend on authored models and baked textures. If the project has none and they cannot be made, say so, and choose a direction that procedural geometry and shaders can carry well, instead of promising photorealism.

Next step: the design-generation skill builds the preview.
