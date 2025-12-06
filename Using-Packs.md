# Using Packs (projecthub-packs)

Packs are pre-made bundles of templates and libraries. Import them directly from the app—no manual copying required.

> Note: ProjectHub now sources templates and libraries from packs by default. The legacy `~/.projecthub/templates` and `~/.projecthub/libraries` folders are not required.

## Import a pack from the UI (recommended)
1) Open ProjectHub → Settings → **Packs** tab.
2) Click **Import pack**.
3) Select the pack folder (example: `projecthub-packs/packs/react-pack`).
4) Confirm. Templates and libraries from the pack will appear automatically in the wizard and list pages.

## Getting the packs repo (if needed)
If you don’t have it locally:
```bash
git clone https://github.com/<your-org>/projecthub-packs.git
```
Then import packs via the UI as above.

## What’s inside a pack?
- `metadata.yaml` describes the pack (name, version, contents).
- `templates/` contains templates/workspaces.
- `libraries/` (optional) contains library files.

## Available packs (in the repo)
- **react-pack**: React-focused assets (`react-gitignore`, `react-workspace`).
- **python-pack**: Python-focused assets.

## Tips
- Re-import a pack after updates to get new content.
- Keep packs intact; import the whole folder so dependencies stay together.
