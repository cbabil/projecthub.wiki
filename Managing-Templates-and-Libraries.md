# Managing Templates and Libraries

Templates and libraries come from packs. The easiest way to add new ones is to install a pack from **Settings** → **Packs**.

## View your templates

Click **Templates** in the sidebar to see all available templates. Each template shows:

- Name and description
- Category (if set)
- Source pack

Use the search box to filter by name.

## View your libraries

Click **Libraries** in the sidebar. Libraries work the same way as templates—they're reusable code or config files you can include in projects.

## Add more templates or libraries

Install a pack:

1. Go to **Settings** → **Packs**.
2. Click the download icon next to a pack.

The pack's templates and libraries appear automatically.

## Edit a template or library

1. Select it in the list.
2. Click **Edit** to modify its details.

> **Note:** Editing changes the local copy. Updates from the pack source won't overwrite your changes unless you reinstall the pack.

## Delete a template or library

Click the **trash icon** on the row. This removes the file from `~/.projecthub` after you confirm.

## Where files are stored

- Templates: `~/.projecthub/packs/[pack-name]/templates/`
- Libraries: `~/.projecthub/packs/[pack-name]/libraries/`

You can browse these folders directly, but it's better to manage everything through the app.
