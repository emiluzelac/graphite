# Design Tokens — Graphite Theme

For integration into another app, start with [Using Graphite](../public/using-graphite.md).
This document is the detailed token and material reference.

Graphite's visual system in five choices:

| Aspect               | Choice                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------- |
| Accent/primary color | Monochrome (near-black in light, near-white in dark)                                         |
| Neutral scale        | **Custom OKLCH ramp, hue 295 ("Graphite")** — violet undertone, not a Tailwind preset        |
| Token naming         | Slot names follow shadcn's contract (`--background`, `--primary`, …); not shadcn/ui          |
| Token scope          | Colors + single `--radius` knob. No shadow/spacing/font tokens until a real need shows       |
| Material             | Frosted glass (`glass` / `glass-flat`) over an ambient backdrop; ink and accents stay opaque |

## Architecture

Graphite's components are [Headless UI](https://headlessui.com/) based — **not shadcn/ui
implementations**. Only the token _slot names_ and the wiring below follow shadcn's
v4 contract. The shadcn CLI distributes the source, while the semantic slots let
components use an existing compatible theme. Glass surfaces additionally require
the material tokens and utilities below. The default slot values are custom.

Three-layer wiring in `src/index.css` (the shadcn v4 pattern):

```css
:root {
  /* light values + --radius */
}
.dark {
  /* dark overrides */
}
@theme inline {
  --color-background: var(--background); /* … */
}
```

`@theme inline` maps Tailwind utilities (`bg-background`, `text-muted-foreground`, …) to
CSS variables rather than literal values, so toggling `.dark` re-themes everything.
**Reusable components contain zero `dark:` variants.** The showcase ThemeProvider
and pre-paint script manage `.dark`; `@custom-variant dark` remains available for
other application styling. The registry theme supplies CSS, not runtime theme
management.

A base layer sets sensible defaults:

```css
@layer base {
  * {
    @apply border-border outline-ring/50;
  }
  body {
    @apply min-h-svh bg-background text-foreground antialiased;
  }
}
```

## Glass material

Graphite's default surface treatment is frosted glass ("Frost"): alpha surface +
16px backdrop-blur + hairline border. It is defined once as two utilities in
`src/index.css`, driven by four tokens that flip with `.dark`:

| Token             | Light                          | Dark                  |
| ----------------- | ------------------------------ | --------------------- |
| `--glass-surface` | `oklch(1 0 0 / 0.55)`          | `oklch(1 0 0 / 0.08)` |
| `--glass-border`  | `oklch(0.21 0.016 295 / 0.1)`  | `oklch(1 0 0 / 0.12)` |
| `--glass-shadow`  | `oklch(0.21 0.016 295 / 0.08)` | `oklch(0 0 0 / 0.25)` |
| `--glass-blur`    | `16px`                         | (same)                |

- `glass` — floating surfaces (menus, popovers, dialogs, option lists): surface,
  hairline border, `backdrop-filter: blur(...) saturate(120%)`, soft shadow.
- `glass-flat` — inline controls (inputs, triggers, cards): surface + border only.

**State fills on glass use foreground-alpha**, never opaque `accent`/`secondary`
(opaque fills punch holes in translucent panels): focus/active `bg-foreground/10`,
hover `bg-foreground/5`. `--foreground` flips per mode, so this is white-alpha in
dark and ink-alpha in light.

The shadcn slots (`--popover`, `--card`, …) keep opaque values for contract
compatibility; glass components do not reference them. The optional `backdrop`
registry item provides the ambient gradient stage (`--backdrop-1/2/3`) the demos
sit on. Without `backdrop-filter` support, surfaces degrade to plain alpha film.

`glass`/`glass-flat` are custom utilities, so tailwind-merge does not resolve
conflicts against them — a border-width override like `border-0`/`border-2` on
a glass component loses to the utility's own `border`; override via the
`--glass-*` tokens or a wrapper class instead. `Backdrop` paints at `-z-10`
behind in-flow content and stays visible because the page canvas gets its
background from `body`; mounting it inside a wrapper that paints its own
opaque background will hide it.

**Layering rule: no opaque content panels on glass.** The material only reads when
the whole chain stays translucent (backdrop → glass surface → nested surface).
A surface rendered on top of glass is either itself `glass`/`glass-flat` (a
distinct nested surface) or a foreground-alpha wash — `bg-foreground/5` for
panels and hovers, `/10` for emphasis. `--border` and `--input` are translucent
hairlines (the same values as `--glass-border`) so dividers and rules read on
any surface. This does not prohibit deliberate solid control states: primary
and destructive buttons, selected tabs, and checked switch indicators retain
their semantic fills. Code blocks also keep an opaque `bg-card` because
syntax-highlighting contrast needs a stable background.

## Graphite ramp (internal reference)

All hue 295. Not exposed as utilities — these values fill the semantic slots below.

| Step | OKLCH             | Step | OKLCH             |
| ---- | ----------------- | ---- | ----------------- |
| 50   | `0.985 0.004 295` | 500  | `0.554 0.014 295` |
| 100  | `0.967 0.005 295` | 600  | `0.446 0.014 295` |
| 200  | `0.92 0.008 295`  | 700  | `0.37 0.016 295`  |
| 300  | `0.87 0.01 295`   | 800  | `0.269 0.014 295` |
| 400  | `0.708 0.014 295` | 900  | `0.21 0.016 295`  |
|      |                   | 950  | `0.141 0.012 295` |

## Token values

| Token                                        | Light                    | Dark                    |
| -------------------------------------------- | ------------------------ | ----------------------- |
| `--background`                               | 50                       | 950                     |
| `--foreground`                               | 900                      | 50                      |
| `--card` / `--popover`                       | `oklch(1 0 0)` (white)   | 900                     |
| `--card-foreground` / `--popover-foreground` | 900                      | 50                      |
| `--primary`                                  | 900                      | 50                      |
| `--primary-foreground`                       | 50                       | 900                     |
| `--secondary`                                | 200                      | 800                     |
| `--secondary-foreground`                     | 900                      | 50                      |
| `--muted`                                    | 100                      | 800                     |
| `--muted-foreground`                         | 500                      | 400                     |
| `--accent`                                   | `oklch(0.945 0.007 295)` | 800                     |
| `--accent-foreground`                        | 900                      | 50                      |
| `--destructive`                              | `oklch(0.577 0.215 27)`  | `oklch(0.704 0.191 22)` |
| `--destructive-foreground`                   | white                    | 950                     |
| `--border` / `--input`                       | ink `/ 0.1` hairline     | white `/ 0.12` hairline |
| `--ring`                                     | 400                      | 500                     |
| `--radius`                                   | `0.625rem`               | (same)                  |

Radius derivations in `@theme inline`: `--radius-sm: calc(var(--radius) - 4px)`,
`--radius-md: calc(var(--radius) - 2px)`, `--radius-lg: var(--radius)`,
`--radius-xl: calc(var(--radius) + 4px)`.

## Class mapping guide

| Old (hardcoded)                                                  | New (semantic)                                                    |
| ---------------------------------------------------------------- | ----------------------------------------------------------------- |
| `bg-white` (page) / `dark:bg-gray-950`                           | `bg-background`                                                   |
| `bg-white` (panels, menus, dialogs) / `dark:bg-gray-900`         | `glass` (floating), `glass-flat` (inline), or `bg-foreground/5` (nested wash) |
| `text-gray-900` / `dark:text-white`                              | `text-foreground`                                                 |
| `text-gray-500`, `text-gray-600`, `dark:text-white/50`           | `text-muted-foreground`                                           |
| `border-gray-200/300`, `border-black/5`, `dark:border-white/10`  | Explicit `border-border`; glass utilities supply their own border |
| `bg-sky-600` primary actions, checked switch/checkbox            | `bg-primary text-primary-foreground`; hover via `bg-primary/90`   |
| `bg-gray-900` secondary button                                   | `glass-flat text-foreground`, hover `bg-foreground/5`              |
| ghost hover `bg-gray-100`, menu/listbox `data-focus:bg-gray-100` | `data-hover:bg-foreground/5`, `data-focus:bg-foreground/10`        |
| selected checkmarks `text-sky-600`                               | `text-primary`                                                    |
| `data-invalid:` red-500                                          | `data-invalid:border-destructive` etc.                            |
| focus outlines `outline-gray-900` / `outline-sky-600`            | `data-focus:outline-2 data-focus:outline-primary`                 |
| `rounded-lg/xl` on components                                    | `rounded-md/lg/xl` from radius tokens (visually same at default)  |
| per-component `dark:*` colors                                    | Mode-aware semantic tokens instead                               |

Opaque `bg-card`, `bg-popover`, `bg-accent`, and `bg-secondary` remain available
for token-contract compatibility, not as replacements for glass panels or their
interaction washes.

Focus rings are **2px solid `primary`** (ink in light, near-white in dark), which
clears the 3:1 non-text contrast floor on the glass surfaces. Fields and glass
triggers hug the control at `outline-offset: 0`; solid-filled controls (buttons,
selected tabs) use `outline-offset-2` so the ring does not merge into the fill.

## Where the tokens live

- `src/index.css` — the entire token sheet (`:root`, `.dark`, `@theme inline`)
- Components contain only semantic classes; a grep for `gray-`, `sky-`, or `dark:` in `src/components/ui/` should always come back empty
- Consumers can opt into the same values via the registry's `theme` item (`registry.json` → `cssVars`); ordinary controls do not install it
- Ambient gradient values ship with the separate, opt-in `backdrop` registry item

## Retheming

Everything visual is a variable. To retheme an app built on Graphite, override the slots in `:root` / `.dark` — no component changes needed. `--radius: 0` gives sharp corners; `--radius: 9999px` goes pill.
