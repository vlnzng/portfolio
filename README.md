# Valentin Lenzing · Portfolio

The source of [valentinlenzing.com](https://valentinlenzing.com), the portfolio of Valentin
Lenzing, AI-native Product Designer (UX/UI) near Berlin.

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

- **One page, five panels:** Hero, About, Work, Process and Contact, plus a full-screen
  case-study modal and two legal pages (`/imprint/`, `/privacy/`).
- **Two layouts:** on desktop the wordmark morphs into the top-left home mark and the page pans
  sideways (mouse wheel, horizontal trackpad swipe or arrow keys); phones, portrait tablets and
  reduced motion get a plain vertical page.
- **~12 KB of JavaScript** loads eagerly on `/` (checked against a 25 KB budget); the desktop
  scroll engine (`desktop-engine.ts`) is dynamically imported only where it runs.
- **Production Lighthouse (automated, Nov 2026):** mobile `98 / 100 / 100 / 100`, desktop
  `100 / 100 / 100 / 100` _(Performance / Accessibility / Best Practices / SEO)_.
- **No template, no UI or CSS framework:** Astro 7, strict TypeScript and vanilla CSS with
  custom properties.

## Architecture highlights

- **Two-phase desktop scroll engine:** `src/scripts/desktop-engine.ts` pairs Lenis
  (`gestureOrientation: 'both'`, with `overscroll-behavior-x: none` scoped to `html.lenis`) and
  GSAP ScrollTrigger. The dynamic import keeps mobile and reduced-motion bundles light.
- **Single layout boundary string:** `src/scripts/media.ts` defines one media query, repeated
  verbatim in component `<style>` blocks and responsive image `sizes` attributes and negated in
  JS instead of using integer complements like `min-width: 821px` (page zoom produces
  fractional widths that would fall between them). Verified automatically in `src/` and in the
  shipped CSS.
- **Case studies as typed MDX content:** four cases in `src/content/showcases/*.mdx`, validated
  by `src/content.config.ts`. Cards are real `<a href="/work/<slug>/">` links: plain clicks open
  the modal with `history.pushState` and Back/Forward sync, an `inert` background, a focus trap
  and Escape handling; modified clicks open a new tab. Case assets preload on idle once the
  visitor approaches Work (skipped on Save-Data and 2G), and `/work/<slug>/` canonicals point
  to `/`.
- **Design tokens and self-hosted type:** `src/styles/tokens.css` defines the single gold accent
  (`#D9B36C`) and the `--up` large-screen scaling; shapes stay square by convention. Variable
  Lora and Inter load via `@fontsource-variable` with zero Google CDN requests.
- **Automated release gate (`npm run verify`):** a strict
  `astro check --minimumFailingSeverity hint`, the production build and seven assertions on
  `dist/`: internal links, assets and sitemap entries resolve; exact boundary parity with no
  range queries or complements; no AVIF; eager JS ≤ 25 KB; outlined text in all SVGs; valid
  `</body></html>` document endings; no block elements inside `<button>`.
- **Headers and caching (`vercel.json`):** security headers plus revalidation on `/assets/*`
  (stable hand-named files), while hashed `/_astro/*` assets stay immutable.

## How it is built

Architecture, design system, interaction model and product decisions are mine; AI coding agents
accelerate implementation and verification within explicit repo rules.

1. **Concept and design first:** positioning, copy, visual system and scroll choreography are
   defined before implementation.
2. **Written engineering guardrails:** `CLAUDE.md` documents stack, conventions, the engine
   boundary and commit rules; `PLAN.md` tracks the roadmap.
3. **Iterative implementation on `dev`:** scoped work packages built with Claude Code in small,
   reviewable diffs.
4. **Verification and review:** local diff inspection in VS Code plus `npm run verify` (strict
   check and 7 build assertions).
5. **Release:** `main` only fast-forwards to `dev`, which triggers the Vercel production deploy.

## Stack

| Layer     | Choice                                                  |
| --------- | ------------------------------------------------------- |
| Framework | Astro 7 (static output), strict TypeScript              |
| Content   | `@astrojs/mdx` 8 content collection, `@astrojs/sitemap` |
| Motion    | Lenis smooth scroll + GSAP ScrollTrigger (desktop only) |
| Styling   | Vanilla CSS with custom-property tokens                 |
| Type      | Lora and Inter, self-hosted via `@fontsource-variable`  |
| Images    | `astro:assets` + sharp 0.35, WebP only                  |
| Hosting   | Vercel, with Web Analytics and Speed Insights           |

## Run it locally

Requires Node `>= 22.23.4`.

```bash
npm install
npm run dev       # http://localhost:4321
```

| Script                 | Command                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------- |
| `npm run dev`          | `astro dev`                                                                                 |
| `npm run build`        | `astro build`                                                                               |
| `npm run preview`      | `astro preview`                                                                             |
| `npm run gen:assets`   | `node scripts/generate-assets.mjs`                                                          |
| `npm run gen:diagrams` | `node scripts/generate-case1-diagrams.mjs`                                                  |
| `npm run astro`        | `astro`                                                                                     |
| `npm run check`        | `astro check`                                                                               |
| `npm run verify`       | `astro check --minimumFailingSeverity hint && astro build && node scripts/verify-build.mjs` |
| `npm run format`       | `prettier --write .`                                                                        |

## Structure

```
docs/
└── preview.webp       # README preview (not part of the site build)
public/
├── assets/            # case hero images, in-body figures and PDFs (stable names)
└── ...                # favicons, og-image.jpg, robots.txt
scripts/               # gen:assets, gen:diagrams, verify-build.mjs
src/
├── assets/            # brand marks, portrait and card images (via astro:assets)
├── components/        # Hero, About, ShowcaseCard, ShowcaseModal, Contact, ...
├── content/showcases/ # the four case studies as MDX
├── content.config.ts  # case-study schema
├── data/site.ts       # title, email, social links, legal date
├── layouts/           # BaseLayout (HTML shell), LegalLayout (legal pages)
├── pages/             # index, work/[slug], imprint, privacy, 404
├── scripts/           # scroll.ts, desktop-engine.ts, media.ts, modal.ts, navigation.ts, ...
└── styles/            # reset.css, tokens.css, global.css, legal.css
CLAUDE.md              # working rules for AI coding agents
PLAN.md                # roadmap
vercel.json            # headers and caching
```

## Adding a case study

1. Add `src/content/showcases/<slug>.mdx`; the file name becomes `/work/<slug>/`.
2. Put the card image in `src/assets/showcases/case<N>/` (optimised by `astro:assets`) and the
   hero and in-body figures in `public/assets/showcases/case<N>/`.
3. Fill in the frontmatter (schema: `src/content.config.ts`):

```yaml
---
title: "Project name"
subtitle: "One sentence on what it is."
summary: |                     # optional
  A short paragraph for the modal head.
result: "The outcome line in gold on the card"
tools: ["Figma", "Astro"]
# six competences, each on exactly two cards: every pair of projects shares exactly one
tags: ["Research", "UX", "Visual"]
cardImage: "../../assets/showcases/case5/card.webp"   # optional, via astro:assets
cardAlt: "What the card image shows."                 # optional
heroImage: "/assets/showcases/case5/hero.webp"        # optional, public/ path
heroAlt: "What the hero image shows."                 # optional
heroRatio: "1584 / 672"        # optional, omit for art at the native 2400 / 620
order: 5
externalLink: "https://example.com"                   # optional
githubLink: "https://github.com/vlnzng/example"       # optional
ctas:                          # optional, replaces the default link buttons
  - label: "Open pitch deck (PDF)"
    url: "/assets/showcases/case5/deck.pdf"
---
```

4. Run `npm run verify`: it fails on a broken image path, PDF or internal link.

## Deploy

Work happens on `dev`; `main` only fast-forwards to it, and every push to `main` deploys to
production on Vercel. `valentinlenzing.com` is the primary domain (`www` and the `.de` variants
redirect to it). Static output, no adapter; `vercel.json` sets the headers and `trailingSlash`.

## Copyright & Credits

Public repository for code inspection. Source code, design and content © Valentin Lenzing (all
rights reserved).

Typefaces: Lora by Cyreal and Inter by Rasmus Andersson, both under the SIL Open Font
License 1.1.
