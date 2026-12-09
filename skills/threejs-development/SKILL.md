---
name: threejs-development
description: Use when building or changing Three.js, React Three Fiber, Drei or raw WebGL scenes, loading GLB/GLTF models, setting up HDRI lighting or post-processing, or preparing Blender assets.
---

# Three.js and React Three Fiber

In React projects use React Three Fiber (R3F) with Drei. Use plain Three.js for prototypes and non-React projects. Drop to raw WebGL only for a single full-screen effect where Three.js is not otherwise needed.

Check versions first: R3F 9 pairs with React 19, R3F 8 with React 18.

## Architecture (React + Vite + TypeScript)

```
src/
  experience/
    Experience.tsx      # <Canvas>, quality tier, error boundary
    CameraRig.tsx       # the only code that moves the camera
    scenes/             # one folder per storyboard beat
    materials/  shaders/  effects/
    useExperience.ts    # shared state: quality tier, active beat, ready
  ui/                   # real DOM text, navigation, loader, fallback
public/models  public/textures  public/hdri  public/decoders
```

- Lazy-load `Experience` with `React.lazy` so text and loader paint before Three.js arrives.
- One persistent `<Canvas>`; swap scenes inside it, never create a canvas per section.
- Per-frame values (scroll progress, pointer) live in refs and are read in `useFrame`. Never `setState` per frame. Context or the project's store holds only slow state.
- Mount a scene only when it is the current or next beat.

## Failure handling

- Wrap the canvas in an error boundary and test for WebGL support; both show the static fallback.
- Handle `webglcontextlost` (`preventDefault`, show fallback, restore).
- `<Suspense>` plus Drei `useProgress` for the loader. A failed asset must not leave the loader spinning forever.

## Lighting and materials

- HDRI through Drei `<Environment files="/hdri/x.hdr">`, self-hosted. Presets fetch from a public CDN: prototype use only. 1k is usually enough for lighting.
- Prefer baked light and AO for static geometry over real-time shadows.
- `MeshStandardMaterial` by default; `MeshPhysicalMaterial` or Drei `MeshTransmissionMaterial` (glass, liquid) only on the hero, since they cost extra render passes.
- Colour maps are sRGB; normal, roughness and metalness maps are linear.
- Set tone mapping once and judge colours with it on.

## Post-processing

Use `@react-three/postprocessing` with one `EffectComposer`. Each effect needs a storyboard reason; turn them off on the low tier.

## Geometry

Procedural where the form allows it (terrain from noise, extrusions, tubes). Use `InstancedMesh` for repeats.

## Models and Blender

In Blender: apply transforms, set origins, name meshes and materials, merge static parts that share a material, bake lighting into textures, export glTF Binary (`.glb`). Repeatable exports can run headless: `blender -b scene.blend -P export.py`.

Then optimise, keeping the original file:

```bash
npx @gltf-transform/cli optimize in.glb out.glb --compress draco --texture-compress webp
npx gltfjsx out.glb --types      # typed R3F component
```

KTX2 (`--texture-compress ktx2`) saves GPU memory but needs KTX-Software installed and `KTX2Loader` with the Basis transcoder. Self-host the Draco and Basis decoders from `public/decoders`.

Use only assets whose licence allows it, and record the licence.
