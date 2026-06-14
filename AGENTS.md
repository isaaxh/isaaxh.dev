# AGENTS.md

## Project

Portfolio site with contact form. See `.agents/skills/plans/plan.md` and `.agents/skills/plans/executionPlans.md` for full plan and phased execution details.

### Tech stack

- **Astro** + Tailwind CSS + Framer Motion (via `@astrojs/react` with `client:visible` directives)
- **Resend** for contact form email delivery
- **Vercel** for deployment

### Pages

Home, About, Projects, Contact

### Key architectural decisions

- Static site — no database, no CMS. Content lives in Markdown/component files
- No blog feature
- Project data stored in `src/data/projects.json` — GitHub repo links + brief summaries
- Contact form POSTs to `src/pages/api/contact.ts`, sends via Resend (`RESEND_API_KEY` env var)
- About page includes a photo (placeholder for now)
- Animations: subtle micro-interactions only. No heavy page transitions or 3D
- Design system: `DESIGN.md`

## Workflow rules

- Always ask clarifying questions — never assume design, tech stack, or features
- Use sub-agents to implement features; act as coordinator
- After completing features, always run lint, type check, and build to verify code quality
- If no testing tools exist in the project, ask the user whether testing should be skipped