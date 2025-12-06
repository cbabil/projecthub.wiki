# Data and Config

## Local data locations (per user)
- Settings: `~/.projecthub/settings.local.json`
- Templates: `~/.projecthub/templates/*.json`
- Libraries: `~/.projecthub/libraries/*.json`
- Projects: `~/.projecthub/projects/*.json`

## Templates
- User-provided JSON files (e.g., `workspaces/`, `configuration/gitignore-*.json`, `configuration/env-*.json`).
- Wizard can apply multiple templates; workspace templates create folders, gitignore/env templates create files (prompt to overwrite/skip).
- Hot-reload: adding files under `~/.projecthub/templates` makes them available immediately.

## Settings
- Controls theme, accent color, line-limit toggle, paths. Stored in `settings.local.json` under `~/.projecthub`.

## Caching & build artifacts
- Build output: `dist/` (gitignored).
- Coverage: `coverage/` (gitignored).
- Release artifacts: `release/` (from electron-builder).

## Environment
- Default to dark theme; renderer sandboxed (no Node globals).
- No external cloud storage; all data is local JSON.
