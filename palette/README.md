# gh44 palette

Every gh44 theme is built from [`tokens.json`](tokens.json).

## Use in CSS

Import [`gh44.css`](gh44.css). It follows the system mode; add `class="dark"`
or `class="light"` on `<html>` to force one.

```css
@import "gh44.css";

body {
  background: var(--gh44-bg);
  color: var(--gh44-fg);
  font-family: var(--gh44-font-sans);
}

.badge {
  background: var(--gh44-sage-subtle);
  color: var(--gh44-sage);
}

.button {
  background: var(--gh44-lavender-solid);
  color: var(--gh44-on-solid);
}
```

Each hue has three steps: `--gh44-sage` for text, `--gh44-sage-solid` for fills
with `--gh44-on-solid` text, and `--gh44-sage-subtle` for tinted backgrounds.

## Neutrals

| Token            | Dark                                                               | Light                                                                |
| ---------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------- |
| `bg`             | ![bg dark](swatches/dark/bg.svg) `#101114`                         | ![bg light](swatches/light/bg.svg) `#FAF7F3`                         |
| `bg-subtle`      | ![bg-subtle dark](swatches/dark/bg-subtle.svg) `#17181C`           | ![bg-subtle light](swatches/light/bg-subtle.svg) `#F2ECE5`           |
| `surface`        | ![surface dark](swatches/dark/surface.svg) `#1D1F22`               | ![surface light](swatches/light/surface.svg) `#EAE2D9`               |
| `surface-hover`  | ![surface-hover dark](swatches/dark/surface-hover.svg) `#24262B`   | ![surface-hover light](swatches/light/surface-hover.svg) `#E2D8CD`   |
| `surface-active` | ![surface-active dark](swatches/dark/surface-active.svg) `#2B2D33` | ![surface-active light](swatches/light/surface-active.svg) `#D9CDC0` |
| `border-subtle`  | ![border-subtle dark](swatches/dark/border-subtle.svg) `#232428`   | ![border-subtle light](swatches/light/border-subtle.svg) `#E4DAD0`   |
| `border`         | ![border dark](swatches/dark/border.svg) `#33353B`                 | ![border light](swatches/light/border.svg) `#D2C4B6`                 |
| `fg-disabled`    | ![fg-disabled dark](swatches/dark/fg-disabled.svg) `#55585F`       | ![fg-disabled light](swatches/light/fg-disabled.svg) `#B3ACA4`       |
| `fg-faint`       | ![fg-faint dark](swatches/dark/fg-faint.svg) `#5C5F66`             | ![fg-faint light](swatches/light/fg-faint.svg) `#A39C94`             |
| `fg-subtle`      | ![fg-subtle dark](swatches/dark/fg-subtle.svg) `#868A92`           | ![fg-subtle light](swatches/light/fg-subtle.svg) `#6E6A66`           |
| `fg-muted`       | ![fg-muted dark](swatches/dark/fg-muted.svg) `#A8ABB2`             | ![fg-muted light](swatches/light/fg-muted.svg) `#5F6269`             |
| `fg-code`        | ![fg-code dark](swatches/dark/fg-code.svg) `#CCCED3`               | ![fg-code light](swatches/light/fg-code.svg) `#2B2D30`               |
| `fg`             | ![fg dark](swatches/dark/fg.svg) `#DFE1E5`                         | ![fg light](swatches/light/fg.svg) `#2B2D30`                         |

## Hues

| Token      | Dark                                                   | Light                                                    |
| ---------- | ------------------------------------------------------ | -------------------------------------------------------- |
| `clay`     | ![clay dark](swatches/dark/clay.svg) `#C59172`         | ![clay light](swatches/light/clay.svg) `#B64309`         |
| `ochre`    | ![ochre dark](swatches/dark/ochre.svg) `#D4B25E`       | ![ochre light](swatches/light/ochre.svg) `#916913`       |
| `sage`     | ![sage dark](swatches/dark/sage.svg) `#9EBF7A`         | ![sage light](swatches/light/sage.svg) `#4C7B1D`         |
| `seafoam`  | ![seafoam dark](swatches/dark/seafoam.svg) `#5CB8A2`   | ![seafoam light](swatches/light/seafoam.svg) `#157E77`   |
| `sky`      | ![sky dark](swatches/dark/sky.svg) `#75ADDB`           | ![sky light](swatches/light/sky.svg) `#0A6BA3`           |
| `lavender` | ![lavender dark](swatches/dark/lavender.svg) `#C1A0F4` | ![lavender light](swatches/light/lavender.svg) `#744DB8` |
| `rose`     | ![rose dark](swatches/dark/rose.svg) `#F08BA2`         | ![rose light](swatches/light/rose.svg) `#B73A68`         |
| `red`      | ![red dark](swatches/dark/red.svg) `#FD5D62`           | ![red light](swatches/light/red.svg) `#D30A15`           |

## Agent states

`states` in `tokens.json` names a color for each agent state. Each one points at a
hue or a neutral, so states add no colors.

| State       | Color       | CSS                                         |
| ----------- | ----------- | ------------------------------------------- |
| `working`   | `sky`       | `--gh44-state-working`, `-solid`, `-subtle` |
| `needs-you` | `ochre`     | `--gh44-state-needs-you`, ...               |
| `blocked`   | `red`       | `--gh44-state-blocked`, ...                 |
| `done`      | `sage`      | `--gh44-state-done`, ...                    |
| `idle`      | `fg-subtle` | `--gh44-state-idle`                         |
| `closed`    | `fg-subtle` | `--gh44-state-closed`                       |

- In agent UI, ochre means "needs you" and nothing else. Outside it, `warning` is still ochre.
- Errors and failed runs are `blocked`.
- Show a state with a glyph as well as its color: `idle` and `closed` share a neutral.
- Contrast: state text passes AA on `bg` in both variants. In light, it drops to
  3.8 to 4.5 on `surface` and on its own `-subtle`, so keep small light-mode state
  text on `bg`. A `-subtle` badge takes `fg` text (9.9 or more), not the state color.

## Scales

| Scale  | Tokens                                                   | CSS                                                |
| ------ | -------------------------------------------------------- | -------------------------------------------------- |
| Type   | sizes `xs` 11, `sm` 12, `base` 13, `md` 15, `lg` 18 (px) | `--gh44-type-size-*`                               |
|        | line heights `base` 1.5, `prose` 1.55                    | `--gh44-type-line-*`                               |
|        | weights `regular` 400, `medium` 500, `semibold` 600      | `--gh44-type-weight-*`                             |
| Space  | `1` to `8`: 2, 4, 6, 8, 12, 16, 24, 32 (px)              | `--gh44-space-*`                                   |
| Radius | `sm` 0.25rem, `md` 0.375rem, `lg` 0.5rem                 | `--gh44-radius-*`; `--gh44-radius` is `lg`         |
| Motion | `fast` 120, `base` 180, `slow` 260 (ms), one easing      | `--gh44-motion-duration-*`, `--gh44-motion-easing` |

With `prefers-reduced-motion: reduce`, every duration is `0.01ms`, so `transitionend` still fires.
