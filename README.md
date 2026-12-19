# Jellyfolio

Gagan Baghel’s AveFold portfolio runs from [index.html](index.html). Open it directly or run `python3 -m http.server 8000 --bind 127.0.0.1` and visit [localhost](http://127.0.0.1:8000/). No packages, API keys or build step are required.

For [Vercel static hosting](https://vercel.com/docs/deployments/configure-a-build), import the repository, choose **Other**, keep the project root as the output directory and leave the build command empty. Use HTTPS or localhost for clipboard access. When copying is blocked, the page selects the address for manual copying.

## Interaction

- Explore the three strengths with the arrows, indicators or a swipe outside the jelly. Autoplay advances every two seconds and pauses during interaction. The pause control also stops the orbits. Reduced motion starts with animation and autoplay off.
- Tap to bounce. Pull an edge outward to split off a mini. Drag it again or let it crawl back. Focus a mini and use the arrow keys to move it, then Enter to release it.
- The theme control saves the selection when local storage is available. Project previews are embedded snapshots. Their links and the contribution cards open the live sources.

## Design decisions

The inline module separates theme, clipboard, carousel, input, physics, WebGL and frame scheduling. All shapes share one parametric surface. The shader compensates for local stretching along the depth axis and keeps the face in a separate coordinate frame. Detached minis use the same surface and material. Their cubed relative radii determine the volume deducted from the parent.

Near contact, the renderer checks overlapping silhouette pixels in the rear framebuffer before starting absorption. This is a screen-space contact test and a volume approximation, not a fluid simulation. The renderer adjusts resolution from measured frame intervals, stops offscreen and falls back to inline SVG when WebGL is unavailable.

## Local validation

- Chromium on Apple M1, with mouse and emulated touch. Checked both themes and 11 viewport sizes from 320 to 1440 CSS pixels. Tested keyboard controls, autoplay, pause, reduced motion, theme storage, clipboard fallback and WebGL loss and restoration.
- **20 consecutive splits and merges** across all three shapes. Seven minis returned unaided and 13 were re-grabbed. Each cycle registered contact, removed the mini and restored parent scale. The final WebGL error code was zero.
- At 1280 × 800, two 2.5-second samples measured **31.4 idle and 60.0 active WebGL submissions/s**. Simulated frame pressure reduced idle canvas width from 388 to 310 pixels. These are local submission rates, not display or mobile-device benchmarks.
- Project links and the portfolio returned HTTP 200. All four contribution links matched merged GitHub pull requests. Employment details match the author's GitHub profile. LinkedIn returned HTTP 999 to the automated request.

Physical mobile devices, other browser engines and a live Vercel deployment were not tested.
