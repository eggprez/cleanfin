# cleanfin

A flat, minimal Jellyfin theme inspired by Apple's design language. Optimized for iPad and mobile.

## Installation

### Method 1: Import (recommended)

Paste this into **Dashboard > Branding > Custom CSS**:

```css
@import url("https://cdn.jsdelivr.net/gh/eggprez/cleanfin@main/theme.css");
```

Or use the raw GitHub URL:

```css
@import url("https://raw.githubusercontent.com/eggprez/cleanfin/main/theme.css");
```

### Method 2: Copy-paste

Copy the contents of [`theme.css`](theme.css) directly into **Dashboard > Branding > Custom CSS**.

## Customization

Override any `--cf-` variable after the import to change colors, spacing, or rounding:

```css
@import url("https://cdn.jsdelivr.net/gh/eggprez/cleanfin@main/theme.css");

:root {
  --cf-accent: #FF6B6B;       /* coral */
  --cf-bg-primary: #0A0A0A;
  --cf-radius: 16px;
}
```

### Example Presets

**Coral**
```css
:root {
  --cf-accent: #FF6B6B;
  --cf-accent-hover: #FF8E8E;
}
```

**Mint**
```css
:root {
  --cf-accent: #34C759;
  --cf-accent-hover: #5DD67B;
}
```

**Lavender**
```css
:root {
  --cf-accent: #BF5AF2;
  --cf-accent-hover: #D07FF7;
}
```

### All Variables

| Variable | Default | Description |
|---|---|---|
| `--cf-accent` | `#0A84FF` | Primary accent color |
| `--cf-accent-hover` | `#409CFF` | Accent hover state |
| `--cf-accent-text` | `#FFFFFF` | Text on accent backgrounds |
| `--cf-bg-primary` | `#000000` | Main background |
| `--cf-bg-secondary` | `#1C1C1E` | Cards, header, sidebar |
| `--cf-bg-tertiary` | `#2C2C2E` | Hover states, inputs |
| `--cf-text-primary` | `#FFFFFF` | Primary text |
| `--cf-text-secondary` | `#8E8E93` | Subdued labels |
| `--cf-text-tertiary` | `#636366` | Hint text |
| `--cf-radius` | `12px` | Border radius |
| `--cf-radius-sm` | `8px` | Small border radius |
| `--cf-spacing` | `16px` | Base spacing |
| `--cf-spacing-sm` | `8px` | Small spacing |
| `--cf-spacing-lg` | `24px` | Large spacing |

## Compatibility

Tested with Jellyfin 10.10.x and 10.11.x. The CSS applies to any client that loads Jellyfin-Web, including the Android app's built-in web view.

## License

MIT
