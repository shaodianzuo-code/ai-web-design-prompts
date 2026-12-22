# AI Web Design Prompts

Free, copy-paste **plain-text prompts** for building distinctive websites, landing pages, UI sections, motion, and AI video with Cursor, Claude Code, Codex, v0, and other AI builders.

English first. 中文说明见文末 [中文简介](#中文简介).

---

## Why AI-generated sites look the same

Ask Cursor, Claude Code, Codex, or v0 to “make a modern SaaS landing page” and you usually get the same page:

- Inter or a system sans, a purple-to-blue gradient, and a centered hero
- Three equal feature cards with generic icons
- Soft gray body text on white, with no real type scale
- Buttons that change color on hover and do nothing else
- A layout that collapses awkwardly below 768px
- Missing hover, focus, active, disabled, loading, empty, and error states

The model is not “bad at design.” It is filling in the **statistical average** of public landing pages, because the brief never specified hierarchy, tokens, motion, breakpoints, or component behavior.

A useful prompt is a design spec written in plain language. It tells the builder *what the page is*, *how it is structured*, and *how it should feel when someone uses it*.

## What a structured prompt actually controls

These files treat a prompt as a production brief. Each one specifies:

| Layer | What to lock down | Why it matters |
| --- | --- | --- |
| **Layout hierarchy** | Nav, hero, proof, features, detail, CTA, footer — and which element is visually dominant | Stops the “everything is the same size” look |
| **Color system** | Named tokens, contrast pairs, accent usage, dark/light surfaces | Replaces random gradients with a palette |
| **Type & spacing** | Display / title / body / caption scale, measure, rhythm | Makes the page readable and editorial |
| **Micro-interactions** | Hover, press, focus rings, 150–250ms easing, reduced-motion fallback | The page feels built, not generated |
| **Responsive breakpoints** | 375 / 768 / 1024 / 1280 behavior, not just “make it responsive” | Prevents desktop-only mockups |
| **Component states** | Default, hover, focus, active, disabled, loading, empty, error | UI that can actually ship |

Paste the prompt as-is for a first result. Then iterate in the same chat: swap the product name, tighten copy, or change one token at a time.

## Repository map

```
ai-web-design-prompts/
├── README.md
├── LICENSE
└── prompts/
    ├── landing-pages.md        # 6 full-page briefs
    ├── sections-and-motion.md  # 6 section & motion briefs
    └── video-prompts.md        # 4 structured video templates
```

| File | Contents |
| --- | --- |
| [`prompts/landing-pages.md`](prompts/landing-pages.md) | Developer SaaS, AI Product Launch, Editorial Portfolio, Minimalist Fintech, Documentation Hub, Agency Showcase |
| [`prompts/sections-and-motion.md`](prompts/sections-and-motion.md) | Bento Feature Grid, Interactive Pricing Toggle, Ambient Mesh/Shader Hero Background, Command-Palette Nav, Scroll-Triggered Timeline, Testimonial Marquee |
| [`prompts/video-prompts.md`](prompts/video-prompts.md) | Product Reveal, UI Motion Demo, Cinematic Brand Opener, Minimalist Explainer |

All prompts are MIT-licensed. Use them for personal work, client work, and commercial sites.

## Quick start

1. Open the file that matches the job (full page, section, or video).
2. Copy **one** prompt block, including the implementation constraints at the bottom.
3. Paste it into Cursor, Claude Code, Codex, or v0.
4. After the first pass, send a short follow-up instead of rewriting the whole brief:

```text
Keep the layout, tokens, and motion. Replace the product with [your product].
Rewrite headlines in a quieter, more technical voice. Do not add a purple gradient.
```

### Example: generate a developer SaaS landing page

1. Open [`prompts/landing-pages.md`](prompts/landing-pages.md).
2. Copy **01 — Developer SaaS**.
3. Paste into your builder and ask it to implement a complete, runnable page.
4. Review against the checklist in the prompt: type scale, contrast, focus states, 375px layout, `prefers-reduced-motion`.

### Example: drop in one section

If the page already exists, do not regenerate the whole site. Copy a section prompt from [`prompts/sections-and-motion.md`](prompts/sections-and-motion.md) and add:

```text
Match the existing page tokens. Insert this section between the hero and the footer.
Do not restyle unrelated components.
```

### Example: brief an AI video model

Copy a template from [`prompts/video-prompts.md`](prompts/video-prompts.md), fill the `{{VARIABLES}}`, and paste the assembled prompt into your video tool. Keep shot timing, camera, lighting, and negative constraints together — splitting them is how clips drift.

## How to use these with common tools

- **Cursor / Claude Code / Codex** — Ask for a complete runnable project (Vite + React + Tailwind, or a single HTML file). Request real copy, not lorem ipsum.
- **v0** — Paste the prompt and ask for a single React + Tailwind page. If the first result is generic, reply with the “Do not” list from the prompt.
- **Chat-style builders** — Paste the full brief in one message. Follow up with one change per turn (color, copy, or a single section).

Tips that consistently improve output:

- Keep one visual system per generation. Mixing two prompts in one message produces mush.
- Name the product and the audience. “A landing page” is not a brief.
- Forbid the defaults you do not want: purple gradients, three identical cards, Inter-only type, stock handshake photos.
- Ask for states and breakpoints explicitly. Models skip them unless told.

## Design principles used in this repo

1. **One dominant idea per viewport.** The hero has one headline, one supporting line, and one primary action.
2. **Tokens before decoration.** Color, type, radius, and shadow are named so later edits stay consistent.
3. **Motion with a job.** Animation should explain hierarchy, state, or spatial relationship — not decorate every card.
4. **Copy is part of the design.** Specific product language beats “Unlock the future of work.”
5. **Accessibility is a layout constraint.** Contrast, focus order, keyboard use, and reduced motion are specified up front.

## Contributing

Issues and pull requests that add **complete, copy-paste prompts** are welcome. A useful contribution includes layout hierarchy, tokens, states, breakpoints, motion, and a short “Do not” list. Incomplete one-liners will be declined.

## License

[MIT](LICENSE)

---

## Full Library / 完整提示词库

This repository is a free starter set: six landing pages, six sections, and four video templates.

For a larger catalog of the same kind of plain-text briefs, [VibUI](https://vibui.dev) maintains a library of **5,100+** prompts: **3,400+** website prompts covering full pages, sections, and motion, plus **2,400+** AI video prompts. About **1,000** entries include complete source code, and new prompts are added weekly.

The prompts are plain text with no lock-in. They work with Claude, Cursor, v0, Bolt, Windsurf, ChatGPT, Replit, GitHub Copilot, Gemini, and similar tools.

Access is a one-time payment with no auto-renewal. The annual plan is **$19.99**; quarterly and lifetime plans are also available. You can browse the library without signing in. After signing in, you can copy **2** prompts for free.

本仓库提供可直接复制的免费提示词。若需要更完整的网站与视频提示词库，可查看 [VibUI](https://vibui.dev)。

---

## 中文简介

这是一份面向 Cursor、Claude Code、Codex、v0 等工具的**纯文本提示词**开源合集，覆盖网站落地页、页面模块与动效、以及 AI 视频分镜。

直接让模型“做个好看的官网”，结果往往千篇一律：默认字体、紫蓝渐变、三列卡片、缺少交互状态和移动端细节。原因通常不是模型不会设计，而是提示词没有写清版式层级、色彩系统、微交互动效、响应式断点和组件状态。

**怎么用**

1. 按任务打开对应文件：整页、模块、或视频。
2. 完整复制其中一条提示词，粘贴到 Cursor / Claude Code / Codex / v0。
3. 先看第一版，再在同一对话里改产品名、文案或单个视觉变量，不要一次混用多套风格。

**目录**

- [`prompts/landing-pages.md`](prompts/landing-pages.md)：6 个完整落地页提示词
- [`prompts/sections-and-motion.md`](prompts/sections-and-motion.md)：6 个模块与动效提示词
- [`prompts/video-prompts.md`](prompts/video-prompts.md)：4 个结构化视频提示词模板

提示词以英文撰写，便于主流模型稳定执行；可按需替换品牌、文案与技术栈。许可证为 MIT。
