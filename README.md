<div align="center">

# Marlowe

**A luxury architecture studio website: a concept and portfolio piece**

Real-time WebGL · GSAP ScrollTrigger · Smooth scrolling · No framework, no build step

[**Live demo →**](https://lenesli.github.io/marlowe-site/)

![Marlowe hero: a liquid champagne-metal sculpture behind the wordmark](docs/hero.webp)

</div>

---

## The idea

Marlowe is a fictional architecture and spatial design studio with offices in Lisbon, Dubai and New York, led by its founder, Kofi Marlowe. The brief I gave myself: a site that feels like a studio charging seven figures per commission. It should be quiet, confident and editorial, with motion that feels expensive and never gimmicky.

The palette is near-black, warm ivory and one champagne-gold accent. The type pairs a tall editorial serif (Instrument Serif) with a light grotesque (Inter Tight). Every photo is colour-graded the same way so the site reads as one body of work.

> Marlowe and Kofi Marlowe are fictional. The person in the portrait is a model from Unsplash.

## Highlights

### Hero: a real-time liquid-metal sculpture
A custom GLSL shader on a high-resolution icosphere, written by hand with no 3D model and no textures:
- **Vertex shader**: two layers of 3D simplex noise deform the sphere. The normals are recomputed per vertex from the deformed surface, so the lighting stays correct.
- **Fragment shader**: reflections of a procedural "studio" environment (soft-box light strips), a sharp specular highlight, a gold fresnel rim and a faint iridescence, all tone-mapped.
- It reacts to the mouse (tilt and stronger waves when you move fast) and to scrolling (the camera pushes in).
- Floating dust particles drawn with additive blending.
- Rendering pauses when the hero is off screen. Pixel ratio is capped on large screens.

### Motion design
| | |
|---|---|
| **Preloader** | A 000 → 100 counter, then a curtain wipe and the wordmark rising letter by letter |
| **Smooth scroll** | Lenis, synced with GSAP's ticker and ScrollTrigger |
| **Manifesto** | Each word lights up as you scroll, scrubbed to the scrollbar |
| **Founder** | The portrait opens with a clip-path reveal and parallax, and an SVG signature draws itself |
| **Selected work** | A native horizontal slider with arrows, drag, swipe and keyboard. Vertical scrolling is never hijacked |
| **Marquee** | A disciplines band whose speed and direction follow your scrolling |
| **Practice** | Service rows that open an inline photo on hover |
| **Process** | A full-bleed image that expands from a framed inset as you scroll, plus animated counters |
| **Contact** | Selectable chips, floating labels and a magnetic button with an elastic return |
| **Details** | A blend-mode custom cursor, film grain, hover-roll nav links and a live Lisbon clock |

<table>
<tr>
<td><img src="docs/manifesto.webp" alt="Manifesto section"></td>
<td><img src="docs/founder.webp" alt="Founder section"></td>
</tr>
<tr>
<td><img src="docs/work.webp" alt="Selected work slider"></td>
<td><img src="docs/practice.webp" alt="Practice list"></td>
</tr>
</table>

### Responsive and accessible
- Fluid type and spacing with `clamp()`, tested from 360 px phones to 1900 px+ screens, with a full-screen mobile menu
- `prefers-reduced-motion` turns off scroll animations, grain and the shader animation
- Touch devices get no custom cursor and lighter WebGL (fewer vertices and particles)
- Semantic sections, alt text and visible focus states on the form

<p align="center"><img src="docs/mobile.webp" width="300" alt="Mobile view"></p>

## Tech stack

| | |
|---|---|
| Markup / styles | HTML5, modern CSS (custom properties, `clamp()`, clip-path, blend modes) |
| 3D | [Three.js](https://threejs.org) r170 with custom `ShaderMaterial`s (GLSL) |
| Animation | [GSAP](https://gsap.com) 3.13 and ScrollTrigger |
| Scrolling | [Lenis](https://lenis.darkroom.engineering) 1.1 |
| Build | None: one `index.html`, with the libraries stored locally in `js/` |

## Run it

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Project structure

```
marlowe-site/
├── index.html      # markup, styles (one block per section), page script, WebGL hero
├── img/            # colour-graded WebP photography
├── js/             # three.min.js, gsap.min.js, ScrollTrigger.min.js, lenis.min.js
├── docs/           # screenshots for this README
└── PHOTOS.md       # photo sources
```

## Credits

- Photography: [Unsplash](https://unsplash.com) (Unsplash License). The source of each image is in [PHOTOS.md](PHOTOS.md).
- Libraries: Three.js (MIT), GSAP (standard GreenSock licence, free), Lenis (MIT).
- Fonts: Instrument Serif and Inter Tight, from Google Fonts (OFL).

Design and development by **[Lenesli](https://github.com/Lenesli)**.
