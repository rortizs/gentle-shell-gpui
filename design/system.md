# Web design system

Source for all groups: `crates/server/web/app.css`.

## Colors

| Token | Value | Use |
|---|---|---|
| `--bg` | `#060407` | Canvas |
| `--fg` | `#F6EFF3` | Text |
| `--muted` | `#A78E9B` | Metadata |
| `--petal` | `#F095C8` | Accent |
| `--raised` | `#2A1523` | Raised surface |
| `--warning` | `#F2B86D` | Warning |
| `--success` | `#B4E7C7` | Success |
| `--info` | `#A9C7EE` | Info |
| `--error` | `#FF718F` | Error |
| `--tint` | `color-mix(in srgb, var(--fg) 40%, var(--petal))` | Surface tint |
| `--window` | `color-mix(in srgb, var(--bg) 97%, var(--fg))` | Window |
| `--panel` | `color-mix(in srgb, var(--bg) 95.5%, var(--tint))` | Panel |
| `--surface` | `color-mix(in srgb, var(--bg) 91%, var(--tint))` | Card |
| `--hover` | `color-mix(in srgb, var(--bg) 85%, var(--tint))` | Hover |
| `--well` | `color-mix(in srgb, var(--bg) 98%, var(--tint))` | Inset |
| `--edge` | `color-mix(in srgb, var(--fg) 14%, transparent)` | Hairline |
| `--line` | `color-mix(in srgb, var(--fg) 40%, var(--surface))` | Field border |

## Typography

| Token | Value | Use |
|---|---|---|
| `--ui` | `system-ui, sans-serif` | Interface |
| `--mono` | `ui-monospace, monospace` | Figures |
| `--group-size` | `0.625rem` | Group |
| `--meta-size` | `0.65625rem` | Metadata |
| `--tab-size` | `0.78125rem` | Tabs |
| `--body-size` | `0.875rem` | Body |
| `--title-size` | `1rem` | Title |

## Spacing

| Token | Value | Use |
|---|---|---|
| `--gutter` | `0.375rem` | Compact |
| `--gap` | `0.5rem` | Gap |
| `--inset` | `0.75rem` | Inset |
| `--section` | `1rem` | Section |

## Radius

| Token | Value | Use |
|---|---|---|
| `--small-radius` | `0.375rem` | Small |
| `--row-radius` | `0.5rem` | Row |
| `--panel-radius` | `0.75rem` | Panel |

## Shadows

| Token | Value | Use |
|---|---|---|
| `--panel-shadow` | `none` | Panel |

## Layout

| Token | Value | Use |
|---|---|---|
| `--col` | `46rem` | Reading width |

## Motion

Travel .42s linear, shine .66s and fade .18s ease-out, transform .15s ease-out, appear .22s ease-out, spin 1s linear, glow 3.2s or 2.6s and breathe 2.6s ease-in-out. No required stagger. Reduced motion disables transitions and animations.

## Components

44px minimum buttons and cards; row radius, inset padding, surface fill and edge hairline. Use labels with semantic colors. Reserve glow for working or pending states. Two-column layouts from 56rem.
