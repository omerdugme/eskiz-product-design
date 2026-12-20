# Eskiz

**Claude skills for UX/UI and product designers.** A phased workflow from brief to Figma, plus prototyping, portfolio, design systems, UI quality checks and ~200 design principles drawn from real audits. One plugin, one install.

By **Ömer Düğme** ([@omerdugme](https://github.com/omerdugme)) · Digital Product Designer, UI/UX Designer

> **Language:** The skills are written in Turkish and Claude replies in Turkish by default. Ask in English and it will answer in English.

## What's inside

| Area | What it does | Skills |
|---|---|---|
| **UX workflow** | Brief → solution options → wireframes → UI in Figma. Heuristic evaluation for existing products. | calisma-tarzi, ux-brief-analizi, cozum-yollari-wf, ui-tasarim-figma, uzman-analizi |
| **Design principles** | ~200 rules from expert reviews and user tests; wireframes and UI are checked against them | inside calisma-tarzi |
| **Prototyping** | Clickable code prototypes, recreating a site's visual system, building and reviewing portfolios | prototip, site-kopyalama, portfolyo |
| **Figma & design systems** | File audits, naming, variables/tokens, color palettes, typography | figma-dosya-yonetimi, better-colors, better-typography |
| **UI quality** | Apple HIG, UI polish, motion, web interface guidelines, landing page direction, diagrams | apple-design, make-interfaces-feel-better, emil-design-eng, web-design-guidelines, design-taste-frontend, diagram-design |
| **Thinking tools** | Refining ideas, stress-testing plans, stakeholder questionnaires, coding discipline | idea-refine, interview-me, grilling, to-questionnaire, karpathy-guidelines |
| **Training** | Turning articles into workshop material for PM–designer collaboration training | pm-designer-training-research |
| **Content research** | Video trends, transcript analysis, a channel's best-performing videos | trend-kesfi, transkript-analizi, outlier-video-bulucu |

## Quick setup

Install these from the **Plugins** page in Claude, then sign in to Figma and Firecrawl with your own accounts:

| | What | Type |
|---|---|---|
| ✅ Required | **Eskiz** | This plugin |
| ✅ Required | **Figma** | Plugin (connector + skills) |
| ✅ Required | **Firecrawl** | Plugin (connector + skills) |
| ⭐ Recommended | **Design** (Anthropic) | Plugin: handoff, accessibility and critique |
| ➕ Optional | Google Drive, Gmail, Slack | Connectors: if your briefs live there |

## Install

### Claude app (claude.ai / desktop)

Download `eskiz.plugin` from the **Releases** page, open it in the app and install. For a single skill, zip its `skills/<skill>` folder and upload it under Settings → Skills.

### Claude Code

```
/plugin marketplace add omerdugme/eskiz-product-design
/plugin install eskiz@eskiz
```

## Requirements

The skills give the same results only with these connections. Each one uses your own account.

| Needed | For which skills | How |
|---|---|---|
| **Figma connector** and **Figma plugin** (figma-use, figma-generate-design, figma-generate-library) | ui-tasarim-figma, figma-dosya-yonetimi, uzman-analizi | Connect Figma in Claude and install the Figma plugin |
| **Firecrawl connector** and **Firecrawl plugin** | content research, site-kopyalama, uzman-analizi (benchmark) | Connect Firecrawl in Claude |
| **Docs and Design artifacts** | UX workflow (each phase opens as a doc or canvas on the right) | Built into the Claude app; depends on your plan |
| **A browser** (Claude in Chrome or the desktop app's browser) | uzman-analizi (browsing the live site) | Chrome extension or Claude desktop app |
| **Internet access (GitHub)** | better-colors, better-typography, diagram-design | These skills fetch their sources from GitHub at a pinned version |

Without a connection, a skill still runs but skips that step or asks you for a screenshot.

## Everything I use

To match my setup exactly, you also need the items below. They belong to others or ship with Claude, so they are not in this repo; install them from their own sources.

### Plugins from Claude's directory

| Plugin | What for | Used by |
|---|---|---|
| **Figma** | Drawing in Figma, design systems, code ↔ design (figma-use, figma-generate-design, figma-generate-library, figma-design-to-code…) | ui-tasarim-figma, figma-dosya-yonetimi, prototip |
| **Firecrawl** | Web search, reading pages, extracting a site's design system, video transcripts | content research, site-kopyalama, uzman-analizi |
| **Design** (Anthropic) | Design critique, accessibility audit, UX copy, research synthesis, handoff | Phase 5 · Handoff (design-handoff) |
| **Playwright** | Browser automation and screenshots | uzman-analizi, prototype checks |

### Connectors

Each one uses your own account.

| Connector | What for |
|---|---|
| **Figma** | Reading and writing files — required (Phase 4, Figma tools) |
| **Firecrawl** | Web research — for content and analysis skills |
| **Framer** | Building and publishing sites |
| **Google Drive, Docs, Sheets, Slides** | Reading and editing briefs, reports and decks |
| **Gmail, Google Calendar** | Request and meeting context |
| **Slack** | Tracking requests and feedback |
| **PostHog** | Product analytics; data to back up expert reviews |

### Built into Claude

Nothing to install, but they need to be turned on:

- **Artifact types:** Docs (each phase's document), Design canvas (wireframes), Slides, Sheets
- **File skills:** docx, pptx, xlsx, pdf
- **Research:** deep-research, web search
- **Browser:** Claude in Chrome or the Claude desktop app's browser (live site reviews)
- **Computer use:** via the Claude desktop app
- **Other:** video-making, skill-creator, google-workspace

### Tools outside Claude

- **Figma:** main design tool
- **Gemini:** image generation and rendering
- **Code-based rendering:** HTML/CSS, canvas, Lottie JSON animations

## How to use

Just ask; the right skill kicks in on its own:

- "Analyze this brief" → Phase 1
- "Approved, continue" → Phase 2 solution options, then wireframes
- "Draw the wireframes in this Figma file: <link>" → Phase 4
- "Run an expert review of this site's mobile web: <url>"
- "Turn the wireframes into a clickable prototype"
- "Build a landing page in the style of this site: <url>"
- "Audit this file" / "Build a palette from this brand color"
- "What's trending in the travel niche this month?"
- "Grill this plan" / "Turn this into a questionnaire for the PM"
- "What can I use from these links for my training?"

Claude stops for approval at the end of each phase. The tone is short and decisive: instead of asking about every unclear point, it marks assumptions with `[VARSAYIM]` and keeps going. The rules live in the `calisma-tarzi` skill.

## Design principles

`skills/calisma-tarzi/references/tasarim-ilkeleri.md`: ~200 rules from 3 expert reviews and 1 user test (9 participants) in e-commerce and insurance. Tagged by Nielsen's 10 heuristics, grouped by screen type; rules that came up in more than one study are marked ★. Client names have been anonymized.

Wireframes and UI decisions are checked against these rules. To grow your own rule set, copy the file into your project; the expert review skill adds new findings to that copy.

## License

© 2026 Ömer Düğme. The original skills are licensed under **CC BY-NC-ND 4.0**:

- You may use them and share them unchanged, with the author's name.
- You may not publish or sell a modified or renamed version.
- You may not remove the "Yazar: Ömer Düğme" line or the license notice.

See `LICENSE` for details. Third-party open-source skills included in the package keep their own licenses (`CREDITS.md`).
