# Getting Started

## Prerequisites
- Node.js 18+ (recommend LTS). Electron 28 bundles its own runtime, but dev tools target modern Node.
- Yarn Classic (`yarn --version` ~1.x). In this repo, activate the provided virtualenv first: `source ../reactvenv/bin/activate`.
- macOS, Windows, or Linux with Git.

## Install
```bash
cd projecthub
source ../reactvenv/bin/activate
yarn install
```

## Run the app (development)
```bash
yarn dev            # electron-vite with main, preload, renderer watchers
# or
yarn dev:electron   # watch only Electron processes
```

The Electron window opens automatically. Renderer hot-reloads; main/preload restart on change.

## Build a production bundle
```bash
yarn build          # bundles via electron-vite
yarn pack           # electron-builder pack (no publish)
```

## Repo layout
- `src/main` – Electron main process
- `src/preload` – context bridge APIs
- `src/renderer` – React UI
- `src/shared` – shared types/constants/helpers
- `dist/` – build output (gitignored)
