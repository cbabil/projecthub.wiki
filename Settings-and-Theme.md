# Settings and Theme

Find **Settings** in the sidebar or top menu (depending on layout).

## Theme & Accent
- Toggle dark theme (default) and pick an accent color.

## Line Limits
- Enable/disable line-limit hints for long content.

## Open Data Folder
- Quick link to open `~/.projecthub` in your file manager to inspect templates, libraries, or settings.

Changes save immediately in `~/.projecthub/settings.local.json`.

## Logging / Trace Levels

Control log verbosity via the `trace` field in `~/.projecthub/settings.local.json`:

- `debug` – most verbose; also sets `DEBUG=1` for extra internal logs
- `info` – default
- `warn`
- `error`
- `critical`

Example snippet:

```json
{
  "trace": "info"
}
```
