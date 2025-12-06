# Troubleshooting

## I don’t see my new template/library
- Check the JSON file in `~/.projecthub/templates` or `~/.projecthub/libraries` is valid.
- Make sure the file name ends with `.json` and is readable.
- Close and reopen ProjectHub (or refresh the page) to reload.

## The wizard won’t create my project
- Verify the destination folder is writable.
- Ensure selected templates/libraries exist and are valid JSON.

## The app won’t start
- Make sure you ran from the setup steps: `source ../reactvenv/bin/activate` then `yarn dev` inside the `projecthub` folder.

## I deleted something by mistake
- There is no undo. Restore from a backup of `~/.projecthub` if available.

## Still stuck?
- Check the terminal running `yarn dev` for error messages.
- Inspect JSON files under `~/.projecthub` for typos.
