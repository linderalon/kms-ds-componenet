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
All visual properties go in the `<style>` block. The root `<div>` may only carry class names. (The optional theme-sync script in rule 14 may set `--kms-*` custom properties on the root at runtime; that is the only exception.)

### 9. CSS comment style
- Section markers: `/* ── Section name ── */`
- Inline hints only where non-obvious: `/* ← change this to adjust X */`
- No HTML comments except landmark tags: `<!-- Header -->`, `<!-- Cards -->`

### 10. Never hard-code a font
- No `Lato`, Inter, Cormorant, Google Fonts `<link>`, `@import` or `@font-face`. No named font in any `font-family:`.
- The root uses `font-family: inherit;` so the component picks up the KMS theme font set on `<body>`.
- Reset KMS's legacy Lato rule inside the component (always include, right after the box-sizing reset):
  ```css
  .kms-[prefix] :is(h1,h2,h3,h4,h5,h6,button,input,select,textarea) { font-family: inherit; }
  ```

### 11. Never use the `font:` shorthand
`inherit` (or a variable holding it) is invalid inside `font:`, and the browser drops the whole declaration. Always write `font-size`, `font-weight` and `line-height` as separate properties.

### 12. Typography and text colors come from `--kms-*` variables
Define the `--kms-*` tokens on the component root (defaults in "Typography — inherit from KMS" below) and use them only through the fixed role classes:

| Role class | Use for | Tokens |
|---|---|---|
| `[prefix]-title` | Section title (same as native "Recently Added") | h3 |
| `[prefix]-description` | Section / card description | body (or body2 for small text) |
| `[prefix]-card-title` | Card title | h5 |
| `[prefix]-btn` | Primary button | btn + primary + radius |
| `[prefix]-link` | Underlined text link, like "See All" | btn |

- Section titles use the **h3** role, never a larger custom size. A hero title is the only place the **h1** tokens are used.
- Font weights come **only** from the `--kms-*-weight` variables. Never write `500`, `600` or other literal weights.
- Body text uses `--kms-text`, secondary text uses `--kms-text-muted`. Brand colors are for surfaces, accents and decoration, not for running text (except on a dark section, where text is white).

### 13. Use the DS container
The inner wrapper snaps to the native KMS section widths (see "Layout — DS container" below). Never use `max-width` + `clamp()` padding. Full-bleed backgrounds go on the outer `.kms-[prefix]` element; content sits in `.[prefix]-inner`.

### 14. Optional theme sync
You may add the small inline `<script>` from the starter template. It reads the live KMS theme and copies it onto the `--kms-*` variables. It must do nothing when `GLOBAL_KMS` is missing, and the component must look right without it, because KMS may strip scripts.

---

## Kaltura Design System — tokens & patterns

Master these and use them by default. Deviate only when the user's request explicitly calls for something different.

### Typography — inherit from KMS

No fonts are loaded. The font comes from the KMS theme on `<body>`; sizes, weights, line heights and text colors come from these tokens on the root (defaults = current KMS theme, verified on KMS 5.192):

```css
.kms-[prefix] {
  --kms-h1-size: 3rem;        --kms-h1-weight: 700;    --kms-h1-lh: 1.0417;  /* hero title */
  --kms-h3-size: 1.5rem;      --kms-h3-weight: 700;    --kms-h3-lh: 1.084;   /* section title ("Recently Added") */
  --kms-h5-size: 1.15rem;     --kms-h5-weight: 700;    --kms-h5-lh: 1.11;    /* card title */
  --kms-body-size: 1rem;      --kms-body-weight: 400;  --kms-body-lh: 1.3125; /* description */
  --kms-body2-size: 0.875rem; --kms-body2-weight: 400; --kms-body2-lh: 1.286; /* small text, chips, meta */
  --kms-btn-size: 0.875rem;   --kms-btn-weight: 700;                          /* buttons, "See All" links */
  --kms-text: #333333;        --kms-text-muted: #707070;
  --kms-primary: #242424;     --kms-primary-dark: #0a0a0a; --kms-on-primary: #ffffff;
  --kms-radius: 4px;

  font-family: inherit;
  font-size: var(--kms-body-size);
  font-weight: var(--kms-body-weight);
  line-height: var(--kms-body-lh);
  color: var(--kms-text);
}
.kms-[prefix] :is(h1,h2,h3,h4,h5,h6,button,input,select,textarea) { font-family: inherit; }

/* ── Type roles ── */
.kms-[prefix] .[prefix]-title {
  font-size: var(--kms-h3-size);
  font-weight: var(--kms-h3-weight);
  line-height: var(--kms-h3-lh);
  color: var(--kms-text);
}
.kms-[prefix] .[prefix]-description {
  font-size: var(--kms-body-size);
  font-weight: var(--kms-body-weight);
  line-height: var(--kms-body-lh);
  color: var(--kms-text-muted);
}
.kms-[prefix] .[prefix]-card-title {
  font-size: var(--kms-h5-size);
  font-weight: var(--kms-h5-weight);
  line-height: var(--kms-h5-lh);
}
.kms-[prefix] .[prefix]-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-height: 40px;
  padding: 0 16px;
  border: 0;
  border-radius: var(--kms-radius);
  background: var(--kms-primary);
  color: var(--kms-on-primary);
  font-size: var(--kms-btn-size);
  font-weight: var(--kms-btn-weight);
  text-decoration: none;
  cursor: pointer;
  transition: background-color .2s ease;
}
.kms-[prefix] .[prefix]-btn:hover { background: var(--kms-primary-dark); }
.kms-[prefix] .[prefix]-btn:focus-visible { outline: 2px solid #006EFA; outline-offset: 2px; }
.kms-[prefix] .[prefix]-link {
  font-size: var(--kms-btn-size);
  font-weight: var(--kms-btn-weight);
  color: var(--kms-text);
  text-decoration: underline;
  text-underline-offset: 3px;
}
.kms-[prefix] .[prefix]-link:focus-visible { outline: 2px solid #006EFA; outline-offset: 2px; }
```

For small text (chips, eyebrows, meta lines) use the `--kms-body2-*` tokens. For a hero title, give `[prefix]-title` the `--kms-h1-*` tokens instead of h3. Responsive size changes scale from the token (e.g. `calc(var(--kms-h3-size) * 0.9)`), never a fixed px value.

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
- Light section body text: `var(--kms-text)`; secondary text: `var(--kms-text-muted)`
- Dark section body: `rgba(255,255,255,0.85)`
- Dark section eyebrow / secondary: `rgba(255,255,255,0.7)`
- The palettes above are for surfaces, accents and decoration; text colors on light sections always come from the `--kms-*` tokens.

---

### Spacing scale
Always use multiples of 4:
`4 / 8 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 56 / 64 / 72 / 80px`

### Layout — DS container
The inner wrapper snaps to the same fixed widths as native KMS sections, so edges line up. Never use `clamp()` side padding or a `max-width: 1280px` wrapper:
```css
.kms-[prefix] .[prefix]-inner { margin: 0 1rem; }                                                  /* XS: 16px sides */
@media (min-width: 600px)  { .kms-[prefix] .[prefix]-inner { margin: 0 1.5rem; } }               /* SM: 24px sides */
@media (min-width: 960px)  { .kms-[prefix] .[prefix]-inner { width: 960px; margin: 0 auto; } }   /* MD */
@media (min-width: 1280px) { .kms-[prefix] .[prefix]-inner { width: 1200px; } }                  /* LG */
@media (min-width: 1600px) { .kms-[prefix] .[prefix]-inner { width: 1320px; } }                  /* XL */
```
- Full-bleed backgrounds go on the outer `.kms-[prefix]`; content sits in `.[prefix]-inner`.
- These `min-width` container rules sit next to the required `max-width` layout breakpoints (rule 7) and do not replace them.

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
| Name | Value | Grid columns | Inner wrapper width |
|---|---|---|---|
| XS | < 600px | 4 col | fluid, 16px side margins |
| SM | 600px | 8 col | fluid, 24px side margins |
| MD | 960px | 12 col | 960px, centred |
| LG | 1280px | 12 col | 1200px, centred |
| XL | 1600px | 12 col | 1320px, centred |

---

### KDS component patterns (use when building UI-style components)

**Buttons:** the primary button is the `[prefix]-btn` role class (see "Typography — inherit from KMS"). Variants keep its size, weight and radius tokens and change only colors:
```css
/* Secondary */
background: transparent; border: 1px solid var(--kms-primary); color: var(--kms-primary);

/* Danger */
background: #CA1C2D; color: #fff;

/* Pill modifier */
border-radius: 100px;
```

**Inputs:**
```css
border: 1px solid #D9D9D9; border-radius: 4px;
padding: 8px 12px; font-size: var(--kms-body2-size); color: var(--kms-text);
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
padding: 4px 12px; font-size: var(--kms-body2-size); font-weight: var(--kms-body2-weight); color: var(--kms-text);
```

---

### Standard header block — use only when the request includes section-level text content
```html
<header class="[prefix]-header">
  <div>
    <h2 class="[prefix]-title" id="[prefix]-title">Section title</h2>
    <p class="[prefix]-description">Supporting description.</p>
  </div>
  <a href="#" class="[prefix]-link">See all [items]</a>
</header>
```
```css
.kms-[prefix] .[prefix]-header {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: end;
  gap: 24px;
  margin-bottom: 24px;
}
.kms-[prefix] .[prefix]-header .[prefix]-description { margin-top: 8px; }
```
Use `[prefix]-btn` instead of `[prefix]-link` when the action should look like a button. Drop the description when the request gives only a title.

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

## KMS typography and layout — why these rules exist

Verified on a live KMS 5.192 template page. Keep these rules when editing this skill.

- **KMS classes can't be reused.** Names like `MuiTypography-h3` or `kaltura-ds-button_*` have no CSS attached. The real styles sit on hashed classes (`kltr-host-xxxx`) that change with every KMS build, and KMS exposes no CSS variables for typography. So components carry their own `--kms-*` tokens, with defaults copied from the current theme.
- **The theme font lives on `<body>`.** HTML-only components render in the normal page DOM (no shadow DOM, no iframe), so `font-family: inherit` picks it up. A hard-coded font would break the match as soon as a customer changes their theme.
- **A legacy stylesheet forces Lato.** KMS still loads `body h1..h6, body button, body input, body select, body textarea { font-family: "Lato" }`. Native DS components override it; custom HTML doesn't. Without the `:is(h1…textarea) { font-family: inherit; }` reset, headings and buttons fall back to Lato.
- **`font:` shorthand + `inherit` fails silently.** `inherit` isn't allowed as part of the shorthand, so the browser drops the whole declaration and the element keeps the legacy font and size.
- **The full theme is readable at runtime** from `window.GLOBAL_KMS.helpers.themes[light|dark]` (typography, palette, shape). The optional theme-sync script uses it so a customized theme carries through; the static defaults keep things right when scripts are stripped.
- **Native sections snap to fixed widths**, not a fluid max-width: 16px side margins below 600px, 24px from 600px, then 960px (≥960px), 1200px (≥1280px) and 1320px (≥1600px), centered. The DS container rules copy this so edges line up.

---

## Starter template

Start every component from this skeleton, then design inside it. Replace `[prefix]` everywhere.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>[Component name]</title>
<style>
/* [Configuration guide box — rule 5] */

/* ── Reset ── */
.kms-[prefix] *, .kms-[prefix] *::before, .kms-[prefix] *::after {
  box-sizing: border-box; margin: 0; padding: 0;
}
.kms-[prefix] :is(h1,h2,h3,h4,h5,h6,button,input,select,textarea) { font-family: inherit; }

/* ── Tokens ── */
.kms-[prefix] {
  /* [the --kms-* tokens from "Typography — inherit from KMS"] */
  /* [component tokens: --[prefix]-page, --[prefix]-card, …] */

  display: block;
  width: 100%;
  font-family: inherit;
  font-size: var(--kms-body-size);
  font-weight: var(--kms-body-weight);
  line-height: var(--kms-body-lh);
  color: var(--kms-text);
  padding: 64px 0 72px;
  overflow-x: clip;
}

/* ── Inner wrapper: DS container ── */
.kms-[prefix] .[prefix]-inner { margin: 0 1rem; }
@media (min-width: 600px)  { .kms-[prefix] .[prefix]-inner { margin: 0 1.5rem; } }
@media (min-width: 960px)  { .kms-[prefix] .[prefix]-inner { width: 960px; margin: 0 auto; } }
@media (min-width: 1280px) { .kms-[prefix] .[prefix]-inner { width: 1200px; } }
@media (min-width: 1600px) { .kms-[prefix] .[prefix]-inner { width: 1320px; } }

/* ── Type roles ── */
/* [[prefix]-title, -description, -card-title, -btn, -link from "Typography — inherit from KMS"] */

/* ── [Component sections] ── */

@media (max-width: 960px)  { }
@media (max-width: 600px)  { }
@media (max-width: 480px)  { }
@media (hover: none)       { }
@media (prefers-reduced-motion: reduce) {
  .kms-[prefix] * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
</style>
</head>
<body>

<div class="kms-ds-homepage-component kms-[prefix]">
  <section class="[prefix]-inner" aria-labelledby="[prefix]-title">

    <!-- Header -->
    <header class="[prefix]-header">
      <h2 class="[prefix]-title" id="[prefix]-title">Section title</h2>
    </header>

    <!-- [Content] -->

  </section>
</div>

<script>
/* Optional theme sync: copies the live KMS theme onto the --kms-* tokens. Safe to remove. */
(function () {
  try {
    var h = window.GLOBAL_KMS && window.GLOBAL_KMS.helpers;
    var themes = h && h.themes;
    if (!themes) return;
    var t = themes[h.browserTheme] || themes.light;
    if (!t) return;
    var ty = t.typography || {}, p = t.palette || {}, s = t.shape || {};
    var px = function (v) { return typeof v === 'number' ? v + 'px' : v; };
    var roles = [['h1', ty.heading1], ['h3', ty.heading3], ['h5', ty.heading5],
                 ['body', ty.body1], ['body2', ty.body2], ['btn', ty.buttonLabel1]];
    document.querySelectorAll('.kms-[prefix]').forEach(function (el) {
      var set = function (k, v) { if (v !== undefined && v !== null && v !== '') el.style.setProperty(k, String(v)); };
      roles.forEach(function (r) {
        if (!r[1]) return;
        set('--kms-' + r[0] + '-size', px(r[1].fontSize));
        set('--kms-' + r[0] + '-weight', r[1].fontWeight);
        if (r[0] !== 'btn') set('--kms-' + r[0] + '-lh', r[1].lineHeight);
      });
      set('--kms-text', p.tone1);
      set('--kms-text-muted', p.tone2);
      if (p.primary) {
        set('--kms-primary', p.primary.main);
        set('--kms-primary-dark', p.primary.dark);
        set('--kms-on-primary', p.primary.contrastText);
      }
      set('--kms-radius', px(s.roundness1));
    });
  } catch (e) { /* keep the static defaults */ }
})();
</script>

</body>
</html>
```

---

## Self-check before returning a component

1. Search the output and fix every hit:
   - `Lato`, or any `font-family:` with a named font (only `inherit` is allowed)
   - `@import`, `@font-face`, `fonts.googleapis`
   - the `font:` shorthand
   - `max-width: 1280px`, or `clamp(` padding on the inner wrapper
   - `font-weight: 500` / `600` or any literal weight (weights come only from `--kms-*-weight`)
2. Confirm the Lato reset rule (rule 10) and the five DS container rules (rule 13) are present.
3. Confirm the section title uses `[prefix]-title` with the h3 tokens.
4. If you can open the page in a browser on a KMS page, compare the component's title with the native "Recently Added" title: computed font-family, size and weight should be identical, and the inner wrapper's left and right edges should match the native section's.

---

## Output

1. Write the complete file to the correct path
2. Run the self-check above and fix anything it finds
3. Report back: file name, prefix used, a one-line summary of what it renders, and whether the browser comparison (self-check step 4) was done
