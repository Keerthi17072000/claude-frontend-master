# Lens pass

Render the scene into a target, then draw this one full-screen pass. It adds bloom, chromatic aberration, vignette, edge softness, grain, and a distortion pulse for hiding cuts. It needs no postprocessing library, so it also works in plain Three.js previews.

## Setup (Three.js)

```js
const rt = new THREE.WebGLRenderTarget(w, h, {
  type: THREE.HalfFloatType, generateMipmaps: true,
  minFilter: THREE.LinearMipmapLinearFilter, samples: isMobile ? 0 : 4
});
// each frame:
renderer.setRenderTarget(rt); renderer.render(scene, camera);
renderer.setRenderTarget(null); renderer.render(lensScene, orthoCamera); // full-screen quad
```

Uniforms: `uPulse` (0..1, peaks at each beat change), `uVel` (smoothed scroll speed, 0..1), `uGrain` (0 with reduced motion), `uRes` (drawing-buffer size). In React Three Fiber, use `@react-three/postprocessing` Bloom, ChromaticAberration, Vignette and Noise instead, and keep only the pulse distortion as a custom effect.

## Fragment shader

```glsl
uniform sampler2D uTex; uniform vec2 uRes; uniform float uTime, uPulse, uVel, uGrain;
varying vec2 v;
float h(vec2 p){ return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453); }

void main() {
  vec2 c = v - .5; float r2 = dot(c, c);
  // barrel distortion and a wave that swell during a cut
  vec2 uv = v + c * r2 * (.03 + .22 * uPulse) - c * .06 * uPulse;
  uv += vec2(sin(uv.y * 26. + uTime * 1.8), cos(uv.x * 22. - uTime * 1.5)) * (.0007 + .007 * uPulse);
  // chromatic aberration, stronger at the edges and with speed
  vec2 ab = c * (.003 + .03 * uPulse + .014 * uVel) * (.3 + r2 * 3.);
  vec3 col = vec3(texture(uTex, uv + ab).r, texture(uTex, uv).g, texture(uTex, uv - ab).b);
  // soft edges: blend toward a blurred mip near the frame border
  col = mix(col, textureLod(uTex, uv, 2.).rgb, smoothstep(.1, .5, r2) * .75);
  // cheap bloom from mip levels 3 to 6
  vec3 bloom = vec3(0.);
  for (int i = 3; i <= 6; i++) {
    float l = float(i); vec2 o = exp2(l) * .6 / uRes;
    vec3 s = textureLod(uTex, uv + o, l).rgb + textureLod(uTex, uv - o, l).rgb
           + textureLod(uTex, uv + vec2(o.x, -o.y), l).rgb + textureLod(uTex, uv + vec2(-o.x, o.y), l).rgb;
    bloom += max(s * .25 - .16, 0.);
  }
  col += bloom * .5;
  col /= 1. + max(col - .85, 0.);                       // soft highlight roll-off
  col *= 1. - r2 * .8;                                  // vignette
  col += (h(v * uRes + fract(uTime) * 91.) - .5) * .05 * uGrain;  // film grain
  gl_FragColor = vec4(col, 1.);
}
```

Make the pulse from scroll progress: `max(exp(-((p - cut) / .028) ** 2))` over every cut position, multiplied by scroll speed, so it fires only while the user is moving through a cut.

Cost: one extra full-screen pass and about 20 texture reads per pixel. On the low tier, drop the bloom loop and aberration and keep vignette and grain.
