# Design tokens

This page is generated from [`design/tokens.json`](https://github.com/Karthik-beta/radar/blob/main/design/tokens.json) by `scripts/tokens-to-wiki.mjs`. Edit the JSON file, not this page. The reasons behind these values are in [ADR 0003](https://github.com/Karthik-beta/radar/blob/main/docs/adr/0003-design.md).

Radar is dark only. Colour has two jobs: showing how long an item has waited (`warm`, then `hot`) and marking failing CI (`red`). Everything else is greyscale.

## Colour

| Swatch | Token | Value | Use |
| --- | --- | --- | --- |
| ![#141519](images/tokens/color-bg.png) | `--color-bg` | `#141519` | Page background (graphite) |
| ![#1c1d22](images/tokens/color-surface.png) | `--color-surface` | `#1c1d22` | Selected row, active tab, cards |
| ![#25272d](images/tokens/color-line.png) | `--color-line` | `#25272d` | Dividers |
| ![#e8e9ec](images/tokens/color-text.png) | `--color-text` | `#e8e9ec` | Primary text |
| ![#8a8d96](images/tokens/color-muted.png) | `--color-muted` | `#8a8d96` | Secondary text: repo, actor, reason |
| ![#808490](images/tokens/color-faint.png) | `--color-faint` | `#808490` | Tertiary text: sync time, agent mark, key hints |
| ![#e0b062](images/tokens/color-warm.png) | `--color-warm` | `#e0b062` | Age past the first waiting threshold |
| ![#f07a5a](images/tokens/color-hot.png) | `--color-hot` | `#f07a5a` | Age past the second waiting threshold |
| ![#ff5a4e](images/tokens/color-red.png) | `--color-red` | `#ff5a4e` | Failing CI, and nothing else |

## Type

| Token | Value | Use |
| --- | --- | --- |
| `--font-family-ui` | `"Schibsted Grotesk", system-ui, sans-serif` | All interface text |
| `--font-family-display` | `"Funnel Display", "Schibsted Grotesk", sans-serif` | The Your turn count and its heading only |
| `--font-weight-regular` | `400` |  |
| `--font-weight-medium` | `500` |  |
| `--font-weight-semibold` | `600` |  |
| `--font-weight-bold` | `700` | The count only |
| `--font-size-caption` | `12px` | Sync time, key hints, card metadata |
| `--font-size-body` | `13.5px` | Rows and most text |
| `--font-size-title` | `17px` | Summary line on Their turn and Pipeline |
| `--font-size-heading` | `20px` | Count heading on laptop |
| `--font-size-heading-phone` | `24px` | Count heading at phone width |
| `--font-size-count` | `72px` | The Your turn count on laptop |
| `--font-size-count-phone` | `104px` | The Your turn count at phone width |

## Spacing

| Token | Value | Use |
| --- | --- | --- |
| `--space-1` | `4px` |  |
| `--space-2` | `8px` |  |
| `--space-3` | `12px` |  |
| `--space-4` | `16px` | Page gutter at phone width |
| `--space-5` | `20px` |  |
| `--space-6` | `24px` | Page gutter on laptop |
| `--space-7` | `28px` |  |

## Radius

| Token | Value | Use |
| --- | --- | --- |
| `--radius-sm` | `4px` | Key hints |
| `--radius-md` | `6px` | Tabs, selected rows, pipeline cards |

## Motion

| Token | Value | Use |
| --- | --- | --- |
| `--motion-duration-dismiss` | `180ms` | A dismissed row sliding out |
| `--motion-easing-standard` | `cubic-bezier(0.2, 0, 0, 1)` |  |

## Charts

| Token | Value | Use |
| --- | --- | --- |
| `--chart-max-width` | `480px` | Widest a chart draws in a column |
| `--chart-stat-min` | `140px` | Narrowest a number tile on Stats gets before it wraps |
| `--chart-cell` | `10px` | Side of a heatmap or habits grid cell |
| `--chart-gap` | `3px` | Space between grid cells |
| `--chart-cell-radius` | `2px` | Corner of a grid cell |
| `--chart-row` | `24px` | Height of one horizontal bar row |
| `--chart-bar` | `10px` | Thickness of a horizontal bar |
| `--chart-dot` | `2px` | Radius of a point on a line chart |
| `--chart-line` | `1.5px` | Stroke of a data line |
| `--chart-hairline` | `1px` | Dividers, gridlines, and control borders |
| `--chart-ring` | `2px` | Focus ring |

## Breakpoints

| Token | Value | Use |
| --- | --- | --- |
| `--breakpoint-phone` | `600px` | At or below this width, rows stack and the count grows |

## CSS custom properties

```css
:root {
  --color-bg: #141519;
  --color-surface: #1c1d22;
  --color-line: #25272d;
  --color-text: #e8e9ec;
  --color-muted: #8a8d96;
  --color-faint: #808490;
  --color-warm: #e0b062;
  --color-hot: #f07a5a;
  --color-red: #ff5a4e;
  --font-family-ui: "Schibsted Grotesk", system-ui, sans-serif;
  --font-family-display: "Funnel Display", "Schibsted Grotesk", sans-serif;
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-size-caption: 12px;
  --font-size-body: 13.5px;
  --font-size-title: 17px;
  --font-size-heading: 20px;
  --font-size-heading-phone: 24px;
  --font-size-count: 72px;
  --font-size-count-phone: 104px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-7: 28px;
  --radius-sm: 4px;
  --radius-md: 6px;
  --motion-duration-dismiss: 180ms;
  --motion-easing-standard: cubic-bezier(0.2, 0, 0, 1);
  --chart-max-width: 480px;
  --chart-stat-min: 140px;
  --chart-cell: 10px;
  --chart-gap: 3px;
  --chart-cell-radius: 2px;
  --chart-row: 24px;
  --chart-bar: 10px;
  --chart-dot: 2px;
  --chart-line: 1.5px;
  --chart-hairline: 1px;
  --chart-ring: 2px;
  --breakpoint-phone: 600px;
}
```
