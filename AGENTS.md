# Agent notes

## Project

This is a Vicinae extension that adds a single **Toggle System Appearance** command. It supports macOS through `osascript` and Linux through GNOME's `gsettings` color scheme. Keep the command quick to launch, with a useful success or failure message. Linux support is scoped to desktops that honor `org.gnome.desktop.interface color-scheme`.

The reference behavior is in `/Users/x1unix/dotfiles/common/bin/darkmode`. That script is a development reference, not a runtime dependency. Keep this extension self-contained for other users.

## Working in this repository

- The command manifest is in `package.json`; its entry point is `src/toggle-system-appearance.ts`. The manifest command name must match the source basename.
- Use `@vicinae/api` for launcher APIs. Check the installed package's types and the [Vicinae docs repository](https://github.com/vicinaehq/docs) before borrowing a Raycast pattern. Similar names do not guarantee identical behavior.
- Vicinae is open source. Prefer inspecting its source at [vicinaehq/vicinae](https://github.com/vicinaehq/vicinae) when verifying extension API behavior.
- Use the [Vicinae extensions repository](https://github.com/vicinaehq/extensions) for extension examples.
- Use the GitHub CLI (`gh`) rather than `curl` to query GitHub.
- Run `npx tsc --noEmit` and `npm run lint` after code edits. Build with `npm run build` when checking packaging. Do not start another `npm run dev` if the watcher is already running.
- Keep platform commands argument based (`execFile`), and report failures clearly. Do not silently replace missing `gsettings` or unsupported desktop behavior with a different toggle mechanism.
- Update this file when a verified Vicinae API detail affects future work. Include the API version and a source or local type path so the note can be rechecked.

## Vicinae extension API knowledge

Verified against `@vicinae/api` 0.29.x installed in this project:

- `package.json` declares commands and their `mode`. `"no-view"` runs a command without pushing a UI view; it suits one shot actions. Source entry points may be `.ts` or `.tsx` for a no-view command. The package build code checks for both (`node_modules/@vicinae/api/dist/commands/build/index.js`).
- Commands can declare `keywords` in the manifest to make them findable by additional search terms. The [Vicinae manifest schema](https://github.com/vicinaehq/vicinae/blob/main/extra/schemas/extension.json) defines this as an array of up to 12 unique strings, each at most 25 characters. This command includes `dark`, `light`, and `theme`.
- A no-view command can export a default async function. `showHUD(title)` provides short feedback and closes the launcher window. Its type notes that the HUD may not appear in every environment (`node_modules/@vicinae/api/dist/api/controls.d.ts`). Log errors as well so failures remain diagnosable.
- `npm run dev` calls `vici develop`; `npm run build` calls `vici build`. The `@vicinae/api` package version follows the Vicinae binary version (`node_modules/@vicinae/api/README.md`).
- `vicinae-env.d.ts` is generated from the manifest and should not be edited by hand.

Further reading: [Vicinae docs repository](https://github.com/vicinaehq/docs) and [Vicinae extensions repository](https://github.com/vicinaehq/extensions).
