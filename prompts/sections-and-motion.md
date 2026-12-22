# Section and Motion Prompts

Six copy-paste briefs for high-craft page modules: layout, interaction, and motion.

Use these when the page already exists, or when you want to generate a single section in isolation. Paste **one** prompt at a time. If you are inserting into an existing page, add:

```text
Match the existing page tokens. Insert this section in the requested position.
Do not restyle unrelated components.
```

中文：每次复制一条模块提示词。若页面已存在，要求模型沿用现有色彩与字体，不要重做整站。

---

## 01 — Bento Feature Grid

**Use for:** product feature overviews that need hierarchy, not three equal cards.

```text
You are a product designer and front-end engineer. Build a Bento Feature Grid section for a developer product called Keel (edge API observability). The section must stand alone on a demo page with a short heading, and it must also be easy to drop into a larger landing page.

GOAL
Replace the generic "three equal icon cards" pattern with a bento layout that has a clear primary feature, supporting features, and one live-looking detail.

SECTION COPY
- Eyebrow: PRODUCT
- H2: See the request, not just the error.
- Intro: One sentence. Keel ties traces, logs, and deploys into a single timeline.

GRID CONTENT (6 cells)
1. PRIMARY, spans 2 columns and 2 rows: "Request timeline"
   A mini waterfall with 5 spans, one slow span marked 812ms. Caption underneath.
2. "Deploy markers" — vertical ticks on a timeline when a release shipped
3. "Cold start isolation" — a small metric: p95 cold start 240ms → 90ms after cache warm
4. "Alert on the span, not the service" — example alert rule in mono
5. WIDE, spans 2 columns: "Works with OpenTelemetry" — one-line explanation + a 4-line OTLP snippet
6. "Share a trace" — a read-only link preview with expiry "7 days"

LAYOUT
- Desktop 1280: 4-column bento, 16px gap, primary cell top-left
- 1024: 2-column grid; primary still visually dominant
- 768: 2-column
- 375: single column, primary first, no cell shorter than its content
- Section max width 1120px, padding 24px desktop / 16px mobile
- Each cell: 1px border, 16–20px radius, 20–24px padding, no heavy shadow

COLOR TOKENS
- bg: #0B0D10
- cell: #12151A
- line: #242A33
- text: #E8EDF2
- muted: #9AA6B2
- accent: #7CDBD5
- warn: #E2B15A
Primary cell may use a slightly lighter fill #161B22. Do not rainbow-color the cells.

TYPE
- Heading: 36px desktop / 28px mobile
- Cell titles: 18px
- Body: 14–15px muted
- Metrics and code: IBM Plex Mono

INTERACTION
- Cells are not all links. Only cells with a destination are clickable; others are static
- Clickable cells: hover border accent at 40% opacity, 160ms; focus-visible ring
- Primary waterfall: hovering a span highlights that span and shows duration
- Copy button on the OTLP snippet with copied state
- Keyboard: tab order follows visual order

MOTION
- On first view, cells fade up 8px with 40ms stagger, max 280ms total feel
- Span hover 120ms
- prefers-reduced-motion: no stagger, no fade-up

STATES
- Default, hover, focus, loading skeleton for the waterfall (optional, 400ms max)
- Empty: if trace data is missing, show "No spans in this window."

IMPLEMENTATION
- React + Tailwind preferred; vanilla HTML/CSS acceptable
- Semantic section, h2, lists where appropriate
- Mock data in a local object
- No chart library required; CSS/SVG is enough

DO NOT
- Six identical cards with Lucide icons and one sentence each
- Glassmorphism, neon glow, or gradient borders on every cell
- Hover that hides essential text
- Auto-playing carousels inside cells

ACCEPTANCE
The primary feature is obvious at a glance. The grid reflows cleanly at 375px. Keyboard focus is visible. Motion can be disabled.
```

---

## 02 — Interactive Pricing Toggle

**Use for:** SaaS pricing with monthly/annual billing, plan comparison, and honest states.

```text
You are a product designer and front-end engineer. Build an Interactive Pricing Toggle section for Northline, a cash operations product. The section must work as a standalone demo and as a drop-in module.

GOAL
A pricing block that a finance buyer can trust: aligned numbers, a real monthly/annual toggle, clear plan differences, and no dark patterns.

COPY
- H2: Pricing that matches how finance teams buy.
- Intro: One sentence. Annual billing is optional, not a trap.
- Toggle labels: Monthly / Annual
- Annual helper: "Annual is billed once. No auto-renewal in this demo."
- Plans:
  1. Team — $48 / month, or $480 / year. Up to 3 entities. Email support.
  2. Company — $120 / month, or $1,200 / year. Up to 12 entities. Dual approval. Priority support. Mark as recommended with a quiet label, not a giant ribbon.
  3. Enterprise — Custom. Unlimited entities. SSO. Invoice billing. CTA: Talk to sales.
- Feature comparison rows: Entities, Bank connections, Dual approval, Audit export, SSO, Support
- Footnote: Prices are sample figures for this template.

LAYOUT
- Toggle centered above the plans
- Desktop: 3 plan columns in one bordered table-like structure, shared row alignment
- Price uses tabular numbers; currency and period baseline-align
- Feature matrix below, sticky first column on small screens if needed
- 375: plans stack; recommended plan first; matrix becomes stacked groups per plan OR a horizontally scrollable table with a visible scroll hint

COLOR TOKENS
- bg: #F4F2EC
- surface: #FBFAF7
- ink: #161513
- muted: #5E5A53
- line: #D9D4C8
- recommended: ink left border 3px, not a colored glow
- positive check: #1F7A4D
Primary CTA: ink fill. Secondary CTA: outline.

INTERACTION
- Toggle is a real radiogroup or two buttons with aria-pressed
- Switching billing updates every price and the period label without layout jump
- Annual prices show the yearly total and a muted "equivalent $X / month" line
- Keyboard: Left/Right or Tab between Monthly and Annual
- CTA buttons: default, hover, active, focus, disabled, loading
- "Talk to sales" can open a simple inline form: work email + company
- FAQ under pricing: 4 items (Can I change plans? What is an entity? Do you store bank passwords? How does annual billing work?)

MOTION
- Price change: 160ms opacity crossfade, no slot-machine rolling digits
- Toggle thumb slides 180ms
- prefers-reduced-motion: instant price swap, no slide

STATES
- Monthly selected, Annual selected
- Recommended plan
- Sales form: empty, invalid email, submitting, success
- If a plan is unavailable: disabled CTA with reason text

IMPLEMENTATION
- React state for billing period
- Accessible names for prices ("Company, 120 dollars per month")
- No fake countdown, no "only 2 seats left", no pre-checked add-ons

DO NOT
- Hide the monthly price to force annual
- Confetti on toggle
- Three floating cards with different heights and misaligned CTAs
- Invented "Save 70%" badges

ACCEPTANCE
A user can switch billing, compare features, and understand the recommended plan on mobile. Prices stay aligned. No dark patterns.
```

---

## 03 — Ambient Mesh / Shader Hero Background

**Use for:** hero backgrounds that feel alive without video files or noisy particles.

```text
You are a creative developer. Build a hero section whose background is an ambient mesh / shader-like field. The hero must remain readable, performant, and usable as a drop-in module.

GOAL
A slow, atmospheric background that supports the headline. The visual should feel like light moving through frosted glass, not a screensaver.

HERO CONTENT
- Eyebrow: STUDIO NOTES
- H1: Light, then form.
- Subhead: One sentence about a design system that starts from atmosphere and ends in components.
- Primary CTA: View the system
- Secondary CTA: Read the notes
- Place content in a left-aligned column, max 36rem, with a solid or softly blurred text plate if needed for contrast

VISUAL SYSTEM
- Base: #0E1014
- Mesh colors: #1B3A4B, #C4A574, #7C9A92, #E7E1D6 — low saturation, large blurred fields
- 3 to 5 soft blobs or a fragment-shader approximation using CSS radial gradients
- Optional: a very fine noise overlay at 4–6% opacity
- Optional: a slow 24–40s drift of blob positions
- No hard geometric shapes, no rainbow, no lens flare

READABILITY
- Text contrast WCAG AA against the darkest and lightest points behind the copy
- If the mesh moves under the text, add a left-side scrim: linear-gradient from rgba(14,16,20,0.72) to transparent
- Do not put body text on a busy bright patch

IMPLEMENTATION OPTIONS
Prefer this order:
1. CSS: multiple radial-gradients + filter blur + animated background-position
2. Canvas 2D: 4 blobs with additive blur, requestAnimationFrame, capped at 30fps
3. WebGL only if you can keep the shader short and provide a CSS fallback
Always include a static CSS fallback for reduced motion and for failed canvas init.

PERFORMANCE
- Pause animation when the tab is hidden
- Do not animate on prefers-reduced-motion
- Avoid huge filter blurs on low-end mobile; reduce blob count to 3 under 768px
- No video file, no GIF

INTERACTION
- Pointer move may shift the mesh by at most 12px, and only on desktop
- Touch devices: no pointer tracking
- CTAs remain normal buttons with hover/focus/active states

RESPONSIVE
- Hero min-height 88vh desktop, 78vh mobile
- 375: H1 40px, CTAs stack, mesh still visible but quieter
- Content padding 20px

STATES
- Default animated
- Reduced motion: static mesh
- Canvas unsupported: CSS fallback
- CTA loading not required

DO NOT
- Particle constellations, matrix rain, or audio-reactive visuals
- Unreadable white text on a pale blob
- Scroll-jacking
- A background that causes layout shift

ACCEPTANCE
The headline is readable on first paint. The background is attractive when frozen. Mobile stays smooth. Reduced-motion users see a still composition.
```

---

## 04 — Command-Palette Nav

**Use for:** docs, dashboards, marketing sites with many destinations, power-user navigation.

```text
You are a UI engineer. Build a site header with a command-palette navigation pattern. The demo page should include a marketing header and enough dummy destinations to make search useful.

GOAL
Keyboard-first navigation that still works for mouse and touch users. The palette should feel like a product tool, not a novelty.

HEADER
- Left: wordmark ATLAS
- Center or left-nav: Docs, Guides, API, Changelog
- Right: a search button that looks like an input: "Search or jump to…" with a kbd hint ⌘K / Ctrl+K
- Mobile: wordmark, search icon button, menu button

COMMAND PALETTE
- Opens with click, ⌘K, Ctrl+K, or /
- Overlay: dimmed backdrop, centered panel, width min(640px, calc(100vw - 32px))
- Input autofocused, placeholder "Search pages, guides, and actions"
- Results grouped: Pages, Guides, Actions
- Each row: title, optional breadcrumb, optional shortcut
- Footer hints: ↑↓ to move, Enter to open, Esc to close
- Empty query: show recent + suggested
- No results: "No matches for 'xyz'." with a suggestion to browse Docs

MOCK INDEX (at least 16 items)
Include: Quickstart, Authentication, Create a run, Webhooks, Rate limits, Changelog, Pricing, Security, Status, Contact, Toggle theme, Copy current URL

BEHAVIOR
- Filter is case-insensitive, matches title and keywords
- Arrow keys move selection; wrap at ends
- Enter activates; Esc closes and restores focus to the trigger
- Click outside closes
- Focus trap while open
- Selecting "Toggle theme" actually toggles a light/dark demo theme
- Selecting a page updates a visible "Current page" label on the demo canvas
- Recent items stored in memory for the session

VISUAL
- Light theme default:
  bg overlay rgba(20,20,20,0.4)
  panel #FFFFFF, line #E3E2DC, text #1B1B1A, muted #5F5E59, selected row #F1F1EE
- Dark theme:
  panel #1A1D21, text #E8EAED, selected #242A31
- Radius 12px, 1px border, shadow subtle
- Selected row has a left accent bar, not only a background change

STATES
- Closed, open, typing, results, no results, loading (simulate 150ms only if needed)
- Row hover and keyboard-selected must be distinguishable
- Disabled action example: "Invite teammate" with reason "Available in the app"

MOTION
- Open: panel fade + 8px rise, 160ms
- Close: 120ms
- prefers-reduced-motion: instant open/close

RESPONSIVE
- Desktop: full palette
- 375: panel nearly full width, 12px margins, results max-height 60vh, shortcuts hidden if needed
- Header search button remains reachable

IMPLEMENTATION
- React preferred
- aria-modal dialog, labelled input, listbox or equivalent keyboard pattern
- Do not block page scroll without restoring it on close

DO NOT
- A palette that only works with a mouse
- Unlabeled icon-only close on mobile
- Searching that requires a backend
- Cute empty-state illustrations

ACCEPTANCE
A keyboard user can open the palette, find "Webhooks", open it, and close with Esc. A phone user can open search from the header and tap a result.
```

---

## 05 — Scroll-Triggered Timeline

**Use for:** process stories, changelogs, company history, implementation steps.

```text
You are a designer-engineer. Build a Scroll-Triggered Timeline section that explains how a studio ships a brand system. The section should feel paced and readable, not like a gimmick tied to scroll position.

GOAL
As the reader scrolls, a vertical timeline advances and each step becomes active. Content remains fully available without animation.

COPY
- H2: From first workshop to a system people can use.
- Intro: One sentence.
- Steps:
  1. Listen — stakeholder interviews and a one-page brief
  2. Frame — positioning, naming constraints, visual territory
  3. Design — identity, type, color, and key applications
  4. Systematize — tokens, components, and usage rules
  5. Hand off — files, docs, and a working session
Each step has a 40–60 word body and a small artifact label (e.g. "Deliverable: brief.pdf")

LAYOUT
- Desktop: left rail 280px with step index; right column with the active step's detail. Alternatively a centered spine with alternating sides — pick one and keep it consistent
- A progress line fills as the user scrolls through the section
- Each step has a marker: upcoming (hollow), active (filled accent), complete (filled ink)
- 768 and below: single column, markers on the left, no alternating layout
- Section padding generous; each step min-height auto, not forced 100vh unless the content needs it. Prefer content-sized steps with scroll-margin.

COLOR TOKENS
- bg: #F6F1E7
- ink: #1C1915
- muted: #5C564C
- line: #DDD4C4
- accent: #0F6E56
- complete: #1C1915

INTERACTION
- Use IntersectionObserver, not a scroll-jacking library
- Active step updates when the step crosses ~40% of the viewport
- Clicking a step index scrolls that step into view
- Deep link optional: #step-3
- All step text is in the DOM and readable if JS fails

MOTION
- Progress line height follows scroll, 1:1, no laggy spring
- Active step content opacity 1; inactive desktop detail may sit at 0.55 opacity but must remain readable
- Marker scale 1.0 → 1.08 when active, 180ms
- prefers-reduced-motion: no scale, progress line can jump to active step, all content full opacity

STATES
- Upcoming, active, complete
- Focus-visible on step index buttons
- Reduced motion
- No-JS: static timeline with all steps expanded

RESPONSIVE
- 1280: two-column
- 375: 16px padding, markers 12px, titles 22px, no horizontal overflow
- Sticky index on desktop only; on mobile the index becomes a compact "Step 2 of 5" label

IMPLEMENTATION
- Vanilla JS or React
- Semantic ordered list
- Buttons for step index, not click-only divs

DO NOT
- Hijack the scrollbar or force snap on every wheel tick
- Hide upcoming step text on mobile
- Animate every paragraph letter-by-letter
- Use a horizontal timeline that overflows on phones

ACCEPTANCE
Scrolling tells a clear story. Keyboard users can jump steps. With motion off, the timeline still reads as a complete process.
```

---

## 06 — Testimonial Marquee

**Use for:** social proof rows that stay readable, pausable, and honest.

```text
You are a UI designer and front-end engineer. Build a Testimonial Marquee section. The quotes are fictional sample copy for a template, and the UI must treat them as readable content, not decoration.

GOAL
A slow horizontal marquee of testimonials that can be paused, read, and used on mobile. The motion is optional; the quotes are not.

COPY
- H2: Notes from teams who wanted quieter software.
- Intro: Sample quotes for this template. Replace with real, permissioned testimonials before publishing.
- Provide 8 short quotes, each 18–32 words, with name, role, and company. Keep them specific and modest. No invented metrics.

LAYOUT
- Heading block above, left aligned
- Two rows on desktop, moving in opposite directions, OR one row if two would feel noisy. Prefer one row unless the design stays calm.
- Cards: 320–360px wide, 1px border, 16px radius, 20px padding
- Quote, then a footer with name and role
- Gap 16px
- Duplicate the list once for a seamless loop, but hide duplicates from screen readers (aria-hidden)

COLOR TOKENS
- bg: #FBFAF7
- card: #FFFFFF
- ink: #161513
- muted: #5E5A53
- line: #D9D4C8
- focus: #161513

INTERACTION
- Pause on hover, pause on focus-within, and a visible Pause / Play button
- Button label toggles: "Pause quotes" / "Play quotes"
- Keyboard users can tab to the button and to any card links if present
- Drag or swipe is optional; if implemented, pause while dragging
- Do not require hover to read a quote

MOTION
- Speed: about 40–60 seconds per loop, linear
- No bounce, no acceleration on hover
- prefers-reduced-motion: marquee becomes a static wrapping grid or a horizontally scrollable row with snap, and the Play button is hidden

STATES
- Playing, paused, reduced-motion static
- Focus-visible on the pause button and cards
- If quotes fail to load: "Quotes are unavailable."

RESPONSIVE
- 1280: marquee with edge fade masks of 48px
- 768: same, slightly narrower cards
- 375: cards 84vw, edge fades 24px, pause button remains visible above the row
- Edge fades must not make the first/last visible words unreadable when paused

ACCESSIBILITY
- Section labelled by the h2
- Pause button has an accessible name
- Duplicated marquee content aria-hidden
- Contrast AA
- Do not auto-play if the user has reduced motion enabled

IMPLEMENTATION
- CSS animation preferred for the loop; JS for pause state
- React or vanilla
- No carousel library required

DO NOT
- Fast ticker speeds that make reading impossible
- Star ratings invented for decoration
- Fake company logos presented as real customers
- A marquee with no pause control
- Quotes that move vertically and horizontally at once

ACCEPTANCE
A reader can pause the row, finish a quote, and continue. Reduced-motion users get a static layout. Mobile does not overflow the page.
```
