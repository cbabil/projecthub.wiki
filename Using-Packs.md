# Install Template Packs

Packs are bundles of templates and libraries you can install directly from the app. They're the fastest way to add new project starters to ProjectHub.

## Install a pack

1. Open **Settings** → **Packs**.
2. Browse the available packs (fetched automatically from GitHub).
3. Click the **download icon** next to a pack to install it.
4. Confirm the installation prompt.

Once installed, the pack's templates and libraries appear in the project wizard.

## Check for updates

The **Version** column shows the latest available version. If your installed version is older, the version number turns amber—click the download icon to update.

## Remove a pack

Click the **trash icon** next to an installed pack. This removes the pack folder from your computer.

## Refresh the list

Click **Refresh** to fetch the latest packs from the repository.

## Available packs

The official repository includes:

- **react-pack** – React templates (gitignore, workspace configs)
- **python-pack** – Python project starters

More packs may be available depending on your configured repository.

## Troubleshooting

### "Cannot fetch packs (GitHub rate limit)"
GitHub limits how often you can fetch without authentication. Wait a few minutes and try again.

### Pack not showing after install
Click **Refresh** in the Packs tab, or restart the app to reload templates.

## Use a different pack source

By default, packs come from the official GitHub releases. To use your own repository:

1. Open `~/.projecthub/settings.local.json`.
2. Set `packsRepoUrl` to your repository URL:

```json
{
  "packsRepoUrl": "https://github.com/your-org/your-packs/releases/latest"
}
```
