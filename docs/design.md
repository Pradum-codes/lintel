# lintel — Design System

> **Built to build together.**

lintel is a cloud-based, real-time collaborative coding platform. One workspace for writing, running, sharing and storing code, whether the room is a classroom, an interview, a team session or solo practice.

This document is the single source of truth for lintel's visual language. Values marked *(proposed)* are derived to complete the system and can be adjusted; everything else is fixed brand specification.

---

## 1. Product Context

**Problem.** Existing coding environments are fragmented. People juggle separate tools for editing, screen sharing, communication, execution and storage. Role control is rigid: it is hard to grant or revoke edit access on the fly or adapt the environment to the situation.

**Solution.** A unified, installation-free workspace with:

- Real-time collaborative editing in shared rooms
- Secure compile and execute
- Cloud persistence of projects
- Configurable workspace modes with dynamic role-based access control

**Primary users.** Educators, students, interviewers, candidates, developers.

**Design implication.** The interface must stay out of the way. Code and people are the content; the UI is architecture around them: structural, quiet, dependable.

---

## 2. Brand Foundations

| Property | Specification |
|---|---|
| Design philosophy | Architectural minimalism |
| Brand personality | Calm, technical, reliable |
| Primary color | Forest green |
| Typography | Inter |
| Code typography | JetBrains Mono |
| Border radius | 6–8px |
| Spacing system | 4px base grid |
| Icon library | Lucide |
| Shadows | Minimal or none |
| Gradients | None |
| Wordmark | Lowercase: **lintel** |
| Tagline | Built to build together. |

**Name.** A lintel is the horizontal beam that spans an opening and carries the load above it. It is quiet, structural and essential, which is the brand's model: support that lets others build.

**Principles**

1. **Structure over decoration.** Hierarchy comes from spacing, weight and borders, never effects.
2. **Calm by default.** Low contrast between surfaces, high contrast for content. Color is rare, so it means something.
3. **Technical, not cold.** Precise typography and generous space keep the product approachable.
4. **Reliable.** Predictable patterns, consistent states, no surprises mid-session.

---

## 3. Color

### 3.1 Palette

| Name | Role | Hex |
|---|---|---|
| **Forest** | Primary brand | `#263D35` |
| **Sage** | Accent | `#8FA89A` |
| **Charcoal** | Dark background | `#191D1B` |
| **Stone** | Borders & surfaces | `#E1E5DF` |
| **Chalk** | Light background | `#F4F5F1` |

### 3.2 Distribution: 70 / 20 / 10

| Share | Layer | Colors | Used for |
|---|---|---|---|
| **70%** | Neutral surfaces | Chalk, Stone (light) · Charcoal (dark) | Backgrounds, panels, editor chrome, borders, dividers |
| **20%** | Brand | Forest | Primary buttons, active navigation, headings emphasis, wordmark, key links |
| **10%** | Accent | Sage | Highlights, focus rings, selection, presence indicators, secondary emphasis |

Rule of thumb: if a screen looks green at a glance, there is too much Forest or Sage.

### 3.3 Theme mapping

**Light theme**

| Token | Value | Notes |
|---|---|---|
| `bg` | Chalk `#F4F5F1` | App background |
| `surface` | `#FFFFFF` *(proposed)* or Chalk | Cards, modals, popovers |
| `surface-muted` | Stone `#E1E5DF` | Sidebars, inset panels, hover fills |
| `border` | Stone `#E1E5DF` | All dividers and outlines |
| `text` | Charcoal `#191D1B` | Primary text |
| `text-muted` | `#5E6A64` *(proposed)* | Secondary text |
| `primary` | Forest `#263D35` | Primary actions |
| `primary-text` | Chalk `#F4F5F1` | Text on Forest |
| `accent` | Sage `#8FA89A` | Highlights, focus ring |

**Dark theme**

| Token | Value | Notes |
|---|---|---|
| `bg` | Charcoal `#191D1B` | App background |
| `surface` | `#212624` *(proposed)* | Cards, panels |
| `surface-muted` | `#2A302D` *(proposed)* | Hover fills, inset areas |
| `border` | `#323935` *(proposed)* | Dividers and outlines |
| `text` | Chalk `#F4F5F1` | Primary text |
| `text-muted` | `#9AA59F` *(proposed)* | Secondary text |
| `primary` | Sage `#8FA89A` | Primary actions need more luminance on dark; Forest alone is too low-contrast |
| `primary-text` | Charcoal `#191D1B` | Text on Sage |
| `accent` | Sage `#8FA89A` | Highlights, focus ring |

### 3.4 Accessibility

- Forest on Chalk and Chalk on Forest both pass WCAG AAA for body text.
- Sage on Charcoal passes AA for text.
- **Sage on Chalk does not pass AA for text.** Use Sage on light backgrounds only for non-text elements (borders, focus rings, indicators), never for small text.
- Never rely on color alone to convey state; pair with an icon or label (important for role and permission states).

### 3.5 Status colors *(proposed)*

The brand palette has no semantic colors. These are muted to sit within it and should be used sparingly.

| Status | Light | Dark |
|---|---|---|
| Success | `#2F6B4F` | `#6FB28F` |
| Warning | `#9A6B1F` | `#D1A25A` |
| Error | `#A33B3B` | `#D77A7A` |
| Info | Forest `#263D35` | Sage `#8FA89A` |

---

## 4. Typography

### 4.1 Typefaces

| Use | Typeface | Applies to |
|---|---|---|
| **Primary** | **Inter** | Headings, navigation, buttons, and general interface |
| **Monospace** | **JetBrains Mono** | Code editor, terminal, technical information, room IDs |

```css
--font-sans: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
--font-mono: "JetBrains Mono", ui-monospace, "SF Mono", Menlo, Consolas, monospace;
```

Enable `font-feature-settings: "cv11", "ss01"` for Inter if a single-storey *a* suits the tone; optional. Keep JetBrains Mono ligatures **configurable** in the editor (default on, user can disable).

### 4.2 Type scale *(proposed)*

Based on the 4px grid.

| Style | Font | Size / Line height | Weight | Tracking |
|---|---|---|---|---|
| Display | Inter | 36 / 44 | 600 | -0.02em |
| H1 | Inter | 28 / 36 | 600 | -0.015em |
| H2 | Inter | 22 / 28 | 600 | -0.01em |
| H3 | Inter | 18 / 24 | 600 | 0 |
| Body | Inter | 14 / 20 | 400 | 0 |
| Body large | Inter | 16 / 24 | 400 | 0 |
| Label / Button | Inter | 13–14 / 20 | 500 | 0 |
| Caption | Inter | 12 / 16 | 400 | 0.01em |
| Code (editor) | JetBrains Mono | 14 / 22 | 400 | 0 |
| Code (inline / terminal) | JetBrains Mono | 13 / 20 | 400 | 0 |
| Room ID | JetBrains Mono | 13 / 20 | 500 | 0.02em |

### 4.3 Usage rules

- Sentence case everywhere (headings, buttons, menus), except the wordmark, which is always lowercase **lintel**.
- Anything a user might copy, type or read aloud (room IDs, join codes, file paths, error codes, run output) uses JetBrains Mono.
- Limit to three weights: 400, 500, 600.

---

## 5. Layout, Spacing & Shape

### 5.1 Spacing: 4px base grid

| Token | Value | Typical use |
|---|---|---|
| `space-1` | 4px | Icon-to-label gap |
| `space-2` | 8px | Tight padding, inline gaps |
| `space-3` | 12px | Control padding |
| `space-4` | 16px | Default component padding |
| `space-5` | 20px | Section gaps inside cards |
| `space-6` | 24px | Card padding |
| `space-8` | 32px | Between groups |
| `space-12` | 48px | Between sections |
| `space-16` | 64px | Page-level rhythm |

### 5.2 Border radius: 6–8px

| Token | Value | Use |
|---|---|---|
| `radius-sm` | 6px | Buttons, inputs, badges, menu items |
| `radius-md` | 8px | Cards, modals, popovers, panels |

Avoid pill shapes and fully rounded corners other than avatars and presence dots.

### 5.3 Borders, elevation, gradients

- **Borders carry structure.** Default `1px solid var(--border)`.
- **Shadows: minimal or none.** If elevation is needed (menus, modals), use a single faint shadow, e.g. `0 1px 2px rgba(25, 29, 27, 0.06)`, or a border alone. No layered or colored shadows.
- **Gradients: none.** Flat fills only.
- **Overlays.** Modal scrim: Charcoal at 40–50% opacity.

---

## 6. Iconography

- **Library:** [Lucide](https://lucide.dev)
- **Sizes:** 16px (inline, dense UI), 20px (default), 24px (empty states, prominent actions)
- **Stroke:** 1.5px at 20px (Lucide default 2px is acceptable at 16px)
- **Color:** inherits text color; Forest or Sage only for active or emphasized states
- Icons accompany labels where meaning is not universal. Icon-only buttons require a tooltip and `aria-label`.

Suggested mapping: `users` (participants), `lock` / `lock-open` (edit access), `eye` (view-only), `play` (run), `terminal` (console), `save` (persist), `share-2` (invite), `copy` (copy room ID).

---

## 7. Components

### 7.1 Buttons

| Variant | Light | Dark |
|---|---|---|
| **Primary** | Forest fill, Chalk text | Sage fill, Charcoal text |
| **Secondary** | Transparent, Stone border, Charcoal text | Transparent, border token, Chalk text |
| **Ghost** | No border, hover fill Stone | No border, hover fill `surface-muted` |
| **Destructive** | Error text/border; filled only on confirm | Same |

- Height: 32px (compact), 36px (default), 40px (large)
- Radius: 6px · Padding: 12–16px horizontal · Label: Inter 500
- Focus: 2px Sage ring with 2px offset
- Disabled: 50% opacity, no pointer events

### 7.2 Inputs

- 36px height, 6px radius, 1px border, Chalk/white fill (light) or `surface` (dark)
- Focus: Sage border plus 2px Sage ring at low opacity
- Error: error-colored border with helper text in Inter 12px and an icon
- Technical inputs (room ID, join code) use JetBrains Mono

### 7.3 Cards & panels

- Fill: `surface`; 1px border; 8px radius; 24px padding; no shadow
- Panel dividers are 1px borders, never background-color blocks of strong contrast

### 7.4 Navigation

- Top bar 48px; sidebar 240px (collapsible to 56px icon rail)
- Active item: Forest text with a Stone (light) or `surface-muted` (dark) fill, plus a 2px Forest/Sage indicator on the leading edge
- Wordmark **lintel** at top-left, lowercase, Inter 600

### 7.5 Badges & chips

- 20–24px height, 6px radius, Inter 12px/500
- Neutral by default (Stone fill); Forest-tinted for brand states; Sage-tinted for accent states

---

## 8. Workspace UI Patterns

### 8.1 Workspace shell

```
┌─────────────────────────────────────────────────────────────┐
│ lintel   room: ab12-cd34 ⧉     mode • role      ▶ Run  Share │  Top bar (48px)
├────────┬───────────────────────────────────────┬────────────┤
│ Files  │  Editor (JetBrains Mono)              │ Participants│
│        │                                       │ & roles     │
│        ├───────────────────────────────────────┤            │
│        │  Terminal / Output                    │ Chat / Call │
└────────┴───────────────────────────────────────┴────────────┘
```

- Editor and terminal take visual priority; side panels stay in neutral surfaces.
- Panels are resizable; dividers are 1px borders with a 4px hit-area handle.

### 8.2 Editor & terminal

- Editor background: Chalk/white (light), Charcoal (dark). Terminal sits one step darker/lighter via `surface-muted`.
- Syntax theme should be derived from the palette: Forest and Sage for keywords and types, neutral grays for comments and punctuation. Keep it low-saturation, calm and legible. Reserve error and warning colors for diagnostics.
- Line numbers in `text-muted`; active line highlighted with Stone/`surface-muted`.

### 8.3 Collaboration & presence

- Collaborator cursors and selections need distinct, accessible colors. Derive a small muted set *(proposed)*: Sage `#8FA89A`, `#C9A66B`, `#8FA3C9`, `#C98F9E`, `#A68FC9`. Each cursor carries a name label in Inter 11–12px.
- Presence dot: 8px circle, Sage when active, `text-muted` when idle.

### 8.4 Roles & permissions

Permissions change dynamically, so state must be unmistakable without relying on color alone.

| State | Treatment |
|---|---|
| Can edit | `pencil` icon, Forest/Sage badge "Editor" |
| View only | `eye` icon, neutral badge "Viewer" |
| Host / Owner | `shield` icon, Forest filled badge |
| Permission granted | Brief inline toast plus participant row updates |
| Permission revoked | Editor becomes read-only immediately; a calm banner explains why |

Workspace modes (e.g. Classroom, Interview, Team, Solo) are shown as a neutral badge in the top bar. Modes change **capabilities and layout**, not the theme. The visual identity stays constant.

### 8.5 Room IDs

- Always JetBrains Mono, 500 weight, with a one-click copy button (`copy` icon, shows `check` for 1.5s on success).
- Format with consistent grouping (e.g. `ab12-cd34`) and a subtle Stone background chip.

---

## 9. Motion

- Principle: functional, fast, quiet.
- Duration: 120–180ms for hover and focus; 200–240ms for panels and modals
- Easing: `cubic-bezier(0.2, 0, 0, 1)`
- No bouncing, parallax or decorative animation. Respect `prefers-reduced-motion`.

---

## 10. Voice & Tone

- **Calm:** short, plain sentences. No exclamation marks in system messages.
- **Technical:** precise terms (run, compile, session, permission); never cute substitutes.
- **Reliable:** say what happened and what to do next.

| Instead of | Write |
|---|---|
| "Oops! Something went wrong 😬" | "Couldn't run your code. Check the output for details." |
| "You've been kicked out!" | "The host ended your edit access. You can still view this room." |
| "Awesome, you're in!" | "Joined room ab12-cd34." |

Tagline usage: **Built to build together.** appears on landing, onboarding and marketing surfaces. Do not put it inside the working interface.

---

## 11. Wordmark & Logo

- Wordmark: **lintel**, always lowercase, Inter 600 (custom letterspacing -0.01em)
- Primary color: Forest on light backgrounds; Chalk on dark or Forest backgrounds
- Clear space: at least the x-height of the wordmark on all sides
- Minimum size: 64px wide on screen
- Do not capitalize, outline, add gradients, shadows or effects, or recolor outside Forest / Chalk / Charcoal

---

## 12. Design Tokens

### 12.1 CSS variables

```css
:root {
  /* Brand */
  --forest:   #263D35;
  --sage:     #8FA89A;
  --charcoal: #191D1B;
  --stone:    #E1E5DF;
  --chalk:    #F4F5F1;

  /* Semantic: light */
  --bg:            var(--chalk);
  --surface:       #FFFFFF;
  --surface-muted: var(--stone);
  --border:        var(--stone);
  --text:          var(--charcoal);
  --text-muted:    #5E6A64;
  --primary:       var(--forest);
  --primary-text:  var(--chalk);
  --accent:        var(--sage);
  --ring:          var(--sage);

  /* Status */
  --success: #2F6B4F;
  --warning: #9A6B1F;
  --error:   #A33B3B;

  /* Type */
  --font-sans: "Inter", system-ui, -apple-system, "Segoe UI", sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, "SF Mono", Menlo, Consolas, monospace;

  /* Shape & space */
  --radius-sm: 6px;
  --radius-md: 8px;
  --space: 4px; /* base unit; multiply */
}

[data-theme="dark"] {
  --bg:            var(--charcoal);
  --surface:       #212624;
  --surface-muted: #2A302D;
  --border:        #323935;
  --text:          var(--chalk);
  --text-muted:    #9AA59F;
  --primary:       var(--sage);
  --primary-text:  var(--charcoal);
  --accent:        var(--sage);

  --success: #6FB28F;
  --warning: #D1A25A;
  --error:   #D77A7A;
}
```

### 12.2 Tailwind (optional)

```js
// tailwind.config.js
export default {
  darkMode: ["class", '[data-theme="dark"]'],
  theme: {
    extend: {
      colors: {
        forest:   "#263D35",
        sage:     "#8FA89A",
        charcoal: "#191D1B",
        stone:    "#E1E5DF",
        chalk:    "#F4F5F1",
      },
      fontFamily: {
        sans: ["Inter", "system-ui", "sans-serif"],
        mono: ["JetBrains Mono", "ui-monospace", "monospace"],
      },
      borderRadius: { sm: "6px", md: "8px" },
      spacing: { 1: "4px", 2: "8px", 3: "12px", 4: "16px", 6: "24px", 8: "32px" },
      boxShadow: { none: "none", faint: "0 1px 2px rgba(25,29,27,0.06)" },
    },
  },
};
```

---

## 13. Do & Don't

**Do**

- Let neutral surfaces dominate (70%).
- Use Forest for the one primary action per view.
- Use JetBrains Mono for anything technical or copyable.
- Use borders instead of shadows to separate areas.
- Pair every state color with an icon or text label.

**Don't**

- Use gradients, glows, glassmorphism or heavy shadows.
- Use Sage as text on light backgrounds.
- Introduce new brand hues for decoration.
- Change the theme per workspace mode.
- Capitalize the wordmark.

---

## 14. Accessibility Checklist

- [ ] Body text contrast ≥ 4.5:1; large text and UI components ≥ 3:1
- [ ] Visible 2px focus ring on every interactive element
- [ ] Full keyboard navigation, including editor panels and permission controls
- [ ] Permission and presence states never conveyed by color alone
- [ ] Respect `prefers-reduced-motion` and `prefers-color-scheme`
- [ ] Minimum 32px hit target (40px on touch)
- [ ] Screen-reader announcements for permission changes (`aria-live="polite"`)

---

*lintel · Built to build together.*
