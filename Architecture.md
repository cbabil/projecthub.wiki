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

## Component structure

### Pages (lazy-loaded)
Pages use `React.lazy()` for code splitting, wrapped in `Suspense`:
- `Projects.tsx`, `Templates.tsx`, `Libraries.tsx`, `Settings.tsx`

### Wizard components (`src/renderer/components/wizard/`)
The project creation wizard is split into focused components:
- `BasicsStep.tsx` - Name, version, destination inputs
- `LibrariesStep.tsx` - Library selection with search
- `ReviewStep.tsx` - Summary before creation

### Settings components (`src/renderer/components/settings/`)
- `SettingsPacksTab.tsx` - Orchestrates the Packs tab
- `PacksHeaderBar.tsx` - Refresh button and description
- `PackActionsCell.tsx` - Install/remove action buttons

### Custom hooks (`src/renderer/hooks/`)
- `usePacksList.ts` - State management for packs (fetch, install, remove)
- `useProjectsWizard.ts` - Wizard state and navigation
- `useDataGrid.ts` - Grid sorting, filtering, pagination

## Wizard flow
- Steps: General → Templates → Libraries → Review.
- Uses `StepperProgress` to show status; selections stored in hook state and written on finish.

## Toast notification system
User feedback uses a centralized toast system instead of browser alerts:
- `ToastContext.tsx` - Provides `useToast()` hook for showing messages
- `Toast.tsx` - Renders toast notifications with auto-dismiss
- Types: `info`, `success`, `warning`, `error`

## Styling & UI
- Tailwind utility classes; dark theme (Kiro palette).
- Lucide icons.
- Custom DataGrid for listing templates/libraries/projects with sorting, selection, pagination, search.
- CSS animations for micro-interactions (`fade-in`, `slide-up`, `scale-in`, `slide-in`).

## Accessibility
- Modal component includes focus trap, keyboard navigation (Tab/Shift+Tab), Escape to close.
- ARIA attributes: `role="dialog"`, `aria-modal="true"`, `aria-labelledby`.

## Build tooling
- electron-vite orchestrates main/preload/renderer builds.
- TypeScript everywhere; ESM modules.
- Tests via Vitest (`jsdom`).

## Packaging
- electron-builder configured in `package.json` (`mac` dmg, `win` nsis, `linux` AppImage). Output in `release/`.
