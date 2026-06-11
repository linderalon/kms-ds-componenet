# New KMS Homepage Component

Create a new self-contained HTML component that integrates safely into the KMS homepage page system without breaking other components.

## How to invoke

```
/new-component [name] [description]
```

**Examples:**
- `/new-component featured-agents "Grid of agent profile cards with hover bio"`
- `/new-component video-hero "Full-width autoplay video banner with CTA"`
- `/new-component testimonials "Quote carousel on dark background"`

If no arguments are provided, ask the user: what should this component be called, and what should it do?

---

## Your job

Design whatever the user asks for. The design is entirely up to you and the user.

The only thing this skill enforces is **platform compliance**: the rules below ensure the component can be dropped into any page alongside other components without conflicts or leaks.

---

## Compliance rules — non-negotiable

### 1. File path
Save to: `/Users/alonlinder/Desktop/Claude Demos/claude html codes/[slug].html`
Where `[slug]` is the component name lowercased with hyphens (e.g. `featured-agents.html`).

### 2. Unique CSS namespace prefix
- Pick a short 3–5 letter prefix from the component name (e.g. `fag` for featured-agents, `vhr` for video-hero).
- Every CSS class and the root div must use this prefix: `.kms-fag`, `.fag-card`, `.fag-title`, etc.
- This is the primary safeguard against style collisions on shared pages.

### 3. Required root element class
The outermost wrapper must always include the platform class:
```html
<div class="kms-ds-homepage-component kms-[prefix]">
```

### 4. Scoped CSS — no leaking styles
Every CSS rule must be scoped under `.kms-[prefix]`. Start the stylesheet with:
```css
.kms-[prefix] *, .kms-[prefix] *::before, .kms-[prefix] *::after {
  box-sizing: border-box; margin: 0; padding: 0;
}
```
Never write bare tag selectors (`h2 { }`, `p { }`, `a { }`) — always prefix them (`.kms-[prefix] h2 { }`).

### 5. Configuration guide box — always first inside `<style>`
```css
/*
╔══════════════════════════════════════════════════════════════════════╗
║       [COMPONENT NAME IN CAPS] — CONFIGURATION GUIDE               ║
╠══════════════════════════════════════════════════════════════════════╣
║  WHAT THIS IS:                                                       ║
║  [1-2 sentence plain-English description of what this renders]      ║
║                                                                      ║
║  QUICK REFERENCE — what to edit and where:                          ║
║  • [List every configurable thing: colors, text, counts, URLs, etc.]║
╚══════════════════════════════════════════════════════════════════════╝
*/
```

### 6. Floating layers must use `position: fixed`
Dropdowns, tooltips, modals, flyouts — anything that visually escapes the component's natural height — must use `position: fixed`, never `position: absolute`. Use `getBoundingClientRect()` to position at open time and update on scroll/resize. Set `z-index: 99999`.

### 7. Responsive breakpoints — always include all four
```css
@media (max-width: 960px)  { /* tablet — matches KDS MD breakpoint */ }
@media (max-width: 600px)  { /* mobile — matches KDS SM breakpoint */ }
@media (max-width: 480px)  { /* small mobile */ }
@media (hover: none)       { /* touch: disable hover effects */ }
```

### 8. No inline styles on the root element
All visual properties go in the `<style>` block. The root `<div>` may only carry class names.

### 9. CSS comment style
- Section markers: `/* ── Section name ── */`
- Inline hints only where non-obvious: `/* ← change this to adjust X */`
- No HTML comments except landmark tags: `<!-- Header -->`, `<!-- Cards -->`

---

## Kaltura Design System — tokens & patterns

Master these and use them by default. Deviate only when the user's request explicitly calls for something different.

### Typography

**Homepage editorial style** (Compass Academy / homepage components):
```css
/* Headline — large serif */
font-family: 'Cormorant Garamond', Georgia, serif;
font-size: clamp(34px, 4.2vw, 58px);
font-weight: 400;
line-height: 1.1;
letter-spacing: -0.01em;

/* Italic accent in headline — wrap in <em> */
font-style: italic;
color: #5a8a7a;  /* teal on light bg */
color: rgba(255,255,255,0.7);  /* on dark bg */

/* Body / UI text */
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

/* Eyebrow */
font-size: 10px; font-weight: 500; letter-spacing: 0.22em; text-transform: uppercase;

/* Description */
font-size: clamp(13px, 1.4vw, 15px); font-weight: 300; line-height: 1.72;
```

**Product UI style** (enterprise / app components — uses the KDS):
```css
font-family: 'Lato', sans-serif;
/* Headings: H1 32px / H2 24px / H3 20px / H4 16px / H5 14px */
/* Body: Large 16px / Small 14px */
/* Line heights: headings 1.25 / body 1.5 */
```

Load the right fonts for the style being used:
```html
<!-- Homepage editorial -->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400;1,600&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">

<!-- Product UI -->
<link href="https://fonts.googleapis.com/css2?family=Lato:wght@400;700&display=swap" rel="stylesheet">
```

---

### Color tokens

**Homepage backgrounds:**
| Name | Value | Usage |
|---|---|---|
| Warm light | `#f0ebe3` | Standard light section |
| Dark blue-grey | `#4a6375` | Dark section (carousel, hero) |
| Near-white | `#f5f5f5` | Subtle alternate |

**KDS primary palette:**
| Name | Value |
|---|---|
| Primary | `#006EFA` |
| Primary Darker | `#004CAD` |
| Primary Brighter | `#4798FF` |
| Danger | `#CA1C2D` |
| Warning | `#E86925` |
| Success | `#23803A` |
| Stream Blue | `#006EFA` |
| Screen Green | `#00A078` |

**KDS neutral tones (Light theme):**
| Token | Value | Usage |
|---|---|---|
| Tone 1 | `#333333` | Primary text |
| Tone 2 | `#707070` | Secondary text |
| Tone 3 | `#878787` | Tertiary text |
| Tone 4 | `#BDBDBD` | Disabled |
| Tone 5 | `#D9D9D9` | Borders |
| Tone 6 | `#EBEBEB` | Dividers |
| Tone 7 | `#F5F5F5` | Subtle backgrounds |
| Tone 8 | `#FFFFFF` | White |

**KDS neutral tones (Dark theme):**
| Token | Value |
|---|---|
| Tone 1 | `#FFFFFF` |
| Tone 2 | `#CCCCCC` |
| Tone 3 | `#999999` |
| Tone 4 | `#888888` |
| Tone 5 | `#525252` |
| Tone 6 | `#383838` |
| Tone 7 | `#212121` |
| Tone 8 | `#000000` |

**KDS surfaces:**
```css
/* Light */
--surface-bg:      #FFFFFF;
--surface-paper:   #F5F5F5;
--surface-elevated:#FFFFFF;

/* Dark */
--surface-bg:      #121212;
--surface-paper:   #242424;
--surface-elevated:#333333;
```

**Homepage text rules:**
- Light section body text: `#555`
- Light section eyebrow / accent: `#5a6a78`
- Dark section body: `rgba(255,255,255,0.68)`
- Dark section eyebrow: `rgba(255,255,255,0.6)`
- All link hover: `#4a6375`

---

### Spacing scale
Always use multiples of 4:
`4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 56 / 64 / 72 / 80px`

Inner content wrapper:
```css
max-width: 1280px;
margin: 0 auto;
padding: 0 clamp(20px, 5vw, 64px);
```

Section vertical padding:
- Standard: `64px 0 72px`
- Compact: `48px 0 56px`
- Dark hero: `56px 0 64px`

---

### Border radius (KDS "Roundness")
| Token | Value | Use on |
|---|---|---|
| Roundness 1 | `4px` | Buttons, inputs, small chips |
| Roundness 2 | `8px` | Cards, dropdowns, medium panels |
| Roundness 3 | `12px` | Large cards, modals, photo cards |

---

### Elevation / shadows (KDS)
```css
/* Level 1 — flat, no shadow */
box-shadow: none;

/* Level 2 — medium */
box-shadow: 0 0 0 1px rgba(0,0,0,0.2), 0 4px 30px -8px rgba(0,0,0,0.2);

/* Level 3 — high */
box-shadow: 0 0 0 1px rgba(0,0,0,0.2), 0 8px 60px -16px rgba(0,0,0,0.2);

/* Photo cards — resting */
box-shadow: 0 8px 28px rgba(0,0,0,0.32), 0 2px 8px rgba(0,0,0,0.2);

/* Photo cards — center/active */
box-shadow: 0 28px 72px rgba(0,0,0,0.58), 0 8px 24px rgba(0,0,0,0.32);
```

---

### KDS breakpoints
| Name | Value | Grid columns |
|---|---|---|
| XS | < 600px | 4 col |
| SM | 600px | 8 col |
| MD | 960px | 12 col |
| LG | 1280px | 12 col |
| XL | 1600px | 12 col |

---

### KDS component patterns (use when building UI-style components)

**Buttons:**
```css
/* Primary */
background: #006EFA; color: #fff; border-radius: 4px;
padding: 8px 16px; font-size: 14px; font-weight: 700;

/* Secondary */
background: transparent; border: 1px solid #006EFA; color: #006EFA;

/* Danger */
background: #CA1C2D; color: #fff;

/* Pill modifier */
border-radius: 100px;
```

**Inputs:**
```css
border: 1px solid #D9D9D9; border-radius: 4px;
padding: 8px 12px; font-size: 14px; color: #333333;
/* Focus */
border-color: #006EFA; outline: none;
/* Error */
border-color: #CA1C2D;
```

**Acknowledgement banners:**
```css
/* Success */  background: #E8F5E9; border-left: 4px solid #23803A;
/* Error */    background: #FDECEA; border-left: 4px solid #CA1C2D;
/* Warning */  background: #FFF3E0; border-left: 4px solid #E86925;
/* Info */     background: #E3F2FD; border-left: 4px solid #006EFA;
```

**Badges:**
```css
/* Live */     background: #CA1C2D; color: #fff; border-radius: 4px; padding: 2px 8px;
/* Duration */ background: rgba(0,0,0,0.58); color: #fff; border-radius: 20px; padding: 3px 9px;
```

**User avatar (circular):**
```css
border-radius: 50%; object-fit: cover;
/* Sizes: 24px / 32px / 40px / 48px / 64px / 96px */
```

**Tags / chips:**
```css
border-radius: 100px; border: 1px solid #D9D9D9;
padding: 4px 12px; font-size: 13px; color: #333333;
```

---

### Standard header block — use only when the request includes section-level text content
```html
<div class="[prefix]-header">
  <div>
    <div class="[prefix]-eyebrow">NN &mdash; Section Label</div>
    <h2 class="[prefix]-headline">Plain text <em>italic part</em></h2>
    <p class="[prefix]-desc">Supporting description.</p>
  </div>
  <a href="#" class="[prefix]-link">
    Link text
    <svg viewBox="0 0 16 16" fill="none"><path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
  </a>
</div>
```
```css
.[prefix]-header {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: end;
  gap: 24px;
  margin-bottom: 40px;
}
```

**Only include this block if the user's request mentions a title, headline, description, eyebrow, or header. If the request is purely visual (images, cards, media) with no mention of text content — skip the header entirely. Do not add it by default.**

---

### Photo card layer stack (z-index order)
Every photo card uses these stacked absolute layers:
1. `z-index: 0` — `<img>` background photo (`object-fit: cover`)
2. `z-index: 1` — gradient overlay div
3. `z-index: 2` — resting content (title, CTA arrow)
4. `z-index: 3` — hover panel (if needed)

Standard gradient overlay patterns:
```css
/* Top-left dark, bottom-right light */
background: linear-gradient(160deg, rgba(20,28,36,0.72) 0%, rgba(20,28,36,0.38) 50%, rgba(20,28,36,0.15) 100%);

/* Bottom-up (title at bottom) */
background: linear-gradient(to top, rgba(0,0,0,0.88) 0%, rgba(0,0,0,0.35) 45%, transparent 70%);
```

---

### Icon usage (KDS)
- Use `<svg>` inline, never `<img>` for icons
- 16px grid for compact UI, 24px grid for standard UI
- Always `fill="none"` with `stroke="currentColor"` so color inherits from CSS
- Stroke: `stroke-width="1.5"`, `stroke-linecap="round"`, `stroke-linejoin="round"`
- Arrow right (standard): `<path d="M3 8h10M9 4l4 4-4 4"/>`
- Chevron left: `<path d="M10 3L5 8l5 5"/>`
- Chevron right: `<path d="M6 3l5 5-5 5"/>`

---

### Accessibility — full A11Y Project checklist (non-negotiable)

Every component must pass all applicable items from https://www.a11yproject.com/checklist/

#### Content
- [ ] Use plain language in all text — avoid idioms and complex metaphors *(WCAG 3.1.5)*
- [ ] Every `<button>`, `<a>`, and `<label>` must have unique, descriptive text *(WCAG 1.3.1)*
- [ ] Body text is left-aligned (LTR) *(WCAG 1.4.8)*

#### Global code
- [ ] Write valid, well-formed HTML
- [ ] Never disable pinch-zoom: `<meta name="viewport">` must not contain `user-scalable=no` or `maximum-scale=1` *(WCAG 1.4.4)*
- [ ] Use semantic landmark elements: `<header>`, `<main>`, `<nav>`, `<section>`, `<footer>` *(WCAG 4.1.2)*
- [ ] Content reads logically in DOM order (visual order = source order) *(WCAG 2.4.3)*
- [ ] Never use `autofocus` *(WCAG 2.4.3)*
- [ ] Never use `title` attribute as a tooltip — use `aria-label` or visible text instead *(WCAG 4.1.2)*

#### Keyboard
- [ ] Every interactive element is reachable and operable by keyboard alone *(WCAG 2.1.1)*
- [ ] Visible focus indicator on every interactive element — never `outline: none` without a replacement *(WCAG 2.4.7)*
  ```css
  /* Standard KDS focus style */
  :focus-visible { outline: 2px solid #006EFA; outline-offset: 2px; }
  ```
- [ ] Tab order matches the visual reading order *(WCAG 1.3.2)*
- [ ] No invisible or off-screen elements receive focus *(WCAG 2.4.3)*

#### Images
- [ ] Every `<img>` has an `alt` attribute *(WCAG 1.1.1)*
- [ ] Decorative images use `alt=""` (empty string, not missing)
- [ ] If the image contains text, that text is reproduced in `alt`
- [ ] Complex images (charts, infographics) have a longer description nearby

#### Headings
- [ ] Headings are used to introduce sections — not for visual styling
- [ ] Only one `<h1>` per component/page *(WCAG 2.4.6)*
- [ ] Heading levels are sequential — never skip (e.g. h2 → h4) *(WCAG 2.4.6)*

#### Lists
- [ ] Visually listed content uses `<ul>` or `<ol>` + `<li>` — not bare `<div>` elements *(WCAG 1.3.1)*

#### Controls (links & buttons)
- [ ] Navigation destinations use `<a href="...">` — never `<div onclick>`
- [ ] Actions use `<button>` — never `<a>` without an `href`
- [ ] Links that open in a new tab include `target="_blank" rel="noopener noreferrer"` and visually indicate this *(G201)*
- [ ] Icon-only buttons have `aria-label`:
  ```html
  <button aria-label="Previous slide">
    <svg .../>
  </button>
  ```
- [ ] All controls have visible `:focus` / `:focus-visible` styles *(WCAG 2.4.7)*

#### Tables
- [ ] Only use `<table>` for tabular data — never for layout
- [ ] `<th>` elements have `scope="col"` or `scope="row"` *(WCAG 4.1.1)*
- [ ] Tables have a `<caption>` describing the content *(WCAG 2.4.6)*

#### Forms
- [ ] Every input has an associated `<label>` (via `for`/`id` or `aria-label`) *(WCAG 3.2.2)*
- [ ] Grouped inputs (radio, checkbox) use `<fieldset>` + `<legend>` *(WCAG 1.3.1)*
- [ ] Inputs that accept personal data use appropriate `autocomplete` values *(WCAG 1.3.5)*
- [ ] Error messages are displayed near the field and associated via `aria-describedby` *(WCAG 3.3.1)*
- [ ] Required fields are marked with `required` attribute — not color alone *(WCAG 1.4.1)*

#### Media
- [ ] Background video/audio does not autoplay with sound *(WCAG 1.4.2)*
- [ ] All media can be paused/stopped *(WCAG 2.1.1)*
- [ ] Hero/background video: add a visible pause button *(WCAG 2.2.2)*

#### Video
- [ ] Linked videos have captions *(WCAG 1.2.2)*
- [ ] No content flashes more than 3 times per second *(WCAG 2.3.1)*

#### Appearance
- [ ] Information is never conveyed by color alone — always pair with text, icon, or pattern *(WCAG 1.4.1)*
- [ ] Layout is still usable when text is scaled to 200% *(WCAG 1.4.4)*
- [ ] Component reflows correctly at 320px viewport width without horizontal scroll *(WCAG 1.4.10)*
- [ ] Instructions do not rely solely on visual cues ("click the red button", "the box on the right") *(WCAG 1.3.3)*

#### Animation
- [ ] Animations are subtle — nothing flashes excessively *(WCAG 2.3.1)*
- [ ] All transitions and animations respect `prefers-reduced-motion`:
  ```css
  @media (prefers-reduced-motion: reduce) {
    .kms-[prefix] * {
      animation-duration: 0.01ms !important;
      transition-duration: 0.01ms !important;
    }
  }
  ```

#### Color contrast (WCAG AA minimums)
| Content type | Minimum ratio |
|---|---|
| Normal body text (< 18px) | **4.5 : 1** |
| Large text (≥ 18px regular or ≥ 14px bold) | **3 : 1** |
| Icons and meaningful graphics | **3 : 1** |
| Input borders and UI components | **3 : 1** |
| Text over photos/gradients | **4.5 : 1** — use gradient overlays to ensure this |

Tested combinations that pass:
- `#fff` text on `#4a6375` background → ✅ passes
- `#111` text on `#f0ebe3` background → ✅ passes
- `#006EFA` on `#fff` → ✅ passes (4.5:1)
- `rgba(255,255,255,0.68)` on `#4a6375` → ⚠️ borderline — boost to `rgba(255,255,255,0.85)` for body text

#### Mobile and touch
- [ ] Component works in both portrait and landscape orientation *(WCAG 1.3.4)*
- [ ] No horizontal scrollbar on any viewport width *(WCAG 1.4.10)*
- [ ] Touch targets (buttons, links) are at minimum **44×44px** *(WCAG 2.5.5)*
- [ ] Interactive items have at least **8px spacing** between them *(WCAG 2.4.1)*

#### ARIA patterns for common component types
```html
<!-- Carousel / tabs -->
<div role="tablist" aria-label="Slide navigation">
  <button role="tab" aria-selected="true" aria-label="Slide 1 of 6"></button>
</div>

<!-- Image cards -->
<a href="..." aria-label="Seller Workflows — view playlist">

<!-- Decorative image -->
<img src="..." alt="" role="presentation">

<!-- Loading state -->
<div aria-live="polite" aria-busy="true">Loading...</div>

<!-- Expanded/collapsed panel -->
<button aria-expanded="false" aria-controls="panel-id">Toggle</button>
<div id="panel-id" hidden>...</div>
```

---

## Output

1. Write the complete file to the correct path
2. Report back: file name, prefix used, and a one-line summary of what it renders
