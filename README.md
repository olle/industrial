# Industrial

A small, color-only design system for CSS, distilled from a 16-color industrial safety chart.

`industrial.css` defines a palette and a set of semantic color tokens for everyday UI work. It intentionally covers **color only**: no typography, spacing, layout, reset, or component styles.

## What's included

- **16 source swatches** (`--industrial-*`) sampled from the chart.
- **Extended working colors** for ink/paper/night surfaces.
- **Primitive ramps** for common tints/shades (green, blue, yellow, orange, red, neutral).
- **Semantic UI roles** for canvas, surfaces, text, borders, actions, focus, and selection.
- **Signal/status colors** (`success`, `warning`, `caution`, `alert`, `danger`, `info`, `neutral`) with soft and foreground variants.
- **Data visualization series** (`--color-data-1` … `--color-data-8`).
- **Overlay and disabled roles**.
- **Dark theme support** via `data-color-theme="dark"`, plus automatic dark mode via `prefers-color-scheme` when no explicit theme is set.

All tokens are declared inside the `industrial-colors` CSS layer.

## Install / use

This project is a single CSS file. Copy it into your project or reference it directly.

```html
<link rel="stylesheet" href="./industrial.css">
```

Then use the semantic tokens in your styles:

```css
body {
  background: var(--color-canvas);
  color: var(--color-text);
}

.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
}

.button-primary {
  background: var(--color-action);
  color: var(--color-action-foreground);
}

.button-primary:hover {
  background: var(--color-action-hover);
}

.notice-danger {
  background: var(--color-status-danger-soft);
  color: var(--color-status-danger);
  border: 1px solid var(--color-status-danger);
}
```

## Token structure

The file is organized in layers so you can pick the right level of abstraction:

| Layer | Examples | Use when |
|---|---|---|
| Source palette | `--industrial-safety-green`, `--industrial-fire-red` | You need the original chart color identity. |
| Extended working colors | `--industrial-ink`, `--industrial-paper`, `--industrial-night` | You need the base light/dark neutrals derived from the palette. |
| Primitive ramps | `--color-green-100`, `--color-blue-700`, `--color-neutral-200` | You need a tint/shade for states like hover or subtle backgrounds. |
| Semantic roles | `--color-surface`, `--color-text-muted`, `--color-action` | Building UI components (preferred for most use). |
| Status roles | `--color-status-warning`, `--color-status-danger-foreground` | Communicating meaning/state; don't repurpose as decoration. |
| Data roles | `--color-data-1` … `--color-data-8` | Charts and categorical series. |

Prefer semantic tokens (`--color-*` roles) over source/primitive tokens in application code. That keeps themes and meaning consistent.

## Theming

Light theme is the default.

Force dark mode:

```html
<html data-color-theme="dark">
```

Force light mode (even when the system prefers dark):

```html
<html data-color-theme="light">
```

If no `data-color-theme` attribute is set, the stylesheet follows `prefers-color-scheme: dark` automatically.

## Status color meanings

The chart names its signal swatches; the semantic mapping is a practical UI interpretation:

- `success` — safe/positive (`safety green`)
- `warning` — caution/attention needed (`solar/soft yellow`)
- `caution` — informational caution (`caution blue`)
- `alert` — elevated hazard (`alert orange`)
- `danger` — fire/danger/critical (`fire red`)
- `info` — general information (`medium/light blue`)
- `neutral` — inactive/secondary status (`gray`)

Use status colors consistently and reserve them for meaning.

## Notes

- Color values are close digital readings from the source chart, not authoritative print/Pantone specifications.
- The stylesheet uses modern CSS features: custom properties, `color-mix()`, and cascade layers (`@layer`).
- Because this is color-only, pair it with your own type, spacing, and layout system.
- No build step is required.

## File

- `industrial.css` — the complete color system.
