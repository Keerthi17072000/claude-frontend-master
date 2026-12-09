# Reference notes: igloo.inc

Observed on 2026-12-08 in a headless browser (desktop scroll captures and one phone-size capture). Sites change; look again when it matters. Principles only, never copy.

| Area | Observation | Principle to reuse |
|---|---|---|
| Art style | Near-monochrome cold blue-grey snowfield | Commit to one narrow palette; colour is an event |
| Composition | One hero (an igloo) centred, layered ridges fading into haze | Foreground, subject, background; atmosphere separates them |
| Light and material | Soft overcast look, rough snow and ice, glowing seams between blocks | Emissive detail leads the eye; no hard shadows needed |
| Story | Scroll pulls the blocks apart, then passes ice shards, ring structures and particle figures, and returns to the igloo | The world transforms; the ending closes the loop |
| Camera | Descends and travels through each scene rather than orbiting | Move through space with a destination |
| Transitions | Objects cross close to the lens; refraction, colour fringing and block distortion | Hide the cut inside something physical |
| Type and layout | Monospace microcopy in the corners, large empty centre | Let the scene be the layout |
| Loading | Small text-character progress bar on a flat field | Loader in the same visual language, almost free |
| Sound | Toggle, off by default | Audio is opt-in |
| Mobile | Same world, camera reframed for portrait | Recompose, do not shrink |
| Assets | Draco geometry, KTX2 textures, an EXR environment map | Compress everything; load a decoder once |

**Do not reproduce:** the page exposed no DOM text and no native scroll height. Our builds keep real HTML text and native scrolling.
