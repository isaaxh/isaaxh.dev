# Portfolio Site — Finalized Plan

## Overview

- **Purpose:** Portfolio + contact form
- **Audience:** Potential employers, clients, fellow developers
- **Style:** Dark, minimal, modern, subtle micro-interactions
- **Content:** Software projects
- **Branding:** Personal name
- **Existing assets:** None

## Tech Stack

- **Framework:** Astro
- **Styling:** Tailwind CSS v4 (CSS-first `@theme` config, OKLCH colors, semantic tokens)
- **Fonts:** Inter (body/display) + JetBrains Mono (monospace accent for labels, tags, nav)
- **Animations:** Framer Motion (subtle micro-interactions via `@astrojs/react` + `client:visible`)
- **Contact Form:** Resend (email delivery)
- **Deployment:** Vercel

## Pages

1. Home
2. About
3. Projects
4. Contact

## Decisions Log

- Single site for portfolio (blog feature removed)
- Subtle animations only (no heavy page transitions or 3D)
- Contact form sends emails via Resend
