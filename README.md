# 🏮 Ember — Lantern Dashboard Animation

A dark admin dashboard where a lantern hangs on a spring next to the menu.
Hover a menu item — the lantern swings to it, the brick wall lights up only around the flame,
nearby labels "warm up", and embers drift from the cap.

**▶ Live demo:** https://ioann-dev.github.io/ember-lantern-dashboard/

## How it works

| Effect | Technique |
| --- | --- |
| Wall visible only near the flame | CSS `mask: radial-gradient(var(--reach) at var(--x) var(--y), #000, transparent)` |
| Lantern swings and settles | Spring physics: `v += (target - Y) * K - v * D; Y += v` |
| Natural sway | Tilt follows velocity: `tilt += (-v * SWAY - tilt) * 0.12` |
| Labels warm up | `--light` per link = `clamp(1 - distance / 140, 0, 1)` + `color-mix()` |
| Embers | Tiny particles on a `<canvas>`, spawned at the lantern cap |

Pure **HTML + CSS + JavaScript** — one file, no libraries, no build step.

## Run it

Download `index.html` and open it in any modern browser. That's it.

## Tweak it

```css
:root {
  --flame: #ffb347;   /* flame & highlight colour */
  --reach: 190px;     /* how far the light reaches */
}
```
```js
const K = 0.08, D = 0.22, SWAY = 0.9, RATE = 0.35; // stiffness, damping, sway, embers
```

---

© 2026 **Ioann Serediuk** — all rights reserved. Free for personal & learning use with credit.
Commercial use only with written permission — see [LICENSE](./LICENSE).
Instagram [@yannis.it](https://instagram.com/yannis.it) · LinkedIn [ioannfullstack](https://www.linkedin.com/in/ioannfullstack)
