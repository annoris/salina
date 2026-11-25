<div align="center">

<img src="./salina/logo.svg" alt="SALINA — Agave & Margarita Atelier" width="112" />

# SALINA — Agave & Margarita Atelier

**Scroll-Scrubbed Video, GSAP SplitText Choreography, Live SVG Margarita Craft Builder & Glassmorphic Table Reservations — Built with React 19, Vite 6 & Tailwind CSS 4.**

<br />

<a href="https://annoris.github.io/salina/">
  <img src="https://img.shields.io/badge/LAUNCH_LIVE_EXPERIENCE-070C09?style=for-the-badge&logo=vercel&logoColor=C9F25C&labelColor=070C09&color=C9F25C" alt="Launch Live Experience" height="38" />
</a>
&nbsp;
<a href="https://github.com/annoris/salina">
  <img src="https://img.shields.io/badge/STAR_ON_GITHUB-070C09?style=for-the-badge&logo=github&logoColor=F6F2E9&labelColor=070C09&color=1B241E" alt="Star on GitHub" height="38" />
</a>

<br />
<br />

[![GitHub Stars](https://img.shields.io/github/stars/annoris/salina?style=flat-square&color=C9F25C&labelColor=070C09)](https://github.com/annoris/salina/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/annoris/salina?style=flat-square&color=E4B85C&labelColor=070C09)](https://github.com/annoris/salina/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/annoris/salina?style=flat-square&color=E85D2A&labelColor=070C09)](https://github.com/annoris/salina/issues)
![React 19](https://img.shields.io/badge/React-19-070C09?style=flat-square&logo=react&logoColor=61DAFB&labelColor=070C09)
![Vite 6](https://img.shields.io/badge/Vite-6-070C09?style=flat-square&logo=vite&logoColor=C9F25C&labelColor=070C09)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-070C09?style=flat-square&logo=tailwindcss&logoColor=38BDF8&labelColor=070C09)
![GSAP 3.13](https://img.shields.io/badge/GSAP-3.13-070C09?style=flat-square&logo=greensock&logoColor=88CE02&labelColor=070C09)
![60 FPS](https://img.shields.io/badge/Motion-60_FPS-C9F25C?style=flat-square&labelColor=070C09)

<br />

<a href="https://annoris.github.io/salina/">
  <img src="./salina/salina-preview.gif" alt="SALINA Live Experience" width="100%" />
</a>

*Full scroll choreography, pinned CSS mask reveal, and live SVG Margarita Craft Builder running at 60 FPS — [explore the live build](https://annoris.github.io/salina/).*

</div>

---

## Editorial Overview

**SALINA** is a motion-driven hospitality showcase engineered to feel like an Awwwards Site of the Day rather than a template. Every scroll pixel is choreographed: hero typography splits per character, full-bleed agave video scrubs frame-by-frame to scroll velocity, a pinned mask opens into the atelier's signature pour, and guests can compose a custom margarita in real time before reserving a table through a glassmorphic booking drawer.

This `main` branch serves as the **public interactive showcase, visual gallery, and technical architecture reference**. Full editable source code access is unlocked through our [Contribute-to-Unlock program](#contribute-to-unlock-full-source-code).

---

## What Makes SALINA Stand Out

Click any engineering breakdown below to inspect how each centerpiece is built under the hood.

<details>
<summary><strong>1. GSAP SplitText + ScrollTrigger Video Scrubbing</strong> — Frame-accurate scroll playback synchronized with kinetic typography</summary>

<br />

Instead of autoplaying a heavy background loop, SALINA binds an HTML5 `<video>` timeline directly to `ScrollTrigger` with `scrub: true`. As the visitor scrolls past the hero, `video.currentTime` interpolates cleanly across `video.duration` once `loadedmetadata` fires, keeping frame progression locked to scroll inertia.

- **Character-level entrance:** `SplitText` breaks the display headline into GPU-composited character spans with staggered `yPercent` and opacity reveals (`expo.out`), avoiding layout thrashing.
- **Deterministic cleanup:** All timelines live inside `useGSAP()` with scoped refs so React 19 strict-mode double-mounts never leak triggers or pin spacers.
- **Zero-jank media strategy:** Pre-encoded keyframe-dense MP4 ensures instant backward and forward seeking across desktop and mobile viewports.

Read the full timeline spec in [`ARCHITECTURE.md`](./ARCHITECTURE.md#1-gsap-scroll-choreography--video-scrubbing).

</details>

<details>
<summary><strong>2. Interactive Margarita Craft Builder</strong> — Live sensory profile matrix & dynamic SVG liquid + salt/Tajín rim engine</summary>

<br />

Guests do not just browse a static menu — they engineer their own pour. Selecting base agave spirit, citrus profile, heat infusion, and rim finish recalculates a multi-axis **Sensory Profile Matrix** (Smokiness, Citrus, Heat, Sweetness, Salinity) and morphs a live procedural SVG cocktail glass in real time.

- **Procedural SVG liquid engine:** Gradient stops, meniscus height, ice translucency, and garnish layers transition smoothly as ingredients change.
- **Dynamic rim particle shader:** Toggling between *Sea Salt*, *Tajín Chili-Lime*, *Black Lava Salt*, or *Clean Rim* updates crystalline SVG grain clusters along the glass lip.
- **Instant menu handoff:** Custom pours carry directly into the reservation summary so the bar team receives the exact spec.

Deep dive into the state model and SVG layers in [`ARCHITECTURE.md`](./ARCHITECTURE.md#2-interactive-margarita-craft-builder-engine).

</details>

<details>
<summary><strong>3. CSS Mask Reveal & Multi-Layer Parallax</strong> — Pinned <code>THE MARGARITA</code> editorial aperture</summary>

<br />

Mid-scroll, the viewport pins while an editorial CSS `mask-image` expands from a tight focal silhouette to a full-bleed atelier composition. Surrounding typography drifts outward on opposing parallax vectors (`ScrollTrigger` scrubbed `xPercent` and `opacity`), creating cinema-grade depth without WebGL overhead.

- **Single-pass compositing:** Only `mask-size`, `transform`, and `opacity` animate during the pinned window — zero reflows or repaints.
- **Responsive breakpoint calibration:** `gsap.matchMedia()` adapts pin distance and mask scale curves between desktop widescreen and mobile portrait layouts.

See the pin timeline diagram in [`ARCHITECTURE.md`](./ARCHITECTURE.md#3-pinned-css-mask-reveal--parallax).

</details>

<details>
<summary><strong>4. Agave Obsidian Design System</strong> — High-contrast editorial tokens & <code>Bebas Neue</code> display architecture</summary>

<br />

SALINA pairs a deep obsidian canvas with high-chroma agave and chili accents calibrated for WCAG-legible contrast and tactile luxury.

| Token | Hex | Role |
| :--- | :--- | :--- |
| `agave-obsidian` | `#070C09` | Primary viewport canvas & deep atmospheric ground |
| `agave-lime` | `#C9F25C` | Primary interactive accent, active telemetry & CTAs |
| `fuego-chili` | `#E85D2A` | Heat indicators, Tajín rim highlights & kinetic emphasis |
| `reposado-gold` | `#E4B85C` | Aged spirit badges, editorial borders & warm highlights |
| `salt-linen` | `#F6F2E9` | Display headlines (`Bebas Neue`) & primary editorial copy |

Full token architecture and Tailwind CSS 4 `@theme` mapping in [`ARCHITECTURE.md`](./ARCHITECTURE.md#4-agave-obsidian-design-system).

</details>

---

## Signature Margaritas & Atelier Visuals

<div align="center">

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./salina/drink1.png" alt="Salina Classic Margarita" width="100%" />
      <br />
      <strong>Salina Classic Margarita</strong>
      <br />
      <sub>Highland Blanco Agave · Fresh Key Lime · Organic Agave Nectar · Maldon Sea Salt</sub>
    </td>
    <td align="center" width="50%">
      <img src="./salina/drink2.png" alt="Oaxaca Smoke Margarita" width="100%" />
      <br />
      <strong>Oaxaca Smoke Margarita</strong>
      <br />
      <sub>Artisanal Espadín Mezcal · Charred Grapefruit · Smoked Sea Salt Rim</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./salina/drink3.png" alt="Hibiscus Fuego Margarita" width="100%" />
      <br />
      <strong>Hibiscus Fuego Margarita</strong>
      <br />
      <sub>Reposado Tequila · Jamaica Reduction · Habanero Tincture · Tajín Rim</sub>
    </td>
    <td align="center" width="50%">
      <img src="./salina/drink4.png" alt="Golden Piña Margarita" width="100%" />
      <br />
      <strong>Golden Piña Margarita</strong>
      <br />
      <sub>Añejo Agave · Roasted Pineapple · Yuzu Zest · Reposado Gold Dust</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./salina/under-img.jpg" alt="Art Mask Reveal" width="100%" />
      <br />
      <strong>Art Mask Reveal</strong>
      <br />
      <sub>Pinned <code>THE MARGARITA</code> CSS mask aperture</sub>
    </td>
    <td align="center" width="50%">
      <img src="./salina/abt5.png" alt="Blue Agave Fields" width="100%" />
      <br />
      <strong>Blue Agave Fields</strong>
      <br />
      <sub>Jalisco terroir editorial storytelling section</sub>
    </td>
  </tr>
</table>

</div>

---

## System Architecture

```mermaid
flowchart TD
    A["Visitor Entry (React 19 + Vite 6)"] --> B["Hero Choreography"]
    B --> B1["GSAP SplitText Kinetic Headline"]
    B --> B2["ScrollTrigger Video Scrubbing"]
    B2 --> C["Pinned CSS Mask Reveal (THE MARGARITA)"]
    C --> D["Signature Menu & Parallax Gallery"]
    D --> E["Interactive Margarita Craft Builder"]
    E --> E1["Sensory Profile Matrix Engine"]
    E --> E2["Procedural SVG Glass, Liquid & Rim"]
    E1 --> F["Glassmorphic Table Reservation Drawer"]
    E2 --> F
    F --> G["Confirmed Atelier Booking State"]
```

For full timeline math, state transitions, and CSS token definitions, read [`ARCHITECTURE.md`](./ARCHITECTURE.md).

---

## Performance Scorecard

| Metric | Benchmark | Verification |
| :--- | :--- | :--- |
| **Production Build Time** | `769ms` | Vite 6 rollup production bundle |
| **Runtime Console Errors** | `0` | Clean hydration, zero warnings or leaked listeners |
| **Animation Frame Rate** | `60 FPS` | GPU-composited GSAP `ScrollTrigger` & `SplitText` |
| **CSS Architecture** | Tailwind CSS 4 | Native `@theme` design tokens, zero runtime CSS-in-JS |
| **Core Stack** | React 19 + GSAP 3.13 | Scoped `useGSAP()` lifecycle with `matchMedia()` |

---

## Contribute-to-Unlock Full Source Code

SALINA runs on a **Contribute-to-Unlock** open-craft model:

- **Public `main` branch (this repository):** Live interactive experience, full-resolution visual assets (`./salina/`), motion architecture blueprints (`ARCHITECTURE.md`), and contribution tracks.
- **Full Editable Source Code:** Complete React 19 + Vite 6 + Tailwind CSS 4 + GSAP 3.13 codebase (including all `ScrollTrigger` timelines, procedural SVG Craft Builder components, and the glassmorphic reservation engine) is unlocked for verified community contributors.

**How to unlock access in 3 steps:**
1. **Star** this repository to support the project and follow upcoming releases.
2. Pick a contribution track in [`CONTRIBUTING.md`](./CONTRIBUTING.md) — motion concepts, accessibility audits, new signature craft recipes, localization, or engineering RFCs.
3. Submit a qualifying Issue or Pull Request. Once reviewed and accepted, you receive direct access to the complete editable source repository.

Read the full unlock criteria and submission templates in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

---

## Share SALINA

If this build sparked an idea for your next motion-driven interface, share it with your engineering and design circle:

<div align="center">

<a href="https://twitter.com/intent/tweet?text=Just%20explored%20SALINA%20%E2%80%94%20an%20Agave%20%26%20Margarita%20Atelier%20built%20with%20React%2019%2C%20Vite%206%2C%20Tailwind%20CSS%204%20%26%20GSAP%203.13%20(Scroll-scrubbed%20video%2C%20SplitText%2C%20CSS%20Mask%20Reveal%20%2B%20live%20SVG%20Craft%20Builder).%0A%0ALive%20demo%3A%20https%3A%2F%2Fannoris.github.io%2Fsalina%2F%0ARepo%3A%20https%3A%2F%2Fgithub.com%2Fannoris%2Fsalina%0A%0A%23GSAP%20%23React19%20%23WebDesign%20%23Awwwards%20%23CreativeCoding%20%23TailwindCSS">
  <img src="https://img.shields.io/badge/SHARE_ON_X-070C09?style=for-the-badge&logo=x&logoColor=F6F2E9&labelColor=070C09&color=1B241E" alt="Share on X" height="34" />
</a>
&nbsp;
<a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fannoris%2Fsalina">
  <img src="https://img.shields.io/badge/SHARE_ON_LINKEDIN-070C09?style=for-the-badge&logo=linkedin&logoColor=C9F25C&labelColor=070C09&color=1B241E" alt="Share on LinkedIn" height="34" />
</a>

</div>

---

<div align="center">
  <sub>Crafted with precision by <a href="https://github.com/annoris">annoris</a> · Explore the live experience at <a href="https://annoris.github.io/salina/">annoris.github.io/salina</a></sub>
</div>
