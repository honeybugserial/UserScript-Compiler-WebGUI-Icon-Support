## Add icon support to the Web GUI

Lets you set the extension icon directly from the web GUI instead of only via the CLI's `--newtab-dir`.

** Original Repo***
https://github.com/HRussellZFAC023/UserScript-Compiler

## TL;DR / Standalone Version

Clone or download standalone 7z archive, extract, then **right‑click `run-UserScript-Compiler.bat` → Run as administrator**. It installs Node.js if you don't have it, sets up all dependencies, and launches the compiler in your default browser at **http://localhost:5173/**. No manual setup needed. For you lazy persons.


### Changes

- **`src/App.jsx`** — adds an image upload that passes the icon into the compile options as a `newTabFiles` entry (`newtab/icons/icon-128.png`) and sets `branding.iconPath`.
- **`src/utils/converter.js`** — writes packaged assets (icons / new-tab files) whenever they're provided, rather than only when the new-tab page is enabled, so an icon can be added without forcing a `chrome_url_overrides.newtab` entry.

### Result

Compiled manifests include `icons` / `action.default_icon`, and the popup icon auto-resolves from the uploaded file.

Verified that a compile with an icon and `includeNewTab: false` produces a valid package — icon referenced and written, no dangling newtab override, zero validation errors.

![Screenshot of icon support in the Web GUI](https://raw.githubusercontent.com/honeybugserial/UserScript-Compiler-WebGUI-Icon-Support/refs/heads/main/screenshot.png)
