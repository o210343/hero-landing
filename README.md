# Hero Landing

Scroll-driven hero landing page — React + TypeScript + Vite + Tailwind CSS v4.

## Setup

```bash
npm install
npm run dev
```

## One manual step: the display font

The floating headline ("Unleash The / Full Power") uses a custom font called
**Dirtyline 36 Days of Type 2022**. This build environment has no internet
access, so the `.woff2` file itself could not be downloaded for you.

To finish the look:

1. Get `Dirtyline-36daysoftype-2022.woff2` (search the font name — it's a
   free display font from the "36 Days of Type" community project) or swap
   in any bold display font you like.
2. Drop the file into `public/Dirtyline-36daysoftype-2022.woff2`.

Until you add it, the browser will silently fall back to sans-serif for that
headline — everything else (layout, animation, timing) works as-is.

## What's included

- `src/components/ScrollVideo.tsx` — fixed background video, scroll-scrubbed
  via `requestAnimationFrame`, with HLS.js support and mouse parallax.
- `src/components/ScrollFloat.tsx` — the big headline, split into
  per-character spans that fade/scale out on scroll via GSAP ScrollTrigger.
- `src/components/PillNav.tsx` — the pill-shaped nav with hover fill
  animation, entry animation, logo spin, and a mobile hamburger menu.
- `src/components/GlassPanel.tsx` — the frosted glass panel that slides up
  from below, with a subtle 3D mouse-tilt effect and an infinite brand
  marquee.

## Notes

- The background video URL is already wired up in `src/App.tsx` and points
  at the CloudFront asset from the brief — no local video file needed.
- Manrope and Instrument Serif load from Google Fonts automatically.
- Tailwind v4's `@theme` block (in `src/index.css`) defines the custom font
  tokens and the marquee keyframes.
