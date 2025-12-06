# Managing Templates and Libraries

ProjectHub gets templates and libraries from “packs.” Add or update content by importing a pack from the Settings → Packs tab (no manual file copying needed).

## Where they live
- Templates: `~/.projecthub/templates/`
- Libraries: `~/.projecthub/libraries/`

## Add templates/libraries from a pack (only supported way)
1) Open ProjectHub → Settings → Packs tab.
2) Choose **Import pack** and select the pack folder (e.g., `projecthub-packs/packs/react-pack`).
3) Confirm; templates and libraries inside the pack appear automatically in the Templates/Libraries pages and wizard.

## Edit or delete
- Use the Templates or Libraries page: select a row and choose edit/delete.
- Deleting in the app removes the file from `~/.projecthub/...` after confirmation.

## Tips
- Use pack imports only; avoid manual edits in `~/.projecthub`.
- If something doesn’t appear, re-import the pack from Settings → Packs.
