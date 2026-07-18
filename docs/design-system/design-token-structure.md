# Design Token Structure

> Source: [Portfolio for Developers Concept V.2.1](https://www.figma.com/design/cHv4Fzwn0xutD0dq5DUFgb/Portfolio-for-Developers-Concept-V.2.1--Community-)
>
> Reference pages: [_colors](https://www.figma.com/design/cHv4Fzwn0xutD0dq5DUFgb/Portfolio-for-Developers-Concept-V.2.1--Community-?node-id=68-901) · [_spacing](https://www.figma.com/design/cHv4Fzwn0xutD0dq5DUFgb/Portfolio-for-Developers-Concept-V.2.1--Community-?node-id=26498-1493) · [_typography](https://www.figma.com/design/cHv4Fzwn0xutD0dq5DUFgb/Portfolio-for-Developers-Concept-V.2.1--Community-?node-id=26498-1598) · [_radius](https://www.figma.com/design/cHv4Fzwn0xutD0dq5DUFgb/Portfolio-for-Developers-Concept-V.2.1--Community-?node-id=26501-1009)

## Overview

The Figma file uses a **layered token architecture** built around five variable collections. Color is the only category with a full **Primitive → Alias** indirection layer. Spacing, radius, and typography are organized as **standalone scale collections** that components reference directly.

The design philosophy separates concerns in three ways:

1. **Raw palettes stay isolated** in the `Color Scheme` collection so brand hues can be tuned without touching UI semantics.
2. **Meaningful UI roles** (theme surfaces, primary actions, status colors) live in the `Alias` collection and always point back to primitives.
3. **Layout and type scales** use numbered steps rather than pixel-named tokens, keeping spacing and typography consistent across the system.

The file documents a **dark-first portfolio theme**: theme aliases map to deep slate backgrounds (`slate/900`, `slate/950`) with orange primary accents and rose link colors. There is **no Light/Dark mode switching** in the Variables panel today — every collection exposes a single mode named `Mode 1`.

There is also **no dedicated component-token collection**. Components are expected to consume alias tokens (for color) or scale tokens (for spacing, radius, typography) directly.

---

## Collections

| Collection | Variables | Type | Purpose |
|---|---:|---|---|
| **Color Scheme** | 154 | COLOR | Raw color ramps — the single source of truth for hex/RGB values |
| **Alias** | 26 | COLOR (all aliases) | Semantic and theme-facing color roles that reference primitives |
| **Spacing scale** | 13 | FLOAT | Global spacing steps plus button-specific padding overrides |
| **Radius** | 5 | FLOAT | Border-radius scale used across surfaces and controls |
| **Typography** | 24 | STRING + FLOAT | Font family, weights, heading/body sizes, and paired line heights |

### Color Scheme

Holds every primitive color. Variables are grouped by palette under `primitive/{palette}/{step}`.

**Palettes (14 groups, 11 steps each: 50–950):**

| Group | Role in the system |
|---|---|
| `slate` | Appearance / neutral UI chrome (backgrounds, borders, text on dark surfaces) |
| `orange` | Primary brand accent |
| `teal`, `indigo`, `purple` | Secondary palette options |
| `rose` | Accent / link color |
| `grey` | Neutral structural color (documented separately as "neutral colors") |
| `red`, `green`, `yellow` | Semantic status palettes (error, success, warning) |

**Alpha variants** exist for `grey`, `red`, `green`, and `yellow` under `primitive/{palette} alpha/{step}`. These provide translucent overlays for status backgrounds and subtle fills without hard-coding opacity in components.

This collection has **no aliases** — every variable stores a literal color value.

### Alias

The consumption layer for color. **All 26 variables are aliases** — none store raw hex values. They translate UI intent into primitive references so a theme re-skin only requires updating alias targets (or swapping primitive values).

Four variable groups:

| Group | Count | Responsibility |
|---|---:|---|
| `theme` | 7 | Page chrome: backdrop, background, stroke, text, links |
| `primary` | 4 | Primary action surfaces and hover/inverted states |
| `semantic/error` | 5 | Error status colors including alpha overlay |
| `semantic/success` | 5 | Success status colors including alpha overlay |
| `semantic/warning` | 5 | Warning status colors including alpha overlay |

### Spacing scale

A **10-step numeric scale** (steps `0`–`10`) plus two component-scoped overrides:

- `button/left-right` — horizontal button padding
- `button/top-bottom` — vertical button padding

Steps map to fixed pixel values (see [Responsive Tokens](#responsive-tokens) — the scale itself is not breakpoint-aware).

### Radius

A **5-step numeric scale** (`0`–`4`) for corner rounding. The `_radius` documentation page maps steps to UI elements:

| Step | px | Documented usage |
|---:|---:|---|
| `0` | 0 | Sharp corners |
| `1` | 2 | Checkboxes |
| `2` | 4 | Icon boxes |
| `3` | 8 | Buttons, inputs, backdrop |
| `4` | 16 | Cards |

### Typography

Organized around **Fira Code** as the sole text family (`font-family/text`). Tokens split into parallel size and line-height pairs for headings (`h1`–`h6`) and body (`sm`, `md`, `lg`), plus five named font weights.

---

## Token Hierarchy

The system follows a **Primitive → Alias → Component** flow for color, and a **Scale → Component** flow for everything else.

```
Color Scheme (primitive/*)
        ↓  alias reference
Alias (theme/*, primary/*, semantic/*)
        ↓  bound in components
UI Components

Spacing scale (0–10, button/*)  ──→  Components
Radius (0–4)                    ──→  Components
Typography (font-*)             ──→  Components
```

### Color alias chains

Every alias resolves to exactly one primitive. There are no multi-hop alias chains and no cross-collection aliasing beyond `Alias → Color Scheme`.

**Theme tokens**

| Alias | Resolves to | UI role |
|---|---|---|
| `theme/theme-backdrop` | `primitive/slate/950` | Outermost page backdrop |
| `theme/theme-background` | `primitive/slate/900` | Primary content surface |
| `theme/theme-stroke` | `primitive/slate/700` | Borders and dividers |
| `theme/heading-foreground` | `primitive/slate/50` | Heading text |
| `theme/foreground` | `primitive/slate/400` | Body / secondary text |
| `theme/link-foreground` | `primitive/rose/300` | Default link color |
| `theme/link-hover-foreground` | `primitive/rose/200` | Link hover color |

**Primary tokens**

| Alias | Resolves to |
|---|---|
| `primary/background` | `primitive/orange/300` |
| `primary/hover` | `primitive/orange/200` |
| `primary/inverted` | `primitive/slate/950` |
| `primary/hover inverted` | `primitive/slate/950` |

**Semantic tokens** (same role pattern for error, success, warning)

| Role suffix | Typical primitive target |
|---|---|
| `background` | Status hue at step `500` |
| `hover` | Status hue at step `400` |
| `inverted` | `primitive/slate/950` |
| `hover-inverted` | `primitive/slate/950` |
| `alpha` | Matching `{hue} alpha/950` |

Example — error:

```
semantic/error/background  →  primitive/red/500
semantic/error/hover       →  primitive/red/400
semantic/error/alpha       →  primitive/red alpha/950
semantic/error/inverted    →  primitive/slate/950
```

### Non-color tokens

Spacing, radius, and typography **do not alias** to other collections. They are consumed directly by components at the scale step that matches the design spec.

---

## Naming Convention

Tokens use **slash-separated paths** that encode category, sub-group, and variant. The first segment indicates the token tier.

### Color

```
primitive/{palette}/{step}          →  primitive/slate/900
primitive/{palette} alpha/{step}    →  primitive/grey alpha/500
theme/{role}                        →  theme/foreground
theme/theme-{surface}               →  theme/theme-background
primary/{state}                     →  primary/hover
semantic/{intent}/{role}            →  semantic/success/background
```

**Grouping rules:**

- Primitives always start with `primitive/`.
- Alpha ramps append ` alpha` to the palette name (with a space, matching Figma group labels).
- Theme surface tokens prefix the role with `theme-` to distinguish surfaces (`theme-background`) from text roles (`foreground`).
- Semantic tokens use `{intent}` = `error` | `success` | `warning`, then a `{role}` describing interaction state.

### Spacing

```
{step}                    →  5        (scale index, not pixel value)
{component}/{axis}        →  button/left-right
```

Scale steps are **ordinal indices** (`0`–`10`), not pixel literals. Always resolve through the scale table rather than assuming step `4` means 4px.

### Radius

```
{step}                    →  3        (resolves to 8px)
```

Same index-based pattern as spacing.

### Typography

```
font-family/{usage}               →  font-family/text
font-size/{category}/{variant}    →  font-size/heading/h1
line-height/{category}/{variant}  →  line-height/body/md
font-weight/{name}                →  font-weight/medium
```

Heading and body sizes always pair with a matching `line-height/{category}/{variant}` token at the same variant key.

---

## Semantic Tokens

Semantic tokens exist to give **stable, intent-based names** to colors whose exact hue may change. Components and layouts should bind to these rather than picking a shade from a palette.

### Theme semantics

Describe the overall page environment — where content sits, how it is separated, and how text hierarchy reads on dark surfaces. Use these for page shells, sections, cards on the default background, and global text styles.

### Primary semantics

Describe the main call-to-action color system (orange in the current theme). The `inverted` and `hover inverted` variants support buttons or badges rendered on top of primary-filled surfaces.

### Status semantics

Each status intent (`error`, `success`, `warning`) exposes a consistent five-role API:

| Role | When to use |
|---|---|
| `background` | Filled status badge, alert banner, toast |
| `hover` | Interactive status element hover |
| `inverted` | Text/icon on a saturated status background |
| `hover-inverted` | Hover state for inverted status content |
| `alpha` | Subtle tinted overlay or soft status wash |

When implementing a status component, bind all five roles from the same intent group — do not mix error background with success hover.

---

## Primitive Tokens

Primitive color tokens in `Color Scheme` are **raw design values**. They should not be referenced directly by UI components in production code or in Figma component variants, except during foundational palette work.

**Do reference primitives when:**

- Building or extending the alias layer
- Creating new semantic groups
- Documenting the color ramp on the `_colors` page

**Do not reference primitives when:**

- Styling a button, card, nav item, or any shipped component
- Setting text color on a page (use `theme/foreground` or `theme/heading-foreground`)
- Expressing success/error/warning (use `semantic/*`)

### Primitive palette inventory

| Category | Palettes | Steps | Notes |
|---|---|---|---|
| Brand / appearance | slate, orange, teal, indigo, purple, rose | 50–950 | Main + secondary brand colors |
| Neutral | grey (+ grey alpha) | 50–950 | Structural neutrals |
| Status | red, green, yellow (+ alpha variants) | 50–950 | Feeds semantic aliases |

Non-color primitives (spacing indices, radius indices, font sizes) **are** intended for direct component use because no alias layer exists for them.

---

## Responsive Tokens

**No responsive variable modes or breakpoint-scoped collections exist** in this file. All collections operate under a single `Mode 1`.

Spacing and typography scales are **fixed pixel values**, not fluid or viewport-relative tokens. Responsive behavior (if needed in code) must be handled at the component or layout layer — for example, choosing `font-size/heading/h2` on tablet and `font-size/heading/h1` on desktop — rather than through Figma variable mode switching.

### Spacing scale reference

| Step | Value | Step | Value |
|---:|---:|---:|---:|
| `0` | 0px | `6` | 24px |
| `1` | 2px | `7` | 32px |
| `2` | 4px | `8` | 40px |
| `3` | 8px | `9` | 48px |
| `4` | 12px | `10` | 64px |
| `5` | 16px | | |

Button overrides: `button/left-right` = 12px, `button/top-bottom` = 10px.

### Typography scale reference

| Variant | Font size | Line height |
|---|---:|---:|
| `heading/h1` | 60 | 66 |
| `heading/h2` | 48 | 57.6 |
| `heading/h3` | 36 | 46.8 |
| `heading/h4` | 30 | 42 |
| `heading/h5` | 24 | 33.6 |
| `heading/h6` | 20 | 30 |
| `body/sm` | 14 | 19.6 |
| `body/md` | 16 | 24 |
| `body/lg` | 18 | 27 |

Font family: **Fira Code**. Weights: `light`, `regular`, `medium`, `bold`, `retina`.

---

## Theme Modes

| Collection | Modes | Default |
|---|---|---|
| Color Scheme | `Mode 1` | `Mode 1` |
| Alias | `Mode 1` | `Mode 1` |
| Spacing scale | `Mode 1` | `Mode 1` |
| Radius | `Mode 1` | `Mode 1` |
| Typography | `Mode 1` | `Mode 1` |

**Light/Dark modes are not configured.** The alias layer hardcodes a dark theme mapping (slate backgrounds, light foreground text). Adding light mode would require:

1. Adding a `Light` (and/or renaming `Mode 1` to `Dark`) mode on both `Color Scheme` and `Alias`.
2. Re-mapping every alias variable per mode while keeping token names stable.
3. Setting explicit variable modes on frames/components in Figma, or toggling modes in code via CSS class / `data-theme`.

Until modes are added, treat the current alias values as the canonical theme.

---

## Best Practices

### For developers implementing this design

1. **Consume alias tokens for all color decisions.** Map `theme/background` → CSS custom property → Tailwind theme extension. Never hardcode `#0f172a` when `theme/theme-background` already expresses the intent.

2. **Preserve the alias chain in code.** Mirror Figma's two-tier color structure:
   ```css
   /* Primitives (generated once from Figma) */
   --primitive-slate-900: ...;

   /* Semantics (what components use) */
   --theme-background: var(--primitive-slate-900);
   ```

3. **Use scale indices for spacing and radius, not raw pixels in component code.** Prefer `spacing.5` (16px) over `16px` so values stay aligned if the scale shifts.

4. **Pair typography tokens.** Always bind `font-size/heading/h3` with `line-height/heading/h3` and `font-family/text` together.

5. **Respect semantic role completeness.** Status UI should use the full `{background, hover, inverted, hover-inverted, alpha}` set from one intent group.

6. **Do not invent component-level color tokens** unless a component needs a role that cannot be expressed by existing alias groups. Extend the `Alias` collection first, pointing new entries at primitives.

7. **Avoid hardcoded colors, spacing, or typography** in components. The Figma `_colors`, `_spacing`, `_typography`, and `_radius` pages are the reference for allowed values.

8. **Keep implementation aligned with the Figma variable hierarchy.** If a Figma component binds to `primary/background`, the React/CSS implementation should reference the same semantic name — not `orange-300`.

### Mapping to this repo

The project currently uses minimal placeholder tokens in `src/app/globals.css`. When implementing the portfolio, replace those placeholders with the alias and scale structure documented above, using **Fira Code** as the mono/primary typeface to match Figma.

### When extending the system

- **New brand color?** Add primitives to `Color Scheme`, then wire aliases.
- **New UI role (e.g. `muted-foreground`)?** Add to `Alias` under `theme/`, pointing at an existing primitive step.
- **New spacing need?** Prefer an existing step; add a new index only if the 0–10 scale cannot cover it.
- **Light mode?** Add modes to `Alias` first — components should not need renaming.
