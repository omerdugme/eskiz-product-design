---
name: "make-interfaces-feel-better"
description: "Polish details that make UI feel right: concentric radius, optical alignment, shadows vs borders, typography rendering, icons, hit areas, motion restraint. Use when building or reviewing UI for polish or when something feels off."
---

# Details that make interfaces feel better

_Source: jakubkrehel/make-interfaces-feel-better, MIT License, Copyright (c) 2026 Jakub Krehel. The original reference files (typography, surfaces, animations, icons, performance) are inlined below._

**Working with other skills:** When `emil-design-eng` is also available, use it for animation decisions (whether to animate, easing, duration, springs, gestures) and use this skill for surfaces, typography, icons, hit areas and the review format. Where they disagree on a number, follow this skill's press scale (`0.96`) and its zero-bounce rule for contextual icon swaps; Emil's subtle bounce applies only to drag-to-dismiss and playful interactions.

Great interfaces rarely come from a single thing. It's usually a collection of small details that compound into a great experience. Apply these principles when building or reviewing UI code. Before suggesting or writing a fix, identify the project's existing styling system and express the change in that system: Tailwind in a Tailwind project, plain CSS in a CSS project, or the established CSS-in-JS approach. Never introduce a second styling system just to apply a polish fix. When the target is a Figma or Framer design rather than code, express the same fixes as design values (radius, padding, stroke, shadow, type settings).

When reviewing, slow the interface down: replay motion at 10% speed in the browser's Animations panel and walk every state: hover, focus, active, loading, empty. What feels off at 10% speed is what's subtly wrong at full speed.

## Core Principles

1. **Concentric border radius.** Outer radius = inner radius + padding. Mismatched radii on nested elements is the most common thing that makes interfaces feel off.
2. **Optical over geometric alignment.** When geometric centering looks off, align optically. Buttons with icons, play triangles, and asymmetric icons all need manual adjustment.
3. **Shadows for elevation, borders for structure.** For buttons, cards, and containers whose border exists only to create depth, prefer layered transparent `box-shadow` values. Keep borders that communicate structure or state: dividers, layout separators, and selected or focus states.
4. **Interruptible animations.** Use CSS transitions for interactive state changes — they can be interrupted mid-animation. Reserve keyframes for staged sequences that run once.
5. **Split and stagger enter animations.** For an infrequent staged entrance where sequence helps communicate hierarchy, break content into semantic chunks and stagger them by ~100ms instead of animating one container. Do not stagger routine, high-frequency interactions.
6. **Subtle exit animations.** Use a small fixed `translateY` instead of full height. Exits should be softer than enters. Use `ease-out` for both enter and exit transitions.
7. **Contextual icon animations.** Animate icons with `opacity`, `scale`, and `blur` instead of toggling visibility: scale `0.25` → `1`, opacity `0` → `1`, blur `4px` → `0px`. With `motion` or `framer-motion` installed, use `transition: { type: "spring", duration: 0.3, bounce: 0 }` (bounce always `0`). Without a motion library, keep both icons in the DOM (one absolute-positioned) and cross-fade with CSS transitions using `cubic-bezier(0.2, 0, 0, 1)`.
8. **Font smoothing.** Apply `-webkit-font-smoothing: antialiased` to the root layout on macOS for crisper text.
9. **Tabular numbers.** Use `font-variant-numeric: tabular-nums` for any dynamically updating numbers to prevent layout shift.
10. **Text wrapping.** `text-wrap: balance` on headings, `text-wrap: pretty` for body text to avoid orphans.
11. **Image outlines.** A subtle `1px` outline with low opacity on images: pure black in light mode (`oklch(0 0 0 / 0.1)`), pure white in dark mode (`oklch(1 0 0 / 0.1)`), never a tinted neutral.
12. **Scale on press.** `scale(0.96)` on click for tactile feedback. Never below `0.95`. Add a `static` prop to disable it when motion would be distracting.
13. **Skip animation on page load.** `initial={false}` on `AnimatePresence` to prevent enter animations on first render, unless the entrance is intentional.
14. **Never use `transition: all`.** Specify exact properties.
15. **Use `will-change` sparingly.** Only for `transform`, `opacity`, `filter`, and only when you notice first-frame stutter.
16. **Minimum hit area.** 44×44px for touch or mobile, at least 40×40px in dense desktop UI. Extend with a pseudo-element if the visible element is smaller. Never let two hit areas overlap.
17. **Match icon stroke to text weight.** `1.5px` stroke beside regular (400) text, `2px` beside semibold (600). One stroke weight per icon set; never mix libraries on one surface.
18. **One SVG, recolored per state.** Icons use `currentColor` and get hover, selected and disabled states from CSS color and opacity. Outline is the default; fill marks the active state.
19. **Motion restraint.** No custom animation on high-frequency interactions. Motion is never the only feedback channel; every animated state change also needs a static cue such as color, icon, or label.

## Common Mistakes

| Mistake | Fix |
| --- | --- |
| Same border radius on parent and child | Calculate `outerRadius = innerRadius + padding` |
| Icons look off-center | Adjust optically with padding or fix SVG directly |
| Border used only to fake elevation | Use layered `box-shadow` with transparency; keep structural and state borders |
| Jarring staged entrance or contextual exit | Stagger infrequent entrances and keep context-preserving exits subtle |
| Numbers cause layout shift | Apply `tabular-nums` |
| Heavy text on macOS | Apply `antialiased` to root |
| Animation plays on page load | Add `initial={false}` to `AnimatePresence` |
| `transition: all` on elements | Specify exact properties |
| First-frame animation stutter | Add `will-change: transform` (sparingly) |
| Tiny hit areas on small controls | Extend with a pseudo-element to 44×44px for touch/mobile, or at least 40×40px in dense desktop UI |
| Hairline icon beside bold text | Match the stroke width to the text weight |
| Separate icon assets per state | One `currentColor` SVG, states via CSS |
| Filled icons everywhere | Outline as default, fill only for the active state |
| Entrance animation on every hover or keystroke | Instant feedback or ≤150ms opacity/color transition |

---

## Typography

### text-wrap: balance

Distributes text evenly across lines, preventing orphaned words on headings and short text blocks. Only works on blocks of 6 lines or fewer (Chromium) or 10 lines or fewer (Firefox). Do not use it on long paragraphs; it is silently ignored. Tailwind: `text-balance`.

```css
h1, h2, h3 { text-wrap: balance; }
```

### text-wrap: pretty

Prevents a single word dangling on the last line without equalizing line lengths. Default for short-to-medium text (paragraphs, descriptions, captions, list items, card text). Tailwind: `text-pretty`.

```css
p, li, figcaption, blockquote { text-wrap: pretty; }
```

| Scenario | Use |
| --- | --- |
| Headings, titles where even distribution matters | `text-wrap: balance` |
| Short-to-medium text — paragraphs, descriptions, captions, UI text | `text-wrap: pretty` |
| Long text (10+ lines), code blocks, pre-formatted text | Neither — leave default |

### Font smoothing (macOS)

Apply once at the root, never per element. Other platforms ignore it.

```css
html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

Tailwind: `<html className="antialiased">`.

### Font family scope

This skill does not require a specific font family. Use the product's existing type system unless the task explicitly asks for a type change. Font smoothing, text wrapping, and tabular numbers are rendering details; they do not override the project's chosen font family.

### Tabular numbers

```css
.counter { font-variant-numeric: tabular-nums; }
```

| Use tabular-nums | Don't use tabular-nums |
| --- | --- |
| Counters and timers | Static display numbers |
| Prices that update | Decorative large numbers |
| Table columns with numbers | Phone numbers, zip codes |
| Animated number transitions | Version numbers (v2.1.0) |
| Scoreboards, dashboards | |

Some fonts (like Inter) change the look of numerals with this property — the digit `1` becomes wider and centered. Verify it looks right in the specific font.

---

## Surfaces

### Concentric border radius

```
outerRadius = innerRadius + padding
```

Most useful when nested surfaces are close together. If padding is larger than `24px`, treat the layers as separate surfaces and choose each radius independently.

```css
/* Good */
.card { border-radius: 20px; padding: 8px; } /* 12 + 8 */
.card-inner { border-radius: 12px; }

/* Bad — same radius on both */
.card { border-radius: 12px; padding: 8px; }
.card-inner { border-radius: 12px; }
```

### Optical alignment

- **Buttons with text + icon:** icon-side padding = text-side padding − 2px (e.g. `padding-left: 16px; padding-right: 14px` with a trailing arrow).
- **Play triangles:** shift the icon slightly right (`margin-left: 2px`); the geometric center is not the visual center.
- **Asymmetric icons (stars, arrows, carets):** best fix is adjusting the SVG viewBox or path; fall back to a 1px margin.

### Shadows instead of borders

For buttons, cards and containers that use a border for depth, prefer a subtle layered `box-shadow`; shadows adapt to any background because they use transparency. Do not apply this to dividers or any border whose purpose is layout separation.

```css
:root {
  --shadow-border:
    0px 0px 0px 1px oklch(0 0 0 / 0.06),
    0px 1px 2px -1px oklch(0 0 0 / 0.06),
    0px 2px 4px 0px oklch(0 0 0 / 0.04);
  --shadow-border-hover:
    0px 0px 0px 1px oklch(0 0 0 / 0.08),
    0px 1px 2px -1px oklch(0 0 0 / 0.08),
    0px 2px 4px 0px oklch(0 0 0 / 0.06);
}

/* Dark mode: a single white ring */
--shadow-border: 0 0 0 1px oklch(1 0 0 / 0.08);
--shadow-border-hover: 0 0 0 1px oklch(1 0 0 / 0.13);

.card {
  box-shadow: var(--shadow-border);
  transition-property: box-shadow;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}
.card:hover { box-shadow: var(--shadow-border-hover); }
```

| Use shadows | Use borders |
| --- | --- |
| Cards, containers with depth | Dividers between list items |
| Buttons with bordered styles | Table cell boundaries |
| Elevated elements (dropdowns, modals) | Form input outlines (for accessibility) |
| Elements on varied backgrounds | Hairline separators in dense UI |
| Hover/focus states for lift effect | |

### Image outlines

- Light mode: pure black, `oklch(0 0 0 / 0.1)`. Dark mode: pure white, `oklch(1 0 0 / 0.1)`.
- Never use a near-black or near-white from the project palette, and never the accent color. Tinted outlines read as dirt on the image edge.

```css
img {
  outline: 1px solid oklch(0 0 0 / 0.1);
  outline-offset: -1px; /* inset so it doesn't add to layout */
}
```

Tailwind: `outline outline-1 -outline-offset-1 outline-black/10 dark:outline-white/10`.

### Minimum hit area

```css
.checkbox { position: relative; width: 20px; height: 20px; }
.checkbox::after {
  content: "";
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  width: 44px; height: 44px;
}
```

If the extended hit area overlaps another interactive element, shrink the pseudo-element as much as needed but no more. Two interactive elements never have overlapping hit areas.

---

## Animations

### Interruptible animations

| | CSS Transitions | CSS Keyframe Animations |
| --- | --- | --- |
| Behavior | Interpolate toward latest state | Run on a fixed timeline |
| Interruptible | Yes — retargets mid-animation | No — restarts from beginning |
| Use for | Interactive state changes (hover, toggle, open/close) | Staged sequences that run once |

### Enter: split and stagger

For infrequent staged entrances (page hero, success state, empty state):

1. Split into logical groups (title, description, buttons).
2. Stagger with ~100ms between groups; for titles consider splitting into words with ~80ms stagger.
3. Combine `opacity`, `blur`, and `translateY`.

```css
.stagger-item {
  opacity: 0;
  transform: translateY(12px);
  filter: blur(4px);
  animation: fadeInUp 400ms ease-out forwards;
}
.stagger-item:nth-child(1) { animation-delay: 0ms; }
.stagger-item:nth-child(2) { animation-delay: 100ms; }
.stagger-item:nth-child(3) { animation-delay: 200ms; }

@keyframes fadeInUp {
  to { opacity: 1; transform: translateY(0); filter: blur(0); }
}
```

Motion equivalent: a parent with `variants={{ visible: { transition: { staggerChildren: 0.1 } } }}` and children with `hidden: { opacity: 0, y: 12, filter: "blur(4px)" }` → `visible: { opacity: 1, y: 0, filter: "blur(0px)" }`.

### Exit animations

Softer and less attention-grabbing than enters.

- Use a small fixed `translateY` (e.g. `-12px`) instead of the full container height.
- Keep some directional movement to show where the element went.
- Exit duration shorter than enter (150ms vs 300ms).
- Slide fully out only when spatial context matters (a drawer closing, a card returning to a list).
- Remove immediately when motion adds no information, the interaction repeats frequently, or reduced motion is requested.

```css
.item-exit {
  opacity: 0;
  transform: translateY(-12px);
  transition: opacity 150ms ease-out, transform 150ms ease-out;
}
```

### Contextual icon animations

Use exactly these values: scale `0.25` → `1`, opacity `0` → `1`, blur `4px` → `0px`, `transition: { type: "spring", duration: 0.3, bounce: 0 }`.

```tsx
import { AnimatePresence, motion } from "motion/react";

<AnimatePresence mode="popLayout" initial={false}>
  <motion.span
    key={isActive ? "active" : "inactive"}
    initial={{ opacity: 0, scale: 0.25, filter: "blur(4px)" }}
    animate={{ opacity: 1, scale: 1, filter: "blur(0px)" }}
    exit={{ opacity: 0, scale: 0.25, filter: "blur(4px)" }}
    transition={{ type: "spring", duration: 0.3, bounce: 0 }}
  >
    <Icon />
  </motion.span>
</AnimatePresence>
```

Import from `"motion/react"` when `motion` is installed, from `"framer-motion"` when that is installed; if both exist, follow the nearest existing imports. Without a motion library, keep both icons in the DOM, absolutely position the active one over the inactive one, and cross-fade `opacity`, `filter` and `scale` with `transition-[opacity,filter,scale] duration-300 ease-[cubic-bezier(0.2,0,0,1)]`. Do not add a dependency just for icon transitions.

| Animate | Don't animate |
| --- | --- |
| Icons that appear on hover (action buttons) | Static navigation icons |
| State change icons (play → pause, like → liked) | Decorative icons |
| Icons in contextual toolbars | Icons that are always visible |
| Loading/success state indicators | Icon labels (text next to icon) |

### Scale on press

```css
.button {
  transition-property: scale;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}
.button:active { scale: 0.96; }
```

Tailwind: `transition-transform duration-150 ease-out active:not-disabled:scale-[0.96]`, applied conditionally through a `static` prop. Motion: `whileTap={{ scale: 0.96 }}`.

### Skip animation on page load

`initial={false}` on `AnimatePresence` works for icon swaps, toggles, tabs and segmented controls. Don't use it when the component relies on `initial` for an intentional first-time entrance (a staggered hero, a loading state). Verify on a full page refresh.

### Motion restraint

- No custom animation on high-frequency interactions; give them instant feedback or a minimal `opacity` or `background-color` transition at ≤150ms.
- Motion is never the only feedback channel.
- Brief and precise beats prominent.
- Honor reduced-motion preferences: keep the static cue, remove unnecessary movement.

---

## Icons

### Match icon stroke to text weight

| Adjacent text | Icon stroke width (24px grid) |
| --- | --- |
| Regular (400), 14–16px | `1.5px` |
| Medium/Semibold (500–600) | `2px` |
| Bold (700), or emphasized standalone | `2.5px` |

One stroke weight per icon set on a surface. Size inline icons relative to the text's cap height, typically `1em`–`1.25em`.

### One SVG, recolored per state

```html
<svg fill="none" stroke="currentColor" stroke-width="2">…</svg>
```

```css
.icon-button { color: oklch(0.552 0.016 285.938); }
.icon-button:hover { color: oklch(0.21 0.006 285.885); }
.icon-button[aria-pressed="true"] { color: oklch(0.623 0.188 259.815); }
.icon-button:disabled { opacity: 0.4; }
```

Strip hardcoded `fill` and `stroke` colors when importing icons.

### Outline default, fill active

| Variant | Use for |
| --- | --- |
| Outline | Default state: toolbars, list rows, inline with text |
| Fill | Selected or active state: active tab, toggled bookmark, liked heart |

### Design at render size

- Test every icon at the smallest size it renders, often `16px`.
- Prefer simplified glyphs for small contexts.
- Use the set's native grid sizes (`16`, `20`, `24`), not fractional scales.
- Use SVG, not raster.

### Icons in RTL

| Flip | Don't flip |
| --- | --- |
| Back/forward arrows, navigation chevrons | Logos and brand marks |
| Text alignment, lists, indent | Checkmarks |
| Directional send glyphs | Clocks, cups, pencils |
| Speaker waves tied to reading direction | Media playback controls |

```css
[dir="rtl"] .icon-directional { scale: -1 1; }
```

Give every icon-only control an accessible name and hide purely decorative icons from assistive technology.

---

## Performance

### Transition only what changes

Never `transition: all` or Tailwind's `transition-all`. Tailwind's bare `transition` maps to a curated list (colors, opacity, shadow, transforms), but still prefer naming exactly what changes. `transition-transform` covers `transform, translate, scale, rotate`; for several non-transform properties use `transition-[scale,opacity,filter]`.

```css
.button {
  transition-property: scale, background-color;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}
```

### will-change

| Property | GPU-compositable | Worth using `will-change` |
| --- | --- | --- |
| `transform` | Yes | Yes |
| `opacity` | Yes | Yes |
| `filter` (blur, brightness) | Yes | Yes |
| `clip-path` | Newer Chromium only | Rarely |
| `top`, `left`, `width`, `height` | No | No |
| `background`, `border`, `color` | No | No |

Never `will-change: all`. Only add it when you notice first-frame stutter (Safari benefits most); each extra layer costs memory.

---

## Review Output Format

Use `full` when no review mode is supplied.

| Mode | Coverage | Finding cap |
| --- | --- | --- |
| `quick` | Primary user path and highest-traffic states; report only `HIGH` and `MEDIUM` issues | 5 |
| `full` | Entire requested scope across typography, surfaces, animations, icons, and performance | 15 |

### Scope and coverage

State the mode, exact scope, framework, styling conventions, and any review boundary. Show what was actually inspected:

| Category | Evidence inspected | Result |
| --- | --- | --- |
| Typography | Files, components, states, or checks | Findings count, `Clear`, or `Not reviewed` with a reason |

Include all five categories (Typography, Surfaces, Animations, Icons, Performance). Never imply an uninspected surface was reviewed.

### Findings

Group findings by principle. Use a markdown table with **Severity**, **Location**, **Before**, **After**, and **Why** columns. Never use separate "Before:" / "After:" lines.

- **Severity:** `HIGH` makes an interaction inaccessible, misleading, unreadable, or repeatedly disruptive; `MEDIUM` creates a noticeable usability or consistency problem; `LOW` is isolated polish and appears only in `full` mode.
- **Location:** `path/to/file:line`. If there are no source files (a Figma frame, a Framer page), cite the exact screen and component.
- **Before / After:** current implementation and an actionable replacement.
- **Why:** the violated principle and its user impact.

Consolidate a repeated systemic issue into one row and list every affected location. Omit principles with no findings and never pad the report.

Example:

#### Concentric border radius
| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| LOW | `src/Card.tsx:28` | `rounded-xl` on card + `rounded-xl` on inner button (`p-2`) | `rounded-2xl` on card (`8 + 8 = 16`), `rounded-lg` on inner button | Nested corners should be concentric |

### Considered but rejected

Include 1–3 real candidates in `quick` mode and 2–5 in `full` mode:

| Location | Candidate | Rejected because |
| --- | --- | --- |
| `src/Card.tsx:28` | Increase the shadow | Existing depth matches the shared surface token; changing one card would reduce consistency |

Do not invent filler.

### Verification and verdict

1. **Verification:** list the exact commands or interactions run and their observed results. Walk every relevant state and inspect motion at 10% speed when animation is involved. Label anything not run as **Not verified**.
2. **Verdict:** `Block` if any `HIGH` finding remains, `Needs changes` if only `MEDIUM` or `LOW` remain, `Approve` only when no actionable findings remain. List every unverified check beside the verdict.

When there are no findings, state "No actionable interface-polish findings", report verification and rejected candidates, and end with `Approve`.