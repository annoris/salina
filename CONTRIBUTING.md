# Contributing to SALINA — Contribute-to-Unlock Guide

Thank you for your interest in **SALINA — Agave & Margarita Atelier**.

SALINA operates on a **Contribute-to-Unlock** open-craft model: this public `main` branch showcases the live interactive experience (`https://annoris.github.io/salina/`), full architectural documentation, and visual assets, while **verified contributors unlock direct access to the complete editable React 19 + Vite 6 + Tailwind CSS 4 + GSAP 3.13 source repository**.

---

## How Contribute-to-Unlock Works

```mermaid
flowchart LR
    A["1. Star & Explore Live Demo"] --> B["2. Choose a Contribution Track"]
    B --> C["3. Open an Issue or PR"]
    C --> D["4. Maintainer Review"]
    D --> E["5. Full Source Code Access Unlocked"]
```

1. **Star the repository** (`https://github.com/annoris/salina`) and explore the [live experience](https://annoris.github.io/salina/) along with [`ARCHITECTURE.md`](./ARCHITECTURE.md).
2. **Choose a contribution track** from the high-impact areas below.
3. **Submit a qualifying Pull Request or technical Issue/RFC** following our quality guidelines.
4. **Receive maintainer approval:** Once your contribution is reviewed and accepted, you will be granted full access to the editable source repository and credited in our contributors list.

---

## High-Impact Contribution Tracks

Pick the track that best fits your craft:

### 1. Motion & GSAP Engineering RFCs
- Propose new `ScrollTrigger` choreography, micro-interactions, or `SplitText` transitions for desktop and mobile viewports.
- Submit performance benchmarks or frame-budget optimizations (e.g., `prefers-reduced-motion` fallbacks, video preloading heuristics, or `gsap.matchMedia()` refinements).

### 2. Margarita Craft Builder Recipes & Sensory Profiles
- Design new signature agave cocktails with balanced 5-axis sensory matrices (`Smokiness`, `Citrus`, `Heat`, `Sweetness`, `Salinity`), color stop palettes, rim specs, and garnish concepts.
- Propose SVG glass silhouettes or procedural rim particle enhancements.

### 3. Accessibility (a11y) & Responsive Audits
- Conduct a thorough keyboard navigation, screen-reader (`ARIA`), contrast ratio, or mobile Safari/Chrome scroll audit of `https://annoris.github.io/salina/`.
- Submit an actionable Issue with exact reproduction steps, viewport dimensions, and recommended fixes.

### 4. Documentation, Localization & Architecture Diagrams
- Expand [`ARCHITECTURE.md`](./ARCHITECTURE.md) with deeper implementation notes, sequence diagrams, or motion timing breakdowns.
- Contribute international translations of the README or tasting menu copy (e.g., Spanish, French, Japanese, Portuguese).

### 5. Community Showcase & Technical Breakdowns
- Publish a high-signal technical breakdown, video walkthrough, or case study analyzing SALINA's motion architecture on X, LinkedIn, Dev.to, or YouTube, and link it via a GitHub Discussion / Issue.

---

## Submission Workflow

### Submitting a Pull Request
1. Fork `https://github.com/annoris/salina`.
2. Create a descriptive branch from `main`:
   ```bash
   git checkout -b feat/craft-builder-mezcal-recipe
   ```
3. Make focused, well-documented changes. Keep copy crisp, editorial, and free of placeholder text.
4. Open a Pull Request against `main` using a clear title and summary:
   - **What changed:** Concise overview of your contribution.
   - **Why it matters:** Impact on user experience, motion craft, accessibility, or documentation.
   - **Verification:** Screenshots, benchmarks, or test notes where applicable.

### Opening a Technical Issue or Audit
Use clear, structured headings:
- **Track:** `[Motion RFC]`, `[Craft Recipe]`, `[a11y Audit]`, or `[Docs]`
- **Context:** Target section of `https://annoris.github.io/salina/` or `ARCHITECTURE.md`
- **Proposal / Findings:** Detailed, reproducible, and actionable engineering notes

---

## Quality Standards

To keep SALINA at an Awwwards-grade engineering bar, every qualifying contribution should meet these standards:

- **Signal over noise:** Meaningful engineering, design, or documentation value (trivial typo-only PRs do not qualify for source unlock).
- **Editorial craft:** Clean typography, clear Markdown hierarchy, and concise technical writing.
- **Performance mindset:** Any motion or UI proposal must respect a `60 FPS` frame budget and `prefers-reduced-motion` accessibility.
- **Respectful collaboration:** Constructive, concise, and professional communication in all issues and reviews.

---

## Unlocking Access & Recognition

Once your Pull Request is merged or your technical audit/RFC is marked `accepted-contributor`:
- A maintainer will comment on your PR/Issue with your **full source access confirmation**.
- You will be invited directly to the complete editable repository containing all React 19 components, GSAP 3.13 timelines, Tailwind CSS 4 theme tokens, and build configuration.

Thank you for helping push the craft of motion-driven web engineering forward.
