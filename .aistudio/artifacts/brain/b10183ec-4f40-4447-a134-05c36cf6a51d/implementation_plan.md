# Hero Cutout Replacement: Portrait Bayer Halftone & Spot-Red Eye Detail

Replace the hero lockup centerpiece cutout—currently derived from the Tokyo Ghoul artwork—with the user's monochrome portrait and four surrounding creature silhouettes, rendered as a canvas-processed bone-and-ink Bayer halftone cutout overlapping the `FAHMY / FEBRIAN` condensed lockup with `#E50000` spot-red eye details.

## User Review & Critical Decisions

> [!IMPORTANT]
> The following design choices were confirmed during clarification and govern this update. Review and click **Proceed** to apply the changes to the hero centerpiece cutout only.

- **Confirmed Decision 1 — Spot-Red Eye Targets**: Apply `#E50000` spot-red highlighting to **one eye on the portrait** (single-eye focal motif) **plus the eyes of all four devil silhouettes**, while keeping teeth and bone highlights crisp in `#ECEEF2`.
- **Confirmed Decision 2 — Creature Silhouettes Included**: **Preserve the full composition** containing the central portrait and all four surrounding devil silhouettes rather than cropping down to the portrait alone.
- **Confirmed Decision 3 — Halftone Treatment**: Process the uploaded portrait through the **4×4 Bayer ordered-dithering pipeline** into `#ECEEF2` (bone) and `#161616` (ink) tones so it matches the poster typography and inset panels seamlessly.
- **Focus Mode Scope**: Changes remain strictly scoped to the selected hero lockup stage and its overlapping canvas cutout (`#hero-cutout-wrap` / `#hero-cutout-canvas`); all navigation links, inset panels, lower credits, and the cream bio section below remain untouched.

## 1. Overview & Core Concept

- **What It Does**: Replaces the hero's canvas-rendered centerpiece with the user's own monochrome portrait flanked by four illustrated devil figures, lifted cleanly off its white studio backdrop onto a transparent canvas, dithered into bone/ink Bayer halftone dots, and accented with signal-red eyes.
- **Target Audience / Persona**: Creative directors, collaborators, and visitors viewing Fahmy Febrian Al Hafizh's editorial portfolio who expect an immediate, cohesive visual signature combining personal identity with dark graphic illustration.
- **Key Value**: Anchors the hero lockup with original personal imagery instead of third-party fan artwork while preserving the exact red-and-black halftone poster aesthetic.

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. On page load, the giant `FAHMY / FEBRIAN` condensed title slides upward out of its clip mask while the Bayer halftone cutout fades from crisp high-contrast grain into settled clarity overlapping the lower edge of the letters.
  2. Scrolling down shifts the hard `#E50000` / `#000000` split line and moves the cutout smoothly on the GPU (`translate3d`), respecting `prefers-reduced-motion`.
- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Brutalist neo-noir manga poster — stark two-tone print texture, sharp geometry, and disciplined spot-color restraint.
  - *Color Tokens & Contrast*:
    - `#E50000` (Red signal): Spot-red accent on one portrait eye and the four devil silhouettes' eyes, matching the upper hero field.
    - `#ECEEF2` (Bone): Primary halftone light dots, portrait highlights, devil teeth, and subtle silhouette separation halo where dark edges cross the `#161616` title letters or `#000000` lower backdrop.
    - `#161616` (Ink): Deep halftone shadow dots, portrait clothing, and creature bodies.
  - *Composition & Overlap*: Tightly crops excess white outer margins from the uploaded asset so the portrait head and upper two devil figures rise naturally over the lower half of `FEBRIAN` while the torso and lower devil figures anchor into the dark gradient zone.
  - *Silhouette Separation*: Because the black shirt, dark hair, and black devil silhouettes overlap both `#161616` display letters and the `#000000`–`#3A0000` lower field, a thin crisp `#ECEEF2` bone keyline/halo (or subtle edge rim) preserves every horn, wing, tail, and shoulder contour without melting into the background.
- **Interactive Feedback & Motion**: Preserves the existing `380ms` grain-settle entrance animation (`halftoneSettle`) and GPU-composited scroll parallax, disabled cleanly when `prefers-reduced-motion: reduce` is active.

## 3. Key Product Decisions & Trade-Offs

- **Decision 1 — Automated White-Backdrop Flood Removal with Enclosed Feature Protection**:
  - *Chosen Approach*: Seed transparent background removal from the canvas perimeter (plus narrow open gaps between silhouettes and shoulders) rather than stripping every white pixel globally.
  - *Why*: Global white removal would punch holes in the portrait's lit facial skin, highlights, and the devil silhouettes' enclosed teeth/eyes. Edge-seeded removal isolates the portrait and all four creatures while preserving enclosed details for halftone and spot-red rendering.
  - *Alternatives Considered*: Static CSS `mix-blend-mode` (rejected because `multiply` turns white skin red/black and fails across the red-to-black split boundary).
- **Decision 2 — Targeted Spatial Masks for Spot-Red Eyes**:
  - *Chosen Approach*: Apply `#E50000` spot-red selectively within calibrated pixel regions for the chosen portrait eye and each of the four devils' eyes (filtering on bright eye highlights inside dark surrounds for the creatures, and controlled luminance/iris bounds for the portrait eye).
  - *Why*: The uploaded photo is grayscale and has no existing red channel to threshold automatically; spatial region calibration guarantees accurate red placement without bleeding onto skin highlights or creature teeth.
  - *Alternatives Considered*: Embedding a pre-edited raster cutout (rejected because client-side Bayer dithering keeps dot scale sharp and native to the hero canvas resolution).

## 4. Technical Architecture & Data Strategy

```
┌───────────────────────────────────────────────────────────────────────────┐
│ Hero Lockup Stage (section#top > div.hero-grid > div.hero-lockup-stage)   │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │ Condensed Title Stack ("PORTFOLIO" + SVG "FAHMY" / "FEBRIAN")       │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                       ▲ Overlapped from below (z-index: 4)                │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │ Cutout Pipeline (#hero-cutout-wrap > canvas#hero-cutout-canvas)     │  │
│  │                                                                     │  │
│  │  [1. Tight Source Crop] ─▶ [2. Perimeter + Gap White Flood Alpha]   │  │
│  │          │                                  │                       │  │
│  │          ▼                                  ▼                       │  │
│  │  [3. Targeted Eye Regions]        [4. 4x4 Bayer Ordered Dither]     │  │
│  │   • 1 Portrait Eye -> #E50000      • Highlight/Mid -> #ECEEF2 Bone  │  │
│  │   • 4 Devil Eyes   -> #E50000      • Shadow/Body   -> #161616 Ink   │  │
│  │          │                                  │                       │  │
│  │          └──────────────▶ [5. Crisp Bone Edge Separation]           │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────────┘
```

- **Canvas Sizing & Aspect Ratio**: Adjust the `#hero-cutout-canvas` buffer and `.hero-cutout-wrap` aspect/overlap offsets to match the tight cropped proportions of the portrait + four devil figures on both desktop (`1440px`) and mobile (`390px`) so none of the outer creatures clip or crowd adjacent lower credits.
- **State & Reduced-Motion Mapping**: Rendering remains deterministic on image load, triggers the `is-grain-reveal` class only when `reducedMotion` is `false`, and leaves lightbox portfolio items and lower sections unchanged.
