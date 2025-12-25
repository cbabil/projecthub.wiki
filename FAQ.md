# Frequently Asked Questions

## Where does ProjectHub store my data?

Everything lives in `~/.projecthub`:

- `projects/` – Records of projects you've created
- `packs/` – Installed template packs
- `settings.local.json` – Your preferences

## How do I add more templates?

Install a template pack:

1. Go to **Settings** → **Packs**.
2. Click the download icon next to a pack.

The templates appear in the project wizard immediately.

## Does ProjectHub need an internet connection?

Only when fetching packs from GitHub. Everything else—creating projects, managing templates—works offline.

## How do I change the accent color?

Go to **Settings** → **General** and pick a new accent color. The change applies instantly.

## Why don't I see my new template?

A few things to check:

1. Make sure you installed the pack (**Settings** → **Packs**).
2. Click **Refresh** in the Packs tab.
3. Restart the app if templates still don't appear.

## Can I undo a deleted project?

Not from the app. ProjectHub doesn't have an undo feature for deletions.

If you need to recover something, restore from a backup of your `~/.projecthub` folder.

## Can I use my own templates?

Yes. Create a pack with your templates and either:

- **Add a custom marketplace:** Host your packs on GitHub, then add the marketplace in **Settings** → **Packs** using `owner/repo` format
- **Manual install:** Place the pack folder directly in `~/.projecthub/packs/`

See [[Using-Packs|Using Packs]] for full marketplace instructions.

## Can I add packs from multiple sources?

Yes. ProjectHub supports multiple marketplaces. The official marketplace is always available, and you can add custom marketplaces for team or community packs. Each pack shows its source in the **Source** column.

## What happens if a marketplace is unavailable?

If one marketplace fails to load (e.g., GitHub rate limit), other marketplaces continue working normally. You'll see an error message under the affected marketplace.
