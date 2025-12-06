# Architecture

## High-level
- **Electron main (`src/main`)**: creates BrowserWindow, IPC routing, file-system access, app lifecycle.
- **Preload (`src/preload`)**: context bridge exposing safe, typed APIs to the renderer (no direct Node access).
- **Renderer (`src/renderer`)**: React + Tailwind UI, driven by local JSON data.
- **Shared (`src/shared`)**: types, constants, helpers used across processes.

## Data flow
1. Renderer requests data/actions via preload APIs.
2. Preload forwards to main for filesystem access under `~/.projecthub`.
3. Main reads/writes JSON files (settings, templates, libraries, projects) and returns results.
4. Renderer state is managed with hooks (e.g., `useData`, `useProjectsWizard`).

## Wizard flow
- Steps: General → Templates → Libraries → Review.
- Uses `StepperProgress` to show status; selections stored in hook state and written on finish.

## Styling & UI
- Tailwind utility classes; dark theme (Kiro palette).
- Lucide icons.
- Custom DataGrid for listing templates/libraries/projects with sorting, selection, pagination, search.

## Build tooling
- electron-vite orchestrates main/preload/renderer builds.
- TypeScript everywhere; ESM modules.
- Tests via Vitest (`jsdom`).

## Packaging
- electron-builder configured in `package.json` (`mac` dmg, `win` nsis, `linux` AppImage). Output in `release/`.
