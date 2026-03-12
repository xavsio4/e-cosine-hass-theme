# e-cosine hass theme

A [shadcn/ui](https://ui.shadcn.com) inspired Home Assistant theme. Clean, minimal, and dark-first — with a full light mode variant.

![e-cosine dark](docs/preview-dark.png)

## Features

- 🌑 Dark + ☀️ Light mode variants
- 🎨 Full design token system (colors, radius, shadows, typography)
- 🍄 Optimised for [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom)
- 💠 Inter font (system fallback included)
- 🔵 Indigo accent palette matching shadcn defaults

## Installation

### Via HACS (recommended)

1. Open HACS → Frontend
2. Click the three-dot menu → **Custom repositories**
3. Add `https://github.com/your-org/e-cosine-hass-theme` — category: **Theme**
4. Install **e-cosine hass theme**
5. Restart Home Assistant

### Manual

Copy `themes/e-cosine.yaml` into your `config/themes/` directory, then add to `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Restart Home Assistant.

## Usage

Go to your **Profile** → **Theme** → select `e-cosine` (dark) or `e-cosine-light`.

Or set it automatically based on system preference in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes

homeassistant:
  customize:
    all:
      theme: e-cosine
```

## Recommended companion addons (via HACS)

| Addon | Purpose |
|---|---|
| [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom) | Modern minimal cards |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Per-card CSS animations |
| [e-cosine hass cards](https://github.com/your-org/e-cosine-hass-cards) | Custom API + MQTT cards |
| [kiosk-mode](https://github.com/NemesisRE/kiosk-mode) | Kiosk / iPad lockdown |

## Design tokens

| Token | Dark | Light |
|---|---|---|
| Background | `#09090b` | `#fafafa` |
| Card | `#18181b` | `#ffffff` |
| Border | `#27272a` | `#e4e4e7` |
| Accent | `#6366f1` | `#6366f1` |
| Primary text | `#fafafa` | `#09090b` |
| Muted text | `#a1a1aa` | `#71717a` |

## License

MIT
