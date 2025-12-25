# Settings and Theme

Customize how ProjectHub looks and works. Click the **gear icon** in the title bar to open Settings.

## General tab

### Theme

Switch between **dark** and **light** mode. Dark mode is the default.

### Accent color

Pick an accent color to personalize buttons, links, and highlights throughout the app.

### Line limits

Toggle line-limit hints on or off. When enabled, long content shows a visual indicator.

### Open data folder

Click to open your `~/.projecthub` folder in Finder (macOS) or File Explorer (Windows). Handy for inspecting templates, libraries, or settings files directly.

### Version

The current ProjectHub version is displayed at the bottom of the General tab.

## Marketplace tab

Configure **marketplace sources** for packs:

- **Marketplaces list** – Add, remove, or enable/disable pack sources
- **Pack counts** – Shows how many packs are available from each source and how many are installed
- **Error indicators** – Shows if a marketplace failed to load

To browse and install packs, use the **Marketplace** page in the sidebar.

See [[Using-Packs]] for full details on marketplaces and pack management.

## Where settings are stored

Settings save automatically to two locations:

- **App settings:** `~/.projecthub/settings.local.json` (theme, paths, etc.)
- **Marketplace sources:** `~/.projecthub/marketplace/metadata.yml`

You can edit these files directly if you prefer.

## Data folder structure

```
~/.projecthub/
├── marketplace/
│   └── metadata.yml      # Marketplace sources
├── packs/                # Installed packs
├── projects/             # Project metadata
└── settings.local.json   # App settings
```

## Advanced: Log verbosity

Control how much detail appears in logs by editing `settings.local.json`:

```json
{
  "trace": "info"
}
```

Options (from most to least verbose):
- `debug` – Maximum detail
- `info` – Default
- `warn` – Warnings only
- `error` – Errors only
- `critical` – Critical errors only
