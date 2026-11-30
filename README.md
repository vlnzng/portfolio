# Valentin Lenzing · Portfolio

The source of [valentinlenzing.com](https://valentinlenzing.com), the portfolio of Valentin
Lenzing, AI-native Product Designer (UX/UI & Code) near Berlin.

**From complex requirements to working products.**

[![Valentin Lenzing portfolio hero on desktop: V/L wordmark, AI-native Product Designer, "From complex requirements to working products." and portrait](docs/preview.webp)](https://valentinlenzing.com)

**Live:** [valentinlenzing.com](https://valentinlenzing.com) · **Contact:**
[LinkedIn](https://www.linkedin.com/in/valentinlenzing) or the email on the site

**Case studies:**
[Fair Monetisation Risk Assessment Tool](https://valentinlenzing.com/work/fair-monetisation/) ·
[RunForRecht](https://valentinlenzing.com/work/runforrecht/) ·
[ToolSynergy](https://valentinlenzing.com/work/toolsynergy/) ·
[Portfolio Website](https://valentinlenzing.com/work/portfolio-website/)

## At a glance

- **One page, five panels** (Hero, About, Work, Process, Contact), a case-study modal and two
  legal pages.
- **Two layouts:** on desktop the wordmark morphs and the page pans sideways; phones, portrait
  tablets and reduced motion get a plain vertical page.
- **~12 KB of bundled client JavaScript** loads eagerly on `/`; the desktop engine
  (`desktop-engine.ts`) is dynamically imported only where it runs.
- **Production Lighthouse (automated, Nov 2026):** mobile `98 / 100 / 100 / 100`, desktop
  `100 / 100 / 100 / 100` _(Performance / Accessibility / Best Practices / SEO)_.
- **No template, no UI or CSS framework.**

## Stack

| Layer     | Choice                                                             |
| --------- | ------------------------------------------------------------------ |
| Framework | Astro 7 (static output)                                            |
| Languages | Strict TypeScript (`src/scripts/`), Node.js ESM (`scripts/*.mjs`)  |
| Content   | `@astrojs/mdx` 8 content collection                                |
| Motion    | Lenis + GSAP ScrollTrigger (desktop only)                          |
| Styling   | Vanilla CSS with custom properties                                 |
| Type      | Lora and Inter, self-hosted via `@fontsource-variable`             |
| Images    | `astro:assets` + sharp 0.35, WebP only                             |
| Hosting   | Vercel, headers and caching in `vercel.json`                       |

## Architecture & code highlights

- [`src/scripts/desktop-engine.ts`](src/scripts/desktop-engine.ts): two-phase desktop scroll
  engine (wordmark morph, then a horizontal pan via wheel, trackpad with
  `gestureOrientation: 'both'` or arrow keys), dynamically imported on desktop only.
- [`src/scripts/media.ts`](src/scripts/media.ts): one layout boundary string, repeated verbatim
  in component `<style>` blocks and image `sizes` attributes and negated in JS instead of
  integer complements (page zoom produces fractional widths that fall between them). Checked
  across `src/` and the shipped CSS.
- [`src/content.config.ts`](src/content.config.ts) and [`src/scripts/modal.ts`](src/scripts/modal.ts):
  typed MDX case studies behind real `/work/<slug>/` links, with History API sync, an `inert`
  background, a focus trap, Escape to close and connection-aware idle preloading of case assets.
- [`src/styles/tokens.css`](src/styles/tokens.css): the single gold accent (`#D9B36C`), `--up`
  large-screen scaling and self-hosted variable Lora and Inter (no Google CDN).
- [`scripts/verify-build.mjs`](scripts/verify-build.mjs) and [`vercel.json`](vercel.json): the
  release gate (`npm run verify`: strict `astro check`, the build and 7 assertions on `dist/`)
  plus security headers and revalidation for `/assets/*`.

## How it is built

Architecture, design system, interaction model and product decisions are mine; AI coding agents
accelerate implementation and verification within explicit repo rules.

1. **Concept and design first:** positioning, copy, visual system and scroll choreography.
2. **Repo guardrails:** [`CLAUDE.md`](CLAUDE.md) documents stack, conventions and commit rules;
   [`PLAN.md`](PLAN.md) tracks the roadmap.
3. **Iterative implementation on `dev`** with Claude Code, in small, reviewable diffs.
4. **Review and release:** local diff review plus `npm run verify`, then `main` fast-forwards to
   `dev` and Vercel deploys it to production at `valentinlenzing.com`.

## Repository layout

```
src/
├── components/        # Hero, About, ShowcaseCard, ShowcaseModal, Contact, ...
├── content/showcases/ # the four case studies as MDX
├── layouts/           # BaseLayout, LegalLayout
├── pages/             # index, work/[slug], imprint, privacy, 404
├── scripts/           # client modules: scroll.ts, desktop-engine.ts, media.ts, modal.ts, ...
└── styles/            # tokens.css, global.css, legal.css
scripts/               # Node build scripts: gen:assets, gen:diagrams, verify-build.mjs
public/assets/         # case hero images, in-body figures and PDFs
docs/preview.webp      # this README's preview (not part of the site)
```

## Copyright & Credits

Public repository for code inspection. Source code, design and content © Valentin Lenzing (all
rights reserved).

Typefaces: Lora by Cyreal and Inter by Rasmus Andersson, both under the SIL Open Font
License 1.1.
