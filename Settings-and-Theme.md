# Settings and Theme

Customize how ProjectHub looks and works. Click the **gear icon** in the sidebar to open Settings.

## General tab

### Theme

Switch between **dark** and **light** mode. Dark mode is the default.

### Accent color

Pick an accent color to personalize buttons, links, and highlights throughout the app.

### Line limits

Toggle line-limit hints on or off. When enabled, long content shows a visual indicator.

### Open data folder

Click to open your `~/.projecthub` folder in Finder (macOS) or File Explorer (Windows). Handy for inspecting templates, libraries, or settings files directly.

## Packs tab

Browse, install, and remove template packs. See [[Using-Packs]] for details.

## Where settings are stored

All settings save automatically to `~/.projecthub/settings.local.json`. You can edit this file directly if you prefer.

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
