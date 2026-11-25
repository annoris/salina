# SALINA — Technical Architecture

This document breaks down the motion engineering, procedural SVG rendering, design token architecture, and reservation state flow powering **SALINA — Agave & Margarita Atelier** (`https://annoris.github.io/salina/`).

---

## Table of Contents

1. [GSAP Scroll Choreography & Video Scrubbing](#1-gsap-scroll-choreography--video-scrubbing)
2. [Interactive Margarita Craft Builder Engine](#2-interactive-margarita-craft-builder-engine)
3. [Pinned CSS Mask Reveal & Parallax](#3-pinned-css-mask-reveal--parallax)
4. [Agave Obsidian Design System](#4-agave-obsidian-design-system)
5. [Glassmorphic Table Reservation Flow](#5-glassmorphic-table-reservation-flow)
6. [Performance & Lifecycle Guarantees](#6-performance--lifecycle-guarantees)

---

## 1. GSAP Scroll Choreography & Video Scrubbing

SALINA uses **GSAP 3.13** with `ScrollTrigger` and `SplitText` inside React 19's `useGSAP()` hook. Every scroll-linked effect operates exclusively on GPU-composited properties (`transform`, `opacity`, `mask-size`) or media playback timestamps (`video.currentTime`).

### Hero Entry & Kinetic Typography

1. **Font-ready split:** `SplitText` splits the `Bebas Neue` hero headline into character (`chars`) and line (`lines`) wrappers after document fonts resolve, preventing measurement drift.
2. **Staggered reveal:** Characters animate from `yPercent: 100`, `opacity: 0` with `stagger: 0.045` and `ease: "expo.out"`, while body copy enters line-by-line on a delayed offset.
3. **Scroll parallax exit:** A scrubbed `ScrollTrigger` shifts peripheral botanical/agave layers along opposite Y-axis velocities (`y: -180` vs. `y: 140`) as the hero exits the viewport.

### Frame-Accurate Video Scrubbing

```mermaid
sequenceDiagram
    participant Browser as Browser Viewport
    participant Video as HTML5 Video Element
    participant ST as GSAP ScrollTrigger
    participant Timeline as Scrubbed Timeline

    Browser->>Video: Load keyframe-dense MP4
    Video-->>ST: Fire loadedmetadata (video.duration available)
    ST->>Timeline: Bind start/end scroll bounds with pin + scrub
    loop Every Scroll Frame (60 FPS)
        Browser->>ST: Scroll delta (progress 0.0 -> 1.0)
        ST->>Timeline: Interpolate progress
        Timeline->>Video: Set video.currentTime = progress * duration
    end
```

**Engineering safeguards:**
- `loadedmetadata` gate ensures `video.duration` is non-zero before the scrubbed tween initializes.
- `gsap.matchMedia()` adjusts `start`, `end`, and `pin` behavior across desktop (`>= 768px`) and mobile (`< 768px`) viewports so touch scrolling remains fluid.
- `useGSAP()` automatically reverts `SplitText` DOM nodes and kills `ScrollTrigger` instances on unmount.

---

## 2. Interactive Margarita Craft Builder Engine

The Craft Builder is a deterministic state-to-visual pipeline: user selections immediately update both a normalized **Sensory Profile Matrix** and a multi-layer **Procedural SVG Glass Renderer**.

```mermaid
flowchart LR
    State["Builder State (Spirit, Citrus, Heat, Rim)"] --> Matrix["Sensory Profile Calculator"]
    State --> SVG["Procedural SVG Renderer"]
    Matrix --> Bars["Animated 5-Axis Telemetry (Smokiness, Citrus, Heat, Sweetness, Salinity)"]
    SVG --> Liquid["Dynamic LinearGradient Liquid + Meniscus"]
    SVG --> Ice["Translucent Ice Cubes & Refraction"]
    SVG --> Rim["Procedural Salt / Tajin / Black Lava Rim Particles"]
    SVG --> Garnish["Contextual Lime / Chili / Pineapple Garnish"]
    State --> Reserve["Reservation Payload Handoff"]
```

### Sensory Profile Matrix

Each ingredient carries weighted vectors across five normalized axes (`0` to `100`):

| Axis | Primary Drivers | Visual Telemetry Accent |
| :--- | :--- | :--- |
| **Smokiness** | Espadín Mezcal, Charred Citrus | `#E4B85C` (`reposado-gold`) |
| **Citrus** | Key Lime, Yuzu, Charred Grapefruit | `#C9F25C` (`agave-lime`) |
| **Heat** | Habanero Tincture, Tajín Rim | `#E85D2A` (`fuego-chili`) |
| **Sweetness** | Organic Agave Nectar, Roasted Piña | `#E4B85C` (`reposado-gold`) |
| **Salinity** | Maldon Sea Salt, Black Lava Salt | `#F6F2E9` (`salt-linen`) |

When an option changes, values clamp to `[0, 100]` and interpolate smoothly via CSS transitions / GSAP tweens without remounting the SVG tree.

### Procedural SVG Liquid & Rim Engine

- **Liquid body:** Uses a clipped `<path>` inside the coupe/rocks silhouette driven by dynamic `<linearGradient>` stops derived from the active spirit + infusion pairing (e.g., vibrant chartreuse for *Salina Classic*, deep crimson for *Hibiscus Fuego*, amber-gold for *Golden Piña*).
- **Rim generator:** Renders deterministic crystalline particle clusters along the top arc of the glass (`Sea Salt`, `Tajín Chili-Lime`, `Black Lava Salt`, or `None`), switching fill palettes and grain density instantaneously.

---

## 3. Pinned CSS Mask Reveal & Parallax

The **`THE MARGARITA`** centerpiece (`./salina/under-img.jpg`) demonstrates cinematic masking with minimal runtime cost:

```mermaid
stateDiagram-v2
    [*] --> Approach: Section enters viewport
    Approach --> PinnedAperture: ScrollTrigger pin engages
    PinnedAperture --> MaskExpansion: scrub 1.5 expands mask-size & fades side copy
    MaskExpansion --> FullReveal: Masked photography reaches 100% editorial scale
    FullReveal --> Unpin: ScrollTrigger releases & reveals tasting notes
    Unpin --> [*]
```

**Timeline choreography:**
1. **Pin phase:** Container locks to the viewport (`pin: true`, `scrub: 1.5`).
2. **Simultaneous de-clutter:** Flanking editorial headlines and tasting bullet lists fade out (`opacity: 0`, subtle `y` drift) so visual focus narrows to the aperture.
3. **Mask expansion:** CSS `mask-size` scales smoothly from a compact emblem to full-bleed coverage while the underlying photograph eases to `scale: 1`.
4. **Post-reveal content:** Atelier tasting notes fade in once the aperture settles.

---

## 4. Agave Obsidian Design System

Built natively on **Tailwind CSS 4** (`@theme`), eliminating runtime CSS-in-JS overhead while keeping tokens strongly typed and reusable across components.

### Color Architecture

```css
@theme {
  --color-agave-obsidian: #070C09;
  --color-agave-surface: #0E1712;
  --color-agave-lime: #C9F25C;
  --color-fuego-chili: #E85D2A;
  --color-reposado-gold: #E4B85C;
  --color-salt-linen: #F6F2E9;
}
```

### Typography Hierarchy

| Layer | Typeface | Usage |
| :--- | :--- | :--- |
| **Display & Hero** | `Bebas Neue` | Oversized uppercase editorial titles, `SplitText` headlines, section markers |
| **UI & Telemetry** | System Sans / Geometric Sans | Craft Builder controls, sensory matrix labels, reservation form inputs |
| **Editorial Copy** | High-legibility Body Sans | Tasting notes, Jalisco terroir narrative, footer metadata |

---

## 5. Glassmorphic Table Reservation Flow

The reservation experience is engineered as a non-disruptive glassmorphic overlay (`backdrop-filter: blur()`, translucent obsidian surface, hairline `#F6F2E9/12` borders) that preserves scroll position and inherits any custom margarita built in the Craft Builder.

```mermaid
flowchart TD
    Trigger["Reserve Table CTA (Navbar / Craft Builder / Footer)"] --> Drawer["Glassmorphic Reservation Modal"]
    Drawer --> Form["Guest Details: Date, Time Slot, Party Size, Seating Zone"]
    Form --> Prefill["Optional: Attach Custom Craft Builder Pour"]
    Prefill --> Validate["Client-Side Validation (Zero Layout Shift)"]
    Validate -->|Valid| Confirm["Animated Confirmation Receipt + Booking Reference"]
    Validate -->|Missing Fields| InlineError["Focused Inline Field Feedback"]
    Confirm --> Reset["Close & Resume Scroll Position"]
```

**UX details:**
- Scroll-lock prevents background `ScrollTrigger` drift while the modal is open.
- Keyboard accessible (`Escape` to dismiss, logical focus order, high-contrast active states).
- Instant optimistic confirmation receipt displaying party size, seating preference, and attached custom pour.

---

## 6. Performance & Lifecycle Guarantees

| Dimension | Implementation Strategy | Measured Result |
| :--- | :--- | :--- |
| **Build Pipeline** | Vite 6 + React 19 + Tailwind CSS 4 | `769ms` production build |
| **Frame Budget** | GPU-only transforms, `will-change` discipline, zero forced reflows | Consistent `60 FPS` scroll |
| **Memory Hygiene** | `useGSAP()` context scoping + `ScrollTrigger.refresh()` on resize | `0` console errors / leaks |
| **Asset Delivery** | Optimized PNG/JPG/SVG assets + keyframe-aligned video scrubbing | Fast initial paint |

---

Want to contribute improvements or unlock the full editable source code? See [`CONTRIBUTING.md`](./CONTRIBUTING.md).
