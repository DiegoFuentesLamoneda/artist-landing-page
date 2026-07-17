# Plan: Personal Landing Page — Senior Economy Designer

> This is the working plan for the project. It lives in the repo on purpose, so it's
> version-controlled next to the code and easy to revisit. Feel free to re-read it anytime.

## Context

**Why:** This is the 4Geeks Academy "Showcase an artist's talent" project, adapted into
your own professional landing page as a **Senior Economy Designer** for F2P mobile games.
It's the practical exercise for the first lessons (semantic HTML, CSS, accessibility, SEO),
so the goal is not just "a page that works" but a page built **the right way** — every best
practice from the class slides applied and explained.

**Starting point:** The project folder is **empty** (verified) and is **not** a git repo yet.
We build from scratch — no pre-made template (the instructions explicitly forbid one).

**Hard constraints (from the project instructions):**
- **HTML and CSS only — NO JavaScript, NO frameworks.**
- Separate, correctly linked files (`index.html` + `styles.css`).
- Semantic HTML (`header`, `nav`, `main`, `section`, `article`, `footer`…) — not `div` soup.
- Flexbox for layout; **avoid** `float` and `display: inline-block` for structure.
- DRY CSS, BEM naming methodology, visually appealing.
- Full-height sections (~100vh each).
- Accessibility: `aria-label`, `alt` on images, correct heading order (h1→h2→h3), focusable
  interactive elements, WCAG AA color contrast (4.5:1).
- SEO: meta tags + Schema.org structured data.

**Decisions locked:**
- Visible content language: **English** (`lang="en"`).
- Real personal details: **you'll provide them** — I'll ask for name, studios, links, and
  game titles when we reach the content block. Until then I use `[[placeholders]]`.

**Decisions made for you (with reasoning, all reversible):**
- **Schema.org via JSON-LD** (not Microdata). JSON-LD lives in a
  `<script type="application/ld+json">` tag, but it is **declarative data, not executable
  JavaScript** — the browser never runs it as behavior. It honors the "no JS" rule (nothing
  interactive/dynamic) while following the exact best practice the slides push
  ("Uso estricto de JSON-LD y Schema.org"). Explained in a code comment.
- **System font stack** (no Google Fonts). Keeps the site 100% self-contained, fast, and
  free of external dependencies — truer to "no frameworks" and works offline. Easy to swap
  for a web font later.
- **No hamburger menu in v1.** A collapsing mobile menu needs either JS or the "checkbox
  hack". To stay genuinely no-JS and simple, the nav will be a horizontal bar that wraps /
  scrolls gracefully on small screens. Noted as a future upgrade.
- **Footer year is hardcoded** (2026) — the auto-updating version needs JS, which we're not using.
- **`Portfolio` section replaces "Upcoming shows"**: a mosaic of game icons
  ("Games I've worked on") + cards with simulation screenshots and videos.

## Final file structure

```
artist-landing-page/
├── index.html          # semantic structure + SEO meta + JSON-LD
├── styles.css          # all styling (design tokens, BEM components, responsive)
├── assets/             # images, game icons, screenshots, video posters
│   └── (placeholders until you supply real assets)
├── .gitignore
├── PLAN.md             # this file
└── README.md           # short note on what the project is / how to view it
```

## Page sections (single page, each ~full viewport height)

| # | Section    | Semantic tag                    | Content |
|---|------------|---------------------------------|---------|
| 1 | Hero/Cover | `<section>` (the "book cover")  | Role eyebrow, value-prop `h1`, pitch, 2 CTA buttons, **credibility stat strip**, scroll cue |
| 2 | About      | `<section>`                     | Short bio (2 paragraphs) + skills list. **Replaces a Career section** — this is a portfolio, not a CV. |
| 3 | Portfolio  | `<section>` w/ three blocks     | (a) **studios & companies** logo mosaic; (b) **games shipped** icon mosaic; (c) `<article>` cards with simulation screenshots (`<figure>`/`<figcaption>`) and `<video controls>` |
| 4 | Contact    | `<section>`                     | Email CTA (`mailto:`) + **WhatsApp** CTA (`wa.me`, no phone calls) |
|   | Footer     | `<footer>`                      | Copyright + LinkedIn + email |

Nav bar (`<header>` > `<nav>`) links to: About · Portfolio · Contact, plus a brand
link back to the top. A "skip to content" link precedes it for keyboard/screen-reader users.

**Note:** There is deliberately **no Career/timeline section** — the goal is lead-generation
for freelance/consulting, so the site showcases *games & studios worked with* rather than a
role-by-role CV.

## Execution — split into blocks, one git commit per block

We work and commit incrementally so you can review each step and the history tells the story.
Each block is explained as we go and the code is commented so anyone can follow it.

- **Block 0 — Project & git setup.** `git init`, add `.gitignore`, create empty
  `index.html`, `styles.css`, `assets/`, minimal `README.md`.
  → *commit: "chore: initialize project structure"*

- **Block 1 — Semantic HTML skeleton.** Full document outline with all semantic tags and
  correct heading hierarchy (single `h1` in hero, `h2` per section, `h3` inside), empty of
  real content. This is the "diagram first / plan the boxes" step from the slides.
  → *commit: "feat: add semantic HTML structure"*

- **Block 2 — Content.** Fill sections with your **real details** (asked here) — bio,
  career timeline, game titles for the mosaic, placeholder images in `assets/` for
  screenshots/videos with clear swap notes.
  → *commit: "content: add real bio, career and portfolio content"*

- **Block 3 — CSS foundation.** CSS reset, **design tokens** in `:root` (colors, spacing,
  font sizes — DRY), base typography, dark theme with **AA-contrast** colors. Mobile-first.
  → *commit: "style: add CSS reset, design tokens and base styles"*

- **Block 4 — Layout: nav + full-height sections + hero.** Flexbox nav bar, sticky header,
  `min-height: 100vh` sections, hero layout.
  → *commit: "style: build navbar and full-height section layout"*

- **Block 5 — Components (BEM).** Buttons (primary / ghost / whatsapp), stat strip, skills
  list, logo & game mosaics (CSS Grid), portfolio cards. Reusable, DRY, BEM-named.
  → *commit: "style: add reusable BEM components"*

- **Block 6 — Responsive + accessibility + SEO finish.** `min-width` media queries for
  tablet/desktop; `:focus-visible` states; verify contrast, alt text, aria-labels; add all
  SEO meta tags + JSON-LD `Person` schema.
  → *commit: "feat: responsive design, a11y polish and SEO/Schema.org"*

- **Block 7 (bonus) — Motion.** Subtle CSS-only animations (fade/slide on scroll cue, hover
  transitions) wrapped in `@media (prefers-reduced-motion: reduce)` guard.
  → *commit: "style: add subtle CSS animations (reduced-motion safe)"*

## Best-practices checklist (traceable to the slides)

- Semantic HTML5 regions · single h1, ordered headings · BEM classes · DRY via CSS variables
- Flexbox + Grid (no float/inline-block for structure) · mobile-first `min-width` queries
- WCAG **POUR**: alt text, keyboard-focusable, `:focus-visible`, 4.5:1 contrast, `lang="en"`,
  skip link, aria-labels on icon/nav elements · `prefers-reduced-motion`
- SEO/GEO: `<title>`, meta description/keywords, canonical, Open Graph + Twitter cards,
  JSON-LD `Person` structured data
- No JS, no frameworks, no external template · separate linked files

## Verification (end of each visual block + final)

- **Open `index.html` in a browser** (double-click / Live Server) after Blocks 3–7 to see it render.
- **Responsive check:** browser DevTools device toolbar — confirm mobile→desktop reflow, no
  horizontal scroll, sections fill the viewport.
- **Accessibility check:** Tab through the whole page (skip link → nav → CTAs → links all
  reachable and visibly focused); run Lighthouse / axe DevTools for a11y + SEO score.
- **HTML validation:** paste into the W3C validator (validator.w3.org) — expect 0 errors.
- **Structured data:** test the JSON-LD with Google's Rich Results Test / Schema Markup Validator.
- **Git:** `git log --oneline` shows one clean commit per block.

## Open items gathered at Block 2
Your name · current + past studios and dates · game titles (for the mosaic) · LinkedIn/X/other
links · whether you have screenshots/videos ready or want placeholders for now.

## Progress log
- [x] Block 0 — Project & git setup
- [x] Block 1 — Semantic HTML skeleton
- [x] Block 2 — Content
- [x] Block 3 — CSS foundation
- [x] Block 4 — Layout (nav + full-height + hero)
- [x] Block 5 — Components (BEM)
- [ ] Block 6 — Responsive + a11y + SEO
- [ ] Block 7 — Motion (bonus)
