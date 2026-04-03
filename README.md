# cleanfin

A cinematic Jellyfin theme with dynamic backdrops, frosted glass UI, and smooth animations. Transforms Jellyfin from an admin panel into a premium streaming experience. Optimized for iPad and mobile.

## What it does

- **Dynamic backdrops** — media artwork fills the background with cinematic color grading
- **Glassmorphism** — frosted glass header, sidebar, dialogs, and now-playing bar
- **Card animations** — cards lift, scale, and glow on hover with staggered fade-in on load
- **Cinematic detail pages** — large rounded poster art with accent-colored action buttons
- **Premium login** — centered glass card with glowing focus states
- **Streaming app feel** — hides admin clutter, minimal UI chrome, smooth transitions everywhere
- **Mobile-first** — 44px touch targets, responsive grids, horizontal-scroll tabs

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

Override any `--cf-` variable after the import:

```css
@import url("https://cdn.jsdelivr.net/gh/eggprez/cleanfin@main/theme.css");

:root {
  --cf-accent: #FF6B6B;
  --cf-accent-glow: rgba(255, 107, 107, 0.4);
  --cf-blur: 50px;
}
```

### Color Presets

**Coral**
```css
:root {
  --cf-accent: #FF6B6B;
  --cf-accent-hover: #FF8E8E;
  --cf-accent-glow: rgba(255, 107, 107, 0.4);
}
```

**Mint**
```css
:root {
  --cf-accent: #34C759;
  --cf-accent-hover: #5DD67B;
  --cf-accent-glow: rgba(52, 199, 89, 0.4);
}
```

**Lavender**
```css
:root {
  --cf-accent: #BF5AF2;
  --cf-accent-hover: #D07FF7;
  --cf-accent-glow: rgba(191, 90, 242, 0.4);
}
```

**Sunset**
```css
:root {
  --cf-accent: #FF9F0A;
  --cf-accent-hover: #FFB340;
  --cf-accent-glow: rgba(255, 159, 10, 0.4);
}
```

### All Variables

| Variable | Default | Description |
|---|---|---|
| `--cf-accent` | `#0A84FF` | Primary accent color |
| `--cf-accent-hover` | `#409CFF` | Accent hover state |
| `--cf-accent-glow` | `rgba(10,132,255,0.4)` | Glow effect color |
| `--cf-accent-text` | `#FFFFFF` | Text on accent backgrounds |
| `--cf-bg-primary` | `#000000` | Page background |
| `--cf-bg-glass` | `rgba(20,20,22,0.65)` | Glass panel background |
| `--cf-bg-glass-heavy` | `rgba(20,20,22,0.85)` | Opaque glass (header, sidebar) |
| `--cf-bg-surface` | `rgba(38,38,40,0.6)` | Card surfaces |
| `--cf-bg-surface-hover` | `rgba(58,58,60,0.6)` | Card hover state |
| `--cf-text-primary` | `#FFFFFF` | Primary text |
| `--cf-text-secondary` | `rgba(255,255,255,0.6)` | Subdued labels |
| `--cf-text-tertiary` | `rgba(255,255,255,0.35)` | Hint text |
| `--cf-radius` | `14px` | Border radius |
| `--cf-radius-sm` | `10px` | Small radius |
| `--cf-radius-lg` | `20px` | Large radius (login, dialogs) |
| `--cf-blur` | `40px` | Standard blur amount |
| `--cf-blur-heavy` | `60px` | Heavy blur (sidebar, modals) |
| `--cf-transition` | `0.25s cubic-bezier(...)` | Animation timing |

## Compatibility

Tested with Jellyfin 10.10.x and 10.11.x. Works on any client that loads Jellyfin-Web, including the Android app's built-in web view.

**Note:** `backdrop-filter` (glassmorphism) requires a modern browser. On older browsers, panels will fall back to their solid background colors gracefully.

## License

MIT
