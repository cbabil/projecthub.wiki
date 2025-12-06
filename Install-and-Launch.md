# Install and Launch

## Requirements
- macOS, Windows, or Linux
- Node 18+ and Yarn Classic (for first-time setup)

## First-time setup
1) Open a terminal and go to the repo folder: `cd projecthub`
2) Activate the bundled virtual environment: `source ../reactvenv/bin/activate`
3) Install dependencies: `yarn install`

You only need to install once. Next time, just activate the virtualenv and launch.

## Start the app (development build)
```bash
cd projecthub
source ../reactvenv/bin/activate
yarn dev
```
The ProjectHub window opens. Leave the terminal running while you use the app.

## Update to latest (pull + reinstall if deps changed)
```bash
git pull
yarn install
```

## Quit
- Use the window close button, or `Ctrl/Cmd+Q`.
