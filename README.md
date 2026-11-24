# Dark Mode Switcher for Vicinae

A one step **Toggle System Appearance** command for [Vicinae](https://docs.vicinae.com/). Run it from the launcher to switch the system between dark and light appearance. The command opens no view and shows a brief result message.

## Supported systems

| Platform | Mechanism | Requirement |
| --- | --- | --- |
| macOS | `osascript` toggles `System Events` appearance preferences | Allow automation permissions if macOS prompts for them. |
| Linux | `gsettings` switches `org.gnome.desktop.interface color-scheme` between `prefer-dark` and `default` | A desktop that uses the GNOME color scheme setting, with `gsettings` available in Vicinae's `PATH`. |

The Linux command changes the GNOME color scheme preference. Desktop environments or applications that ignore this setting may keep their current appearance. Windows is unsupported.

## Install and develop

```sh
npm install
npm run dev
```

With Vicinae running, search for **Toggle System Appearance** and run it. `npm run dev` watches the source; run it only once per checkout. To install from a source tree without the watcher, run `npm run build` and launch the command in Vicinae.

For checks, run `npx tsc --noEmit`, `npm run lint`, and `npm run build`.

## How it works

The implementation in `src/toggle-system-appearance.ts` follows the behavior of the author's `darkmode` shell script: macOS asks `System Events` to invert dark mode; Linux reads the current `color-scheme` and writes the opposite value. The extension invokes each executable directly with argument arrays and reports command failures in the Vicinae HUD and extension log.
