# Troubleshooting

## Templates or libraries don't appear

**Check the pack is installed:**
1. Go to **Settings** → **Packs**.
2. Look for the pack in the **Installed** column.
3. If not installed, click the download icon.

**Refresh the list:**
Click **Refresh** in the Packs tab, or restart the app.

## The wizard won't create my project

**Check the destination folder:**
- Make sure the folder exists and you have write permission.
- Try picking a different location.

**Check your selections:**
- Ensure at least one template is selected in Step 2.

## The app won't start

**If using the packaged app:**
- Try reinstalling from the latest release.
- Check your system meets the requirements (macOS, Windows, or Linux).

**If running from source:**
- Make sure you ran `yarn install` first.
- Run `yarn dev` from inside the `projecthub` folder.
- Check the terminal for error messages.

## "Cannot fetch packs" error

This usually means GitHub's rate limit. Wait a few minutes and try again, or use a local pack source.

## I deleted something by mistake

ProjectHub doesn't have undo. Your options:

- Restore from a backup of `~/.projecthub`
- Recreate the project using the wizard

## Something else is broken

1. Check the terminal (if running from source) for error messages.
2. Look in `~/.projecthub` for any corrupted JSON files.
3. Try restarting the app.

Still stuck? Check the project's GitHub issues for known problems.
