# Landing Page Prompts

Six complete, copy-paste briefs for Cursor, Claude Code, Codex, v0, and similar builders.

Each prompt is a full design spec: product context, layout hierarchy, color and type tokens, section copy, component states, motion, breakpoints, and a “Do not” list. Paste **one** prompt at a time.

**How to use**

1. Copy a single fenced prompt, including the implementation block.
2. Paste it into your builder.
3. After the first result, change one thing per follow-up (product name, copy voice, or a token).

Replace the sample product names with your own. Keep the structure.

中文：每次只复制一条完整提示词。先生成第一版，再在同一对话中替换品牌与文案。

---

## 01 — Developer SaaS

**Use for:** API platforms, observability, CLIs, infrastructure, developer tools.  
**Sample product:** Keel — edge API observability.

```text
You are a senior product designer and front-end engineer. Build a complete marketing landing page for Keel, an edge API observability product used by backend and platform engineers.

GOAL
Ship a page that looks like a real developer-tool company site: dense enough to feel technical, quiet enough to feel expensive. A staff engineer should trust it in five seconds.

PRODUCT
- Name: Keel
- One-liner: See every edge request, retry, and cold start before your users do.
- Audience: backend engineers, platform teams, SRE-minded founders
- Primary CTA: Start free
- Secondary CTA: Read the docs
- Proof: 40ms p95 trace ingest, OpenTelemetry native, no agent sidecar required

DESIGN THESIS
Dark, precise, slightly editorial. Think instrument panel, not cyberpunk. No neon glow soup. The page should feel like a well-set terminal next to a printed spec sheet.

COLOR TOKENS
- bg: #0B0D10
- bg-elevated: #12151A
- bg-inset: #0E1116
- line: #242A33
- text: #E8EDF2
- text-muted: #9AA6B2
- text-faint: #6B7682
- accent: #7CDBD5 (use sparingly: links, focus, one chart series)
- accent-2: #E2B15A (warnings, latency spikes only)
- danger: #E07A7A
- success: #8FCB9B
Contrast: body text on bg must pass WCAG AA. Do not put muted text below #9AA6B2 on #0B0D10.

TYPE
- Display: "Fraunces" or "Newsreader" for the hero headline only, 56–72px desktop, tight tracking -0.03em
- UI / body: "IBM Plex Sans", 16px/1.6
- Mono: "IBM Plex Mono" for metrics, code, nav kbd hints
- Scale: 12 / 14 / 16 / 20 / 28 / 40 / 64
- Max measure for body: 68ch

LAYOUT HIERARCHY
1. Sticky top nav, 64px, 1px bottom border
   Left: wordmark KEEL in mono, letterspaced
   Center: Product, Docs, Changelog, Pricing
   Right: Sign in (ghost), Start free (solid accent text on dark fill)
   Mobile: wordmark + menu button; menu opens a full-width sheet
2. Hero, two columns on desktop (7/5)
   Left: eyebrow "EDGE OBSERVABILITY", H1 "Trace the request that never reached your logs.", supporting paragraph, two CTAs, a one-line install snippet: `npx keel init`
   Right: a live-looking trace panel (not a screenshot). Show a request waterfall with 6 spans, one amber slow span, timestamps in mono. Subtle 1px grid.
3. Logo/proof strip: 6 fictional customer wordmarks in muted mono, plus three metrics: 40ms ingest · 14-day retention on free · OTLP native
4. Problem section: three stacked rows, not cards. Each row is a short failure mode ("Retries hide the real p99") with a one-sentence explanation and a tiny sparkline.
5. Product detail: sticky left labels (Ingest, Correlate, Alert) and a right column that changes as the user scrolls. Each panel includes a code sample and a caption.
6. Workflow: 4-step horizontal timeline on desktop, vertical on mobile. Install → Emit → Inspect → Alert.
7. Pricing teaser: three plans in a single bordered table, not floating cards. Free / Team / Enterprise. Highlight Team with a left accent bar, not a giant "Most popular" ribbon.
8. Final CTA band with the install snippet repeated.
9. Footer: 4 columns, status link "All systems operational", legal, docs.

COPY RULES
Write specific, calm, technical English. No "unlock", "supercharge", "seamless", or "AI-powered" unless describing a real feature. Headlines under 10 words.

COMPONENT STATES
- Buttons: default, hover (border/brightness, 160ms), active (translateY 1px), focus-visible (2px accent ring, 2px offset), disabled (40% opacity, no pointer), loading (label stays, 12px spinner)
- Nav links: hover underline offset 4px; current page has accent underline
- Trace rows: hover background #171C22; selected row has accent left border
- Install snippet: copy button with copied state for 1.5s
- Pricing toggle if present: monthly/annual with keyboard support
- Form (email capture in footer): empty, focus, invalid email error text, success

MOTION
- Page load: hero text fades up 12px over 400ms, trace panel draws spans left-to-right with 40ms stagger
- Scroll: product panels crossfade 200ms
- Hover: 150–180ms ease-out
- Respect prefers-reduced-motion: no draw-in, no parallax, instant state changes

RESPONSIVE
- 1280+: max content width 1120px, hero two-column
- 1024: keep two-column hero, reduce display size
- 768: hero stacks, trace panel full width, nav collapses
- 375: 20px page padding, CTAs stack full width, metrics wrap 2x2 then 1-col, tables become stacked definition lists
- Tap targets ≥ 44px

IMPLEMENTATION
- If v0 / Lovable / Bolt: React + Tailwind, one page, accessible components
- If Cursor / Claude Code / Codex: Vite + React + Tailwind, or a single HTML file if faster to preview. Include the run command.
- Use semantic HTML, real copy, inline SVG icons (no emoji)
- Self-host or use a reliable font CDN; provide fallbacks
- No backend required; mock the trace data in a local JSON object

DO NOT
- Purple/blue gradient hero, glassmorphism blobs, or 3D isometric servers
- Three identical icon cards as the main feature section
- Inter as the only typeface
- Fake "10,000+ happy developers" claims
- Autoplaying sound, infinite bounce, or hover-only information

ACCEPTANCE
The page is complete from nav to footer, works at 375 and 1280, has visible keyboard focus, and still looks intentional with motion disabled.
```

---

## 02 — AI Product Launch

**Use for:** new AI products, waitlists, model launches, research tools.  
**Sample product:** Lumen — a research assistant that cites its sources.

```text
You are a senior brand designer and front-end engineer. Build a complete launch landing page for Lumen, an AI research assistant that answers with citations.

GOAL
The page should feel like a product announcement from a careful studio: warm paper, sharp type, and a live product demo. It must not look like a generic "AI wrapper" site.

PRODUCT
- Name: Lumen
- One-liner: Ask a hard question. Get an answer you can check.
- Audience: analysts, journalists, graduate students, policy researchers
- Primary CTA: Join the waitlist
- Secondary CTA: Watch a 40-second demo
- Differentiator: every claim is tied to a source span; Lumen refuses when evidence is thin

DESIGN THESIS
Light, paper-like, editorial. High-contrast ink on warm off-white. One accent color. The product UI is the visual, not abstract neural-net art.

COLOR TOKENS
- paper: #F6F1E7
- paper-2: #EFE8DA
- ink: #1C1915
- ink-muted: #5C564C
- line: #DDD4C4
- accent: #0F6E56
- accent-soft: #D7EBE3
- cite: #8A4B08
- danger: #9B2C2C
Do not use pure white (#FFFFFF) as the page background. Do not use purple as an "AI" signal.

TYPE
- Display: "Fraunces", optical size high, 60–80px hero, slightly tight leading 0.95
- Body: "Source Serif 4" for long reading, 18px/1.65
- UI: "Schibsted Grotesk" or "Geist" for buttons, nav, labels, 14–15px
- Citations in the demo use a smaller serif italic

LAYOUT HIERARCHY
1. Minimal nav: Lumen wordmark, How it works, Safety, Waitlist button
2. Hero, centered but not generic:
   Eyebrow: "RESEARCH ASSISTANT"
   H1: "Answers with the receipts attached."
   Subhead: one sentence on citations and refusal
   Waitlist form: email + Join, with helper text "No spam. One launch note."
   Below: a wide product demo card showing a question, a 4-sentence answer, and three numbered citations with source titles
3. "How a Lumen answer is built" — 3 numbered stages in a vertical editorial layout with large numerals (01 02 03), not icons
4. Comparison strip: two columns, "Typical chat answer" vs "Lumen answer". Left is vague; right shows quoted spans
5. Use cases: Journalism, Literature review, Policy scan — each is a short case with a sample question
6. Safety: refusal examples, data handling in plain language, no fear-mongering
7. FAQ: 6 items, accordion, first item open
8. Footer waitlist repeat + small print

DEMO CARD BEHAVIOR
- Tabs: Ask / Sources / Notes
- Citation numbers in the answer are buttons; clicking highlights the matching source
- Include a "thin evidence" state where Lumen says it cannot answer and lists what is missing
- Typing animation is optional; if used, keep it under 1.2s and skip it for reduced motion

COMPONENT STATES
- Waitlist input: default, focus, invalid, submitting, success ("You're on the list"), duplicate email
- Accordion: closed, hover, open, focus-visible
- Citation chips: default, hover, selected
- Demo tabs: selected has ink underline, unselected muted
- Buttons: primary filled ink, secondary text-only with underline on hover

MOTION
- Hero headline: slight fade, no bounce
- Demo card: 1px line draws around the card once on first view
- Citation highlight: background accent-soft, 180ms
- Accordion height animation 200ms
- prefers-reduced-motion: no typing animation, no draw-in

RESPONSIVE
- 1280: demo card max 920px, generous margins
- 768: nav condenses, stages stack, comparison becomes swipe or stacked
- 375: H1 40px, form stacks, demo card padding 16px, FAQ full width
- Avoid horizontal scroll

IMPLEMENTATION
- Complete page, real copy, semantic headings
- v0: React + Tailwind
- Cursor / Claude Code / Codex: Vite + React + Tailwind or single HTML
- Accordion and tabs must work with keyboard
- Mock Q&A data in a local object; no API key

DO NOT
- Dark "AI" aesthetic, glowing orbs, particle brains, robot illustrations
- Gradient text on the H1
- Stock photos of people pointing at laptops
- Claims like "100% accurate" or invented user counts
- Chat bubbles that look like a consumer messenger clone

ACCEPTANCE
A visitor can understand what Lumen does, see a cited answer, join the waitlist, and use the page on a phone without layout breakage.
```

---

## 03 — Editorial Portfolio

**Use for:** photographers, directors, writers, independent designers.  
**Sample person:** Mira Chen — director and photographer.

```text
You are an art director and front-end engineer. Build a complete editorial portfolio site for Mira Chen, a director and photographer working between Shanghai and Lisbon.

GOAL
The site should feel like a printed monograph that happens to be a website: large images, quiet captions, and confident whitespace. It is a portfolio, not a SaaS template.

PERSON
- Name: Mira Chen
- Role: Director / Photographer
- Focus: still life, night streets, commissioned campaigns
- Contact CTA: Start a project
- Selected clients (fictional): Northline, Field Notes, Atelier Voss

DESIGN THESIS
Asymmetric editorial grid. Black, warm gray, and one paper tone. Photography carries the page. UI chrome stays nearly invisible.

COLOR TOKENS
- bg: #111111
- bg-soft: #1A1A1A
- paper: #E7E1D6 (used for captions panels and the contact sheet)
- text: #F3EEE6
- text-muted: #B7B0A6
- line: #2A2A2A
- accent: #C45C26 (used only for the contact CTA and current project index)
No other accent colors.

TYPE
- Display: "Bodoni Moda" or "Libre Bodoni", hero 72–120px, can crop at the viewport edge
- Sans: "Neue Haas Grotesk" fallback "Helvetica Neue", "Arial", for UI and captions
- Caption style: 12px, letterspacing 0.08em, uppercase for labels; sentence case for descriptions
- Index numbers in tabular figures

LAYOUT HIERARCHY
1. Opening frame, full viewport:
   Tiny top bar: MIRA CHEN left, Index / Info / Contact right
   Giant name treatment, cropped
   One featured still, 70vh, with caption "Night Oranges, Lisbon, 2025"
   Scroll cue: "Selected work"
2. Selected work index: 6 projects in an irregular grid
   Desktop: 12-column grid; items span 5, 7, 4, 8, 6, 6 columns with varied image ratios (3:4, 16:9, 1:1)
   Each item: image, year, title, medium
   Hover: image scale 1.03 over 500ms, caption opacity 1
3. Project detail overlay or dedicated section for the featured project:
   Title, year, client, 80–120 word note, 4-image sequence, next project link
4. Info: short bio (120 words), services, selected clients as a plain list, availability "Booking Q2"
5. Contact: large email-style CTA written as text "Start a project" that opens a simple form (name, email, project type, message). Do not display a raw personal email address.
6. Footer: city pair Shanghai — Lisbon, year, back to top

IMAGE DIRECTION
Use tasteful placeholder photography from a stable placeholder source OR generate CSS/SVG still-life compositions if images cannot load. Prefer muted night palettes, hard light, and negative space. No smiling corporate portraits.

COMPONENT STATES
- Nav links: hover opacity, current page full opacity
- Project tiles: hover, focus-visible outline in paper color, active
- Form: default, focus, error, success
- Image loading: paper-colored skeleton with no shimmer circus; fade in 300ms
- Empty filter state if filters exist: "No projects in this medium."

MOTION
- Opening: featured image clip-reveals from bottom over 700ms
- Project hover: slow scale, no bounce
- Page transitions: optional 200ms fade
- prefers-reduced-motion: no clip-reveal, no scale, instant image display

RESPONSIVE
- 1280: irregular 12-col grid
- 1024: 8-col grid, display type scales down
- 768: 2-col project grid, opening image 56vh
- 375: single column, name 48px, captions always visible (do not hide captions behind hover)
- Hover-only captions are forbidden on touch layouts

IMPLEMENTATION
- Complete site with working in-page navigation
- Keyboard users can reach every project
- Images have meaningful alt text
- v0: React + Tailwind
- Cursor / Claude Code / Codex: Vite + React, or static HTML/CSS
- Lazy-load below-the-fold images

DO NOT
- Masonry that jumps on load
- Cursor-follower blobs, magnetic buttons, or WebGL distortion for its own sake
- A skills progress-bar section
- Generic "Hello, I'm a passionate creator" copy
- Light SaaS cards with drop shadows

ACCEPTANCE
The first viewport feels like a cover. The work is browsable on mobile. Captions remain readable. The contact form can be completed with a keyboard.
```

---

## 04 — Minimalist Fintech

**Use for:** treasury, banking, payments, B2B finance, operator tools.  
**Sample product:** Northline — cash operations for multi-entity companies.

```text
You are a product designer specializing in financial software and a front-end engineer. Build a complete landing page for Northline, a cash operations platform for multi-entity companies.

GOAL
The page must feel trustworthy, quiet, and exact. Finance buyers should see control, auditability, and numbers that line up. Avoid both crypto-neon and playful consumer-bank illustration.

PRODUCT
- Name: Northline
- One-liner: One cash picture across every entity, account, and currency.
- Audience: CFOs, controllers, finance operators at 50–500 person companies
- Primary CTA: Book a demo
- Secondary CTA: See a sample workspace
- Proof points: read-only bank connections, dual approval, audit log, multi-currency

DESIGN THESIS
Swiss / private-bank minimalism. Off-white field, near-black type, hairline rules, tabular numbers. Color is reserved for status, not decoration.

COLOR TOKENS
- bg: #F4F2EC
- surface: #FBFAF7
- ink: #161513
- muted: #5E5A53
- line: #D9D4C8
- positive: #1F7A4D
- negative: #A33B32
- warning: #8A5A12
- focus: #161513
No gradients. No bright blue primary buttons. Primary button is ink fill with paper text.

TYPE
- Headlines: "Libre Franklin" or "Source Sans 3", 500–600 weight, 48–64px, tracking -0.02em
- Body: same family, 17px/1.6
- Numbers: "IBM Plex Sans" or the body family with tabular-nums
- Labels: 12px, uppercase, letterspacing 0.12em, muted

LAYOUT HIERARCHY
1. Nav: NORTHLINE wordmark, Product, Security, Customers, Pricing, Book a demo
2. Hero, left aligned:
   H1: "Cash, without the spreadsheet chase."
   Subhead: one sentence on multi-entity visibility
   CTAs
   Right or below: a workspace preview table showing Entity, Account, Currency, Available, Pending, with 6 rows and aligned decimals
3. Trust row: "Read-only connections" · "SOC 2-ready controls" · "Dual approval" · "Exportable audit log"
   Do not invent certification badges or auditor names
4. Three product chapters, each with a short headline, 2 sentences, and a UI fragment:
   - Positions: consolidated cash
   - Movement: transfers with approval
   - Close: daily snapshot and export
5. Security section: plain-language controls, data flow in 4 steps, link-style "Read the security note"
6. Customer quote: one quote, name, role, company. Keep it specific and modest. Do not fabricate metrics like "saved $4.2M"
7. Pricing: two plans, Annual and Enterprise, in a ruled table. No fake strikethrough discounts
8. Demo form: work email, company, entities count, message
9. Footer with legal, status, and a note that Northline is a fictional sample product

TABLE / NUMBER RULES
- Decimal alignment
- Currency codes in muted caps
- Negative values in the negative color, with a minus sign, never only color
- Hover row highlight
- Empty state: "No accounts match this filter."

COMPONENT STATES
- Buttons, inputs, table rows, nav, form validation
- Demo form success: "We'll reply within one business day."
- Disabled submit until required fields are valid
- Focus-visible on every interactive element

MOTION
- Almost none. Table rows fade in once, 200ms
- Number changes, if shown, use a 300ms count with tabular figures
- prefers-reduced-motion: no counting animation

RESPONSIVE
- 1280: hero split, table fully visible
- 768: table becomes horizontally scrollable with a sticky first column, or stacked account cards that keep labels
- 375: H1 36px, CTAs full width, trust row wraps, form single column
- Never shrink table text below 14px

IMPLEMENTATION
- Complete page, semantic tables, real labels
- v0: React + Tailwind
- Cursor / Claude Code / Codex: Vite + React + Tailwind
- Use tabular-nums in CSS
- Mock data only

DO NOT
- Credit-card mockups floating in 3D
- Green "growth" arrows everywhere
- Chat widgets, confetti, or playful mascots
- Purple fintech gradients
- Invented bank logos or fake regulatory seals

ACCEPTANCE
Numbers align. The page feels calm. A controller can understand the product without reading marketing adjectives. Forms and tables work on mobile.
```

---

## 05 — Documentation Hub

**Use for:** product docs, API references, internal knowledge bases, developer portals.  
**Sample product:** Atlas Docs — documentation for a fictional workflow API.

```text
You are a documentation designer and front-end engineer. Build a complete documentation hub homepage plus a representative article layout for Atlas, a workflow API.

GOAL
This is a docs product, not a marketing landing page with a docs link. Search, navigation, and reading comfort come first. A developer should find "create a run" in under ten seconds.

PRODUCT
- Name: Atlas Docs
- Product: Atlas Workflow API
- Audience: developers integrating jobs, retries, and webhooks
- Primary action: Search docs
- Secondary: API reference, Quickstart

DESIGN THESIS
Calm technical reading environment. Light theme default, optional dark theme toggle. High information density without clutter. Looks closer to a well-made manual than a startup homepage.

COLOR TOKENS (LIGHT)
- bg: #F7F7F5
- surface: #FFFFFF
- sidebar: #F1F1EE
- text: #1B1B1A
- muted: #5F5E59
- line: #E3E2DC
- accent: #1F4E79
- code-bg: #F0EFEA
- callout-note: #E8F0F7
- callout-warn: #F8F1DE
DARK THEME
- bg: #121417, surface: #1A1D21, text: #E8EAED, muted: #A0A7B0, line: #2A3038, accent: #8BB4D9, code-bg: #0E1013

TYPE
- UI / nav: "IBM Plex Sans", 14px
- Article body: "Source Serif 4" or "IBM Plex Sans" at 17px/1.7 — pick sans if you want a more API-docs feel, but keep measure at 72ch
- Code: "IBM Plex Mono", 13.5px
- Headings: sans, clear size steps, no decorative serif

LAYOUT HIERARCHY
1. Top bar, 56px:
   Logo "Atlas Docs", version selector (v1.4), search input with "/" shortcut hint, theme toggle, GitHub-style "Edit this page" text link
2. Left sidebar, 260px, sticky:
   Groups: Get started, Guides, API reference, Changelog
   Nested links, current page highlighted
   Collapsible groups with chevrons
3. Main column:
   Homepage is a docs home, not a hero ad:
   - H1: "Atlas documentation"
   - One paragraph
   - Search field repeated, larger
   - Three starting paths: Quickstart, Authentication, Webhooks
   - Recently updated list with dates
4. Right rail on article pages, 200px: "On this page" TOC, sticky
5. Article template must be implemented for "Create a run":
   Breadcrumbs, H1, lead, callout, code block with language label and copy button, parameter table, next/prev links
6. Footer is minimal: status, license, version

SEARCH BEHAVIOR
- "/" focuses search
- Typing filters a local index of 12 mock pages
- Results show title, section, and a snippet
- Empty query shows suggested pages
- No results: "No pages match 'xyz'."
- Esc closes results
- Arrow keys move selection, Enter opens

COMPONENT STATES
- Sidebar link: default, hover, current, focus
- Search: empty, focused, results, no results
- Code copy: default, copied
- Theme toggle: light/dark, persisted in localStorage
- Version selector: open/closed, keyboard
- Callouts: note, warning, with icon + title + body
- Mobile nav drawer: open/closed, focus trap, Esc to close

MOTION
- Drawer 200ms
- Theme switch instant or 120ms color fade
- No parallax, no hero animation
- prefers-reduced-motion: drawer appears without slide

RESPONSIVE
- 1280: sidebar + article + TOC
- 1024: hide TOC, keep sidebar
- 768: hide sidebar behind "Docs menu" button; search remains in top bar
- 375: top bar condenses, version selector moves into the drawer, code blocks scroll horizontally
- Article measure stays readable; do not stretch body text full width on large screens

IMPLEMENTATION
- Multi-view single page is acceptable: Docs home + one article + search overlay
- Working client-side search over mock data
- Semantic headings, skip-to-content link
- v0: React + Tailwind
- Cursor / Claude Code / Codex: Vite + React + Tailwind
- Code samples must be real-looking HTTP and JSON, not lorem

DO NOT
- A marketing hero with gradient and "Build the future"
- Hiding search behind an icon on desktop
- Tiny 12px body text
- Auto-playing anything
- Fake "99.99% uptime" marketing claims on the docs home

ACCEPTANCE
Search works. The article is readable. Dark mode is complete, not a partial invert. Mobile users can open the docs menu, find Quickstart, and return.
```

---

## 06 — Agency Showcase

**Use for:** design studios, brand agencies, production companies.  
**Sample studio:** Field & Form — an independent brand studio.

```text
You are a creative director and front-end engineer. Build a complete agency showcase site for Field & Form, an independent brand studio.

GOAL
The site should win a serious client: distinctive, confident, and easy to scan. Case studies are the product. The studio voice is direct, not whimsical.

STUDIO
- Name: Field & Form
- Offer: brand systems, websites, and campaign art direction
- Audience: founders and marketing leads at culture, food, and outdoor companies
- Primary CTA: Start a project
- Selected work: 4 fictional case studies with real-sounding briefs

DESIGN THESIS
High-contrast contemporary studio site. Large type, strict grid, unexpected crop. One hot accent. Case-study imagery is graphic and specific.

COLOR TOKENS
- bg: #F3F0E8
- ink: #141414
- muted: #5A574F
- line: #D5D0C4
- accent: #FF4D1A
- inverse-bg: #141414
- inverse-text: #F3F0E8
Accent is for the CTA, active filters, and small index marks only.

TYPE
- Display: "Anton" or "Bebas Neue" is too poster-like; prefer "Oswald" or "Barlow Condensed" for giant index titles, and "Newsreader" for case-study headlines
- Body: "Newsreader" 18px for studio statements; "Schibsted Grotesk" for UI
- Meta labels: 12px uppercase sans

LAYOUT HIERARCHY
1. Header: FIELD & FORM, Work / Studio / Contact, Start a project
2. Opening statement, not a generic hero:
   Giant line: "Brands with a point of view."
   Supporting sentence, then a horizontal work index: 01–04 with titles
3. Featured case study, full-bleed image, title overlay, "View case" 
4. Work grid with filters: All / Brand / Digital / Campaign
   Each card: image, client, discipline, year
5. Studio section: 90-word manifesto, capabilities list, team of 4 with roles (no fake celebrity bios)
6. Process: Discover, Define, Design, Deliver — a ruled list, not circular icons
7. Contact band on inverse background: "Tell us what you are making." plus form
8. Footer: city, availability, social text links (no fake follower counts)

CASE STUDY CONTENT
Write four specific projects, for example:
- Hearth & Rye: neighborhood bakery identity
- Low Tide: coastal research nonprofit site
- Northline Field Kit: outdoor tool packaging
- Paper Radio: independent audio journal
Each needs a one-sentence challenge and a one-sentence outcome. No invented revenue lifts.

COMPONENT STATES
- Filters: default, hover, selected (accent underline)
- Work cards: hover reveals "View case", focus-visible, image loading
- Form states including success
- Mobile menu
- If a case overlay exists: open, close, Esc, focus trap

MOTION
- Work index hover: title shifts 8px, image opacity
- Filter change: cards fade 180ms, no chaotic reflow animation
- Opening statement: none, or a single 400ms fade
- prefers-reduced-motion: no shift, no fade

RESPONSIVE
- 1280: 2-col work grid with one featured full-bleed
- 768: 2-col grid, header condenses
- 375: single column, giant type 42–52px, filters become a horizontal scroll row
- Full-bleed images must not cause horizontal overflow

IMPLEMENTATION
- Complete site with working filters over local data
- v0: React + Tailwind
- Cursor / Claude Code / Codex: Vite + React + Tailwind
- Images: muted, graphic placeholders with alt text
- Contact form is front-end only

DO NOT
- Awwwards-style loader that delays content for 3 seconds
- Horizontal scroll hijacking
- "We're a family" copy
- Autoplaying showreel with sound
- Identical case-study cards with only the title changed

ACCEPTANCE
A visitor can filter work, open a case, read the studio point of view, and submit the contact form on desktop and mobile.
```
