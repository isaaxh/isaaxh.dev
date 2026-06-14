# Execution Plan

## Phase 0 — Project Scaffolding

- Initialize Astro project with Tailwind CSS integration
- Set up project structure (pages, components, layouts directories)
- Configure Tailwind with dark theme as default
- Install and configure `@astrojs/react` + Framer Motion
- Create base layout with navigation and footer

## Phase 1 — Layout & Navigation

- Create root layout (`src/layouts/BaseLayout.astro`) — dark theme, global styles, meta tags
- Create navigation component — links to Home, About, Projects, Contact
- Create footer component
- Set up shared layout structure
- Create reusable UI primitives (Button, Card, SectionHeading, etc.)

## Phase 2 — Pages

Each page built with content as static Markdown/component files (no CMS):

1. **Home** — Hero section with name, tagline, CTA links to Projects and Contact
2. **About** — Bio, skills, photo
3. **Projects** — Grid of project cards with brief summaries; project data stored in a data file with GitHub repo links
4. **Contact** — Form with name, email, message fields

## Phase 3 — Contact Form + Resend

- Set up Resend account and API key (stored as environment variable `RESEND_API_KEY`)
- Create Astro API endpoint (`src/pages/api/contact.ts`) that sends emails via Resend
- Wire up the contact form to POST to the API endpoint
- Add form validation (client-side) and success/error states

## Phase 4 — Animations & Polish

- Add Framer Motion micro-interactions:
  - Hover effects on project cards and buttons
  - Fade-in on scroll for sections
  - Focus/input animations on contact form
- Responsive design pass (mobile, tablet, desktop)
- Accessibility pass (semantic HTML, ARIA labels, keyboard nav, color contrast)

## Phase 5 — Deployment

- Create Vercel project and connect repo
- Set `RESEND_API_KEY` as environment variable in Vercel
- Configure domain (when ready)
- Deploy and verify

## Resolved Questions

1. **Project data** — Project cards link to external GitHub repos; project data stored in a data file (e.g. `src/data/projects.json`) where user provides repo links and brief summaries
2. **About content** — Include a photo
3. **Framer Motion approach** — Use `@astrojs/react` with `client:visible` directives

## Design Decisions

- **Fonts:** Inter (display/body) + JetBrains Mono (labels, tags, nav — signature element)
- **Colors:** OKLCH warm-neutral dark palette with purple accent (see `DESIGN.md` for full token list)
- **Accent:** Purple, used sparingly on interactive elements only — not as large color blocks
- **Signature:** Monospace type accent ties design to developer's world
- **Tailwind v4:** CSS-first `@theme` config, semantic tokens, `cn()` utility
- **No theme toggle:** Dark is default and only mode
- **Content max-width:** 1152px
- **Spacing base unit:** 4px
- **Git repo:** Initialize from the start
- **Domain:** Custom domain planned, start with `.vercel.app`
- **Design system:** `DESIGN.md`
