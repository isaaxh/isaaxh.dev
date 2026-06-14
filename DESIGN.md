# Design System

## Design Philosophy

Dark, minimal, modern portfolio for a software developer. The design should feel like it belongs to someone who writes code — not a generic template. A monospace accent typeface for technical labels is the signature element that grounds the design in the developer's world. Everything else stays quiet and disciplined.

**Avoid:** Near-black background with a single bright accent is one of the most recognizable AI-generated design patterns. This design differentiates by using warm-shifted neutrals (not pure cold gray), a monospace type accent (specific to the subject), and restrained accent color usage — the purple appears sparingly, not everywhere.

## Typography

| Role | Font | Weight | Tracking | Usage |
|------|------|--------|----------|-------|
| Display | Inter | 700–800 | tight (-0.025em) | Hero heading, page titles |
| Body | Inter | 400–500 | normal | Paragraphs, descriptions |
| Mono accent | JetBrains Mono | 400–500 | normal | Section labels, tech tags, nav items, code |

**Scale:**
- `text-xs` — 12px, mono labels
- `text-sm` — 14px, secondary text, tags
- `text-base` — 16px, body
- `text-lg` — 18px, subheadings
- `text-xl` — 20px, section headings
- `text-2xl` — 24px, page headings (desktop)
- `text-4xl` — 36px, hero heading (desktop)
- `text-5xl` — 48px, hero name (desktop), scales down on mobile

**Line height:** 1.6 body, 1.15 headings

**Pairing rationale:** Inter for readability at all sizes. JetBrains Mono as an accent type ties the design to software — it's the typeface developers read and write in daily. Mono is used only for short labels and tags, never for body text.

## Colors (OKLCH)

Using OKLCH for perceptually uniform colors with a warm-neutral dark palette.

| Token | OKLCH | Hex fallback | Usage |
|-------|-------|-------------|-------|
| `--color-background` | `oklch(13% 0.005 285)` | `#0f0f11` | Page background |
| `--color-surface` | `oklch(17% 0.008 285)` | `#161618` | Cards, elevated sections |
| `--color-surface-hover` | `oklch(20% 0.01 285)` | `#1c1c1f` | Hover on surface elements |
| `--color-border` | `oklch(24% 0.01 285)` | `#242428` | Borders, dividers |
| `--color-border-hover` | `oklch(30% 0.01 285)` | `#38383d` | Border hover states |
| `--color-text-primary` | `oklch(93% 0.01 85)` | `#ede9e3` | Headings, primary text |
| `--color-text-secondary` | `oklch(65% 0.01 85)` | `#9b978f` | Body, descriptions, muted |
| `--color-accent` | `oklch(55% 0.25 290)` | `#9781f0` | Links, buttons, highlights |
| `--color-accent-hover` | `oklch(63% 0.22 290)` | `#ad99f5` | Hover states |
| `--color-accent-subtle` | `oklch(18% 0.04 290)` | `#1f1630` | Accent bg tint (active nav, code bg) |

**Accent usage rules:** Purple appears on interactive elements (links, buttons, active states) and small highlights only. Never as section backgrounds or large color blocks. The monospace type accent carries more personality than the color accent.

## Spacing

- Base unit: 4px
- Section vertical gap: 96px (desktop), 64px (mobile)
- Content max-width: 1152px
- Content horizontal padding: 24px (mobile), 48px (desktop)
- Card padding: 24px
- Component gap: 16px (stack/inline)

## Layout

- Single-column, full-width sections
- Content constrained to max-width, centered
- Mobile-first responsive: 640px / 768px / 1024px / 1280px
- Generous vertical rhythm between sections — let the content breathe

## Tailwind v4 Configuration

### CSS-first theme (`app.css`)

```css
@import "tailwindcss";

@theme {
  /* Font family tokens */
  --font-sans: "Inter", system-ui, -apple-system, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "Cascadia Code", monospace;

  /* Semantic color tokens (OKLCH) */
  --color-background: oklch(13% 0.005 285);
  --color-surface: oklch(17% 0.008 285);
  --color-surface-hover: oklch(20% 0.01 285);
  --color-border: oklch(24% 0.01 285);
  --color-border-hover: oklch(30% 0.01 285);
  --color-text-primary: oklch(93% 0.01 85);
  --color-text-secondary: oklch(65% 0.01 85);
  --color-accent: oklch(55% 0.25 290);
  --color-accent-hover: oklch(63% 0.22 290);
  --color-accent-subtle: oklch(18% 0.04 290);

  /* Focus ring */
  --color-ring: var(--color-accent);
  --color-ring-offset: var(--color-background);

  /* Border radius */
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;

  /* Animations */
  --animate-fade-in: fade-in 0.3s ease-out;
  --animate-slide-up: slide-up 0.4s ease-out;

  @keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  @keyframes slide-up {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }
}

/* Dark mode — dark is default, no toggle needed */
@custom-variant dark (&:where(.dark, .dark *));

@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply bg-background text-text-primary antialiased font-sans;
  }
}
```

### Utility function (`lib/utils.ts`)

```typescript
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

## Components

### Navbar
- Fixed top, transparent with backdrop blur on scroll
- Name/logo left in `font-mono text-sm uppercase tracking-widest`
- Nav links right in `font-mono text-sm uppercase tracking-wider`
- Active link: `text-accent`
- Mobile: hamburger menu, slides in from right

### Hero
- Full viewport height, centered
- Name in `font-sans text-5xl font-extrabold tracking-tight`
- Tagline in `font-sans text-lg text-text-secondary` below
- CTA buttons: outlined and accent-filled variants

### Section Heading
- Label above in `font-mono text-xs uppercase tracking-widest text-accent`
- Heading in `font-sans text-2xl font-semibold`
- Description in `text-text-secondary` below

### Project Card
- `bg-surface border border-border rounded-lg` with `padding-6`
- Project name in `font-sans text-lg font-semibold`
- Description in `text-sm text-text-secondary`
- Tech tags in `font-mono text-xs text-accent`
- GitHub link icon bottom right
- Hover: `border-accent`, slight translate-y, `transition-all duration-200`

### Contact Form
- `bg-surface border border-border rounded-lg`
- Input: `bg-background border-border rounded-md` → focus: `border-accent ring-accent ring-offset-background`
- Labels: `font-mono text-xs uppercase tracking-wider text-text-secondary`
- Submit: `bg-accent text-background font-mono text-sm uppercase tracking-wider hover:bg-accent-hover`
- Success/error states below form in `text-sm`

### Footer
- `border-t border-border` separator
- Name/copyright left in `text-text-secondary text-sm`
- Social links right in `text-text-secondary hover:text-accent`

## Animations (Framer Motion)

- **Scroll reveal:** Fade in + slide up (12px) with `client:visible`, 0.4s ease-out
- **Hover cards:** Scale 1.01, border transition to accent, 200ms
- **Focus inputs:** Border color transition to accent, 200ms
- **No page transitions** — keep it snappy
- **Respect `prefers-reduced-motion`** — disable transforms for users who prefer it

## Accessibility

- Visible focus rings: `focus-visible:ring-2 ring-accent ring-offset-2 ring-offset-background`
- Color contrast: all text tokens meet WCAG AA against their backgrounds
- Semantic HTML: `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Skip-to-content link hidden but focusable
- `aria-label` on icon-only links
- `prefers-reduced-motion` media query disables animations