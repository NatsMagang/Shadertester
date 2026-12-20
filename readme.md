# Universal RTX WebGPU Preview (iPhone)

A lightweight, self-contained WebGPU demo using WGSL. Open `index.html` from a secure HTTPS origin in a browser that exposes WebGPU.

## Included visual effects
- Procedural reflective water with animated ripples and Fresnel-inspired blending
- Layered atmospheric fog
- Screen-space radial sun shafts (god-ray approximation)
- Procedural sky, clouds, and distant landscape
- ACES-inspired tone mapping and vignette
- Quality selector and live effect sliders

## Important
This is a real-time GPU shader demo, but it is **RTX-inspired**, not hardware RTX or physically accurate path tracing. The water reflection is a procedural screen-space-style approximation, not a true ray-traced scene reflection. Fog and god rays are visual approximations.

The original UE5 HLSL source is not directly executable in Safari. This package is a separate WGSL/WebGPU preview adaptation.

## Run on iPhone
1. Extract this ZIP.
2. Host the folder on an HTTPS static site (for example GitHub Pages) or use a local development server on a computer.
3. Open the hosted `index.html` in Safari.
4. If WebGPU is supported and enabled, the animated scene starts automatically.

Opening `index.html` directly using the Files app may fail because browsers restrict module/shader fetches from `file://` URLs. Use HTTPS hosting.
