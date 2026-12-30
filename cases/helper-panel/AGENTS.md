# Helper Panel

## Development on Windows 11

Run `npm run tauri dev` from `cases/helper-panel/`. If PowerShell blocks
`npm.ps1`, use `npm.cmd run tauri dev` from the same directory.

Tauri starts Vite and opens Helper Panel on the desktop. Use the Tauri
window to test the app. No separate Vite command or browser tab is needed.

## Development server configuration

- Set `build.devUrl` to `http://127.0.0.1:1420/`.
- Set Vite's `server.host` to `127.0.0.1`, `server.port` to `1420`, and
  `server.strictPort` to `true`. If the port is busy, report the conflict
  instead of switching ports.

## Packaged app

Launch the Windows `.exe` directly. It loads the bundled frontend without
a development server, a browser tab, or a local URL to open manually.
