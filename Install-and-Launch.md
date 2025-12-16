# Install and Launch

## Download the app

Download the latest release for your platform:

- **macOS**: `ProjectHub-x.x.x.dmg`
- **Windows**: `ProjectHub-Setup-x.x.x.exe`
- **Linux**: `ProjectHub-x.x.x.AppImage`

Open the installer and follow the prompts. Once installed, launch ProjectHub from your applications folder.

## First launch

When you open ProjectHub for the first time:

1. The app creates a data folder at `~/.projecthub` to store your templates, libraries, and projects.
2. The dashboard shows your recent projects (empty on first run).
3. Head to **Settings** → **Packs** to install template packs and get started.

## Quit the app

Close the window or press `Ctrl+Q` (Windows/Linux) or `Cmd+Q` (macOS).

---

## Run from source (developers)

If you're running ProjectHub from source code instead of a packaged app:

**Requirements:**
- Node.js 18 or later
- Yarn Classic

**Setup:**

```bash
cd projecthub
yarn install
```

**Launch:**

```bash
yarn dev
```

The ProjectHub window opens. Keep the terminal running while you use the app.

**Update to latest:**

```bash
git pull
yarn install
```
