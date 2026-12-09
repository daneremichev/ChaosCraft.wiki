# UI Theming

The window is styled to resemble the OpenCode dark UI.

## Palette

| Role | Color |
|------|-------|
| Window frame / title bar | `#080808` |
| Working area | `#161616` |
| Controls (buttons/combos/fields) | `#242424` |
| Control border | `#2e2e2e` |
| Disabled button | `#1c1c1c` |
| Text | `#e0e0e0` |
| Panel border | `#202020` |

## Technique

- `theme.py` injects the dark QSS and loads the Roboto font and white SVG icons.
- **Rounded corners are NOT done via QSS `border-radius`** (QFrame backgrounds are not
  clipped). Instead, a custom `paintEvent` draws a `QPainterPath` with `addRoundedRect`.
- The gray working area is a dedicated rounded frame (`#161616`, 8px radius, 1px `#202020`
  border), nested under the black `#080808` container.
- Controls are uniform 24px tall; the window width is fixed and height recomputed on content
  changes.
