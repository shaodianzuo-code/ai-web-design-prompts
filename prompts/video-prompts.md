# AI Video Prompt Templates

Four structured templates for product and brand video. Each template has:

1. **Variables** to fill in
2. **A shot list** with timing
3. **Camera, lighting, and grade**
4. **On-screen text / UI rules**
5. **Audio direction**
6. **Negative constraints**
7. **An assembled prompt** you can paste after filling the variables

These briefs are model-agnostic. They work as a starting point for tools that accept a long text prompt (for example Runway, Kling, Luma, Pika, and similar). If a tool has a short prompt limit, keep the shot list and negative constraints, and drop the audio paragraph.

中文：先填写 `{{变量}}`，再复制「Assembled prompt」。镜头时长、光线和负面约束请一起保留，避免画面跑偏。

---

## How to fill a template

- Replace every `{{VARIABLE}}`. Do not leave braces in the final prompt.
- Keep duration and aspect ratio explicit.
- Describe what the camera sees, not the brand strategy.
- If the tool supports a negative prompt field, paste the Negative block there; otherwise append it.
- Generate one shot at a time if the model struggles with multi-shot continuity, then edit.

---

## 01 — Product Reveal

**Use for:** hardware, packaged goods, app icons as objects, launch teasers.  
**Default length:** 8 seconds · 16:9 or 9:16.

### Variables

```text
{{PRODUCT_NAME}}        e.g. Northline Field Kit
{{PRODUCT_OBJECT}}      e.g. a matte olive metal tin with a debossed wordmark
{{SURFACE}}             e.g. honed limestone
{{KEY_DETAIL}}          e.g. the lid seam and a small orange pull tab
{{BRAND_COLOR}}         e.g. warm orange #FF4D1A
{{END_LINE}}            e.g. Field Kit
{{ASPECT}}              16:9 or 9:16
{{DURATION}}            8s
```

### Shot list

| Time | Shot | Action |
| --- | --- | --- |
| 0.0–2.0s | Extreme close-up, shallow depth | Darkness, then a thin highlight travels across `{{KEY_DETAIL}}` |
| 2.0–5.0s | Slow pull back | The full `{{PRODUCT_OBJECT}}` is revealed on `{{SURFACE}}` |
| 5.0–7.0s | 15° orbit, locked horizon | Soft shadow shifts; material reads clearly |
| 7.0–8.0s | Hold | `{{END_LINE}}` fades in, small, lower third |

### Assembled prompt

```text
{{DURATION}} cinematic product reveal, {{ASPECT}}.

A single hero object: {{PRODUCT_OBJECT}} for {{PRODUCT_NAME}}. It sits on {{SURFACE}} in a quiet studio. No hands in the first half. No extra props.

Shot 1 (0-2s): extreme close-up of {{KEY_DETAIL}}. Near darkness. A narrow specular highlight moves slowly across the material. Shallow depth of field, 85mm macro feel.

Shot 2 (2-5s): camera pulls back in one continuous move to a three-quarter view. The full object is readable. Soft contact shadow. Background falls off to a warm dark gray.

Shot 3 (5-7s): slow 15-degree orbit. Horizon stays level. The {{BRAND_COLOR}} accent is visible but small.

Shot 4 (7-8s): camera holds. The words "{{END_LINE}}" fade in at the lower third in a clean grotesk, small, high contrast. No logo animation beyond a fade.

Lighting: large soft key from upper left, weak fill, subtle rim to separate the object from the background. No colored gel lighting.

Grade: restrained, filmic, slightly warm highlights, true material color. Fine grain. No teal-orange blockbuster grade.

Motion: slow, confident, no whip pans, no speed ramps.

Audio: quiet room tone, one soft lid or material sound at the reveal, no voiceover, no stock epic drums.

Negative: no text except the final end line, no watermark, no extra logos, no people, no cluttered table, no neon, no lens dirt, no morphing geometry, no melting type, no jump cuts, no CGI plastic look.
```

---

## 02 — UI Motion Demo

**Use for:** app walkthroughs, feature clips, launch videos that must show a real interface.  
**Default length:** 12 seconds · 16:9.

UI video models often invent illegible interfaces. This template forces a simple screen, large type, and one task.

### Variables

```text
{{PRODUCT_NAME}}     e.g. Lumen
{{SCREEN}}           e.g. a research answer view
{{USER_TASK}}        e.g. ask a question and open a citation
{{UI_THEME}}         e.g. warm paper background, ink text, green accent
{{KEY_UI_COPY}}      e.g. "Answers with the receipts attached."
{{DEVICE}}           e.g. laptop screen, straight-on, no lifestyle desk clutter
{{ASPECT}}           16:9
{{DURATION}}         12s
```

### Shot list

| Time | Shot | Action |
| --- | --- | --- |
| 0.0–2.5s | Straight-on screen | Idle `{{SCREEN}}` with `{{KEY_UI_COPY}}` readable |
| 2.5–6.0s | Same framing | Cursor or tap performs the first half of `{{USER_TASK}}` |
| 6.0–10.0s | Slight push-in | The result appears: citation, panel, or confirmation |
| 10.0–12.0s | Hold | Product name, no extra marketing montage |

### Assembled prompt

```text
{{DURATION}} UI motion demo, {{ASPECT}}, clean screen recording aesthetic mixed with subtle camera presence.

Show {{DEVICE}} displaying {{PRODUCT_NAME}}. The interface theme is {{UI_THEME}}. Typography is large and readable. The screen contains only the UI needed for this task.

The user task: {{USER_TASK}}.

0.0-2.5s: static, straight-on view of {{SCREEN}}. The line "{{KEY_UI_COPY}}" is sharp and correctly spelled. No fake unreadable paragraphs.

2.5-6.0s: a single cursor moves with natural ease and performs the first step of the task. Buttons have a clear hover and press state. No random cursor wandering.

6.0-10.0s: the result state appears. If a panel opens, it slides 12-16px and fades in. If a citation or detail opens, it is highlighted once. Camera pushes in slightly, still keeping text readable.

10.0-12.0s: hold on the completed state. "{{PRODUCT_NAME}}" appears small in a corner or end card.

Lighting: even screen brightness, no glare blobs covering text, no moiré.

Grade: neutral, accurate UI colors, no heavy film grade that muddies text.

Motion: UI animation 150-250ms, camera moves slow. No spinning devices, no exploding layers, no isometric deconstruction.

Audio: soft UI click, quiet room tone, no voiceover unless added later in edit.

Negative: no gibberish text, no misspelled brand name, no extra fingers covering the screen, no warped perspective that makes UI unreadable, no notification spam, no watermark, no stock "hacker" code rain, no purple AI glow, no morphing buttons.
```

### Extra constraint for stubborn models

If the first generation garbles UI text, regenerate with this shorter follow-up and composite real UI in edit:

```text
Same shot, but the screen is a clean blank {{UI_THEME}} interface with only three large readable words: {{PRODUCT_NAME}}. No other text.
```

---

## 03 — Cinematic Brand Opener

**Use for:** studio reels, launch films, title sequences.  
**Default length:** 10 seconds · 16:9 or 2.39:1 letterboxed inside 16:9.

### Variables

```text
{{BRAND_NAME}}       e.g. Field & Form
{{WORLD}}            e.g. a coastal print studio at blue hour
{{MOTIF}}            e.g. wet ink, paper fibers, and a single orange registration mark
{{TITLE}}            e.g. FIELD & FORM
{{TAGLINE}}          e.g. Brands with a point of view.
{{ASPECT}}           16:9
{{DURATION}}         10s
```

### Shot list

| Time | Shot | Action |
| --- | --- | --- |
| 0.0–3.0s | Texture macro | `{{MOTIF}}` in motion, almost abstract |
| 3.0–6.5s | Wide environment | `{{WORLD}}` with one human-scale detail, no posed portrait |
| 6.5–8.5s | Detail insert | A tool, hand, or material related to the motif |
| 8.5–10.0s | Title card | `{{TITLE}}` then `{{TAGLINE}}` |

### Assembled prompt

```text
{{DURATION}} cinematic brand opener, {{ASPECT}}, for {{BRAND_NAME}}.

The world: {{WORLD}}.
The visual motif: {{MOTIF}}.

0.0-3.0s: macro texture shot. {{MOTIF}} fills the frame. Slow lateral camera move. Shallow depth. The image is tactile and specific.

3.0-6.5s: cut to a wide, quiet view of {{WORLD}}. Natural light. One small human-scale detail — a coat on a chair, a lamp, a stack of paper — but no one looking at camera. Composition uses negative space.

6.5-8.5s: insert shot of a working detail related to the motif. Hands may appear only if they are doing a real task; no handshake, no thumbs-up.

8.5-10.0s: cut to a simple title card. "{{TITLE}}" centered, then "{{TAGLINE}}" smaller beneath. High contrast, generous margins. No animated particle logo.

Camera: locked-off or very slow moves. 35mm or 50mm feel. No drone cliché unless the world truly requires it.

Lighting: motivated by the world — window light, practical lamps, blue hour. No beauty-dish glamour.

Grade: cohesive, slightly muted, protected highlights, readable blacks. Fine grain.

Audio: location atmosphere from {{WORLD}}, one tactile sound from the motif, then silence under the title. No trailer braams.

Negative: no stock office, no smiling team montage, no lens flares, no glitch transitions, no unreadable title, no extra brand names, no watermark, no morphing faces, no oversaturated travel-ad look.
```

---

## 04 — Minimalist Explainer

**Use for:** 15–20s product explainers, onboarding clips, feature definitions.  
**Default length:** 16 seconds · 16:9 or 1:1.

This template is designed for clarity. It uses a limited visual language so the model does not invent a chaotic story.

### Variables

```text
{{PRODUCT_NAME}}     e.g. Keel
{{PROBLEM}}          e.g. a failed request disappears between services
{{MECHANISM}}        e.g. one timeline that holds every span
{{OUTCOME}}          e.g. the slow hop is obvious
{{VISUAL_SYSTEM}}    e.g. dark background, thin lines, one cyan accent, mono labels
{{END_LINE}}         e.g. See the request.
{{ASPECT}}           16:9
{{DURATION}}         16s
```

### Shot list

| Time | Beat | Visual |
| --- | --- | --- |
| 0.0–3.0s | Problem | `{{PROBLEM}}` shown as a simple diagram |
| 3.0–8.0s | Mechanism | `{{MECHANISM}}` assembles in 3 clear steps |
| 8.0–13.0s | Outcome | `{{OUTCOME}}` is visible without narration |
| 13.0–16.0s | End card | `{{PRODUCT_NAME}}` + `{{END_LINE}}` |

### Assembled prompt

```text
{{DURATION}} minimalist explainer, {{ASPECT}}, for {{PRODUCT_NAME}}.

Visual system: {{VISUAL_SYSTEM}}. Flat or lightly dimensional graphic space. Lots of empty margin. Maximum two type sizes on screen at once. All on-screen words must be spelled correctly.

Beat 1 — Problem (0-3s):
Show {{PROBLEM}} with a simple diagram. One short label only. No paragraph text.

Beat 2 — Mechanism (3-8s):
{{MECHANISM}} appears in three steps. Each step adds one element. Motion is linear and easy to follow. No decorative particles.

Beat 3 — Outcome (8-13s):
{{OUTCOME}}. The viewer should understand the change without a voiceover. Hold long enough to read.

Beat 4 — End card (13-16s):
"{{PRODUCT_NAME}}" and "{{END_LINE}}". Centered. Still. No bounce.

Camera: locked graphic frame, or a very slow push. No handheld.

Lighting: even, graphic, no cinematic smoke.

Grade: clean, high contrast, brand colors only.

Audio: three soft ticks matching the three mechanism steps, then silence. Optional calm voiceover can be added in edit; do not generate a talking presenter.

Negative: no mascot, no 3D character, no busy infographic, no tiny unreadable labels, no fake dashboard clutter, no watermark, no random English gibberish, no rapid montage, no stock footage of people in meetings.
```

---

## Production notes

- **Continuity:** reuse the same variables across shots if you generate clip-by-clip.
- **Text:** if the model cannot render type reliably, generate picture only and add titles in the editor.
- **UI:** real product footage composited into a generated plate usually beats a fully generated interface.
- **Length:** shorter clips fail less. A 8–12s shot with one action is more usable than a 30s story.
- **Rights:** replace sample product names before publishing. Do not present fictional testimonials or customers as real.
