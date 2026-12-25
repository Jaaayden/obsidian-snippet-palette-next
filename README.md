<div align="center">

# Snippet Palette Next

A compact, dockable text-snippet palette for Obsidian 1.8.7+ with text-only colored labels, focus-preserving insertion, and drag or keyboard sorting.

[![Release][badge-release]][releases]
[![CI][badge-ci]][workflow-verify]
[![Obsidian][badge-obsidian]][obsidian]
[![Platform][badge-platform]][manifest]
[![License][badge-license]](./LICENSE)

**English** | [简体中文](./README.zh-CN.md)

[Features](#features) · [Previews](#previews) · [Installation](#installation) · [AI Agent Setup](./docs/agent-setup.md) · [Privacy](#privacy-and-data) · [FAQ](#faq) · [License](#license)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/en/palette-dark.png">
  <img src="./docs/screenshots/en/palette-light.png" alt="Snippet Palette Next docked beside a Markdown note in Obsidian showing colored text-only snippet labels in wrapping layout" width="920">
</picture>

<p align="center"><em>Docked palette panel beside a Markdown note (rendered in a browser using the repository's real <code>styles.css</code>, UI components, standard Obsidian theme variables, and synthetic snippets).</em></p>

> [!IMPORTANT]
> **Community directory status & provenance:** Snippet Palette Next is **not listed in the Obsidian community plugin directory**, and no original-author approval or clean-room independence is claimed. See [PROVENANCE.md](./PROVENANCE.md) for its relationship to [Ribbon Snippets](https://github.com/mriechers/obsidian-ribbon-snippets) and earlier work.

---

## Features

- **Text-only labels with stable accent colors** — Pick `Blue`, `Green`, `Amber`, `Rose`, `Violet`, `Gray`, or `Automatic`. Automatic colors are hashed from each snippet's immutable ID (`key`), so reordering or filtering never shifts button colors.
- **Three dockable layouts** — Switch between **Wrapping labels** (`tiles`), **One column** (`stack`), and **One scrolling row** (`strip`), and dock the panel tab into any sidebar or split pane.
- **Hidden-by-default search** — Keep the palette compact until needed. Click the search icon to filter by title (case-insensitive), and press `Escape` to collapse, clear the filter, and return focus to the toggle button.
- **First-click insertion without stealing focus** — Clicking a label inserts into the last active Markdown editor (`WeakRef`-tracked so closed panes are never resurrected) and restores typing focus. Touch press preserves scrolling; insertion triggers on `click`.
- **Three insertion positions with newline hygiene** — Insert at the **Cursor or selection**, at the **Start, after properties** (below complete YAML frontmatter `---`…`---`/`...`, with optional UTF-8 BOM), or at the **End of note**, matching `\r\n` or `\n` without adding extra trailing newlines. Optional **Skip duplicates** ignores insertion when the snippet's non-empty first line already exists in the note.
- **Compact settings & transactional edits** — Each snippet opens in a separate **Save / Cancel** modal; disk writes are serialized and rolled back on failure. **Drag handles** support pointer/touch input, edge auto-scrolling, and `Escape` cancellation; row buttons and focused handles (`↑` / `↓`, `Home`, `End`) support keyboard reordering even while filtered.
- **Bilingual UI & dynamic commands** — Automatically selects **Simplified Chinese** (`zh`, `zh-cn`, `zh-sg`, `zh-hans`) or **English** from Obsidian's language setting, displays the installed version in settings, and registers per-snippet Command Palette actions synced with your library.

### Verified Build Footprint

Measured locally on `main` (`ab97a83`, Node.js `v26.7.0`, macOS) with `npm run verify`:

| Metric | Value | Notes |
| --- | ---: | --- |
| `dist/main.js` | `33,371` bytes (~32.6 KB) | Single bundled CommonJS entry, `obsidian` externalized |
| `dist/styles.css` | `4,755` bytes (~4.6 KB) | Scoped to `.spn-*` plugin UI classes |
| `dist/manifest.json` | `322` bytes | Plugin ID: `snippet-palette-next`, `minAppVersion`: `1.8.7` |
| Runtime total (`main.js` + `manifest.json` + `styles.css`) | `38,448` bytes (~37.5 KB) | Release also includes `LICENSE` (`1,063` bytes; `39,511` bytes total) |
| Runtime npm dependencies | `0` | Obsidian provides the runtime API |
| Automated checks | `33 / 33` passing | `tsc --noEmit`, `eslint src` (0 errors, 1 advisory), `node --test`, `esbuild` |

---

## Previews

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/en/layouts-dark.png">
        <img src="./docs/screenshots/en/layouts-light.png" alt="Snippet Palette Next showing wrapping labels with search open, one-column stack, and one-row horizontal strip layouts">
      </picture>
      <p align="center"><em>All three layouts (<code>tiles</code> with search expanded, <code>stack</code>, and <code>strip</code>).</em></p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./docs/screenshots/en/settings-dark.png">
        <img src="./docs/screenshots/en/settings-light.png" alt="Compact Snippet Palette Next settings list alongside the Save and Cancel snippet editor modal">
      </picture>
      <p align="center"><em>Compact settings list with drag handles and the separate Save / Cancel editor modal.</em></p>
    </td>
  </tr>
</table>

<p align="center"><em>All previews above are rendered in a browser using the repository's real <code>styles.css</code>, real UI classes, standard Obsidian light/dark CSS variables, and synthetic example snippets—not captured inside a live Obsidian app window.</em></p>

---

## Installation

> [!NOTE]
> **Release `1.0.0` vs. current `main`:** The latest tagged GitHub release (`1.0.0`, commit `c715dde`) predates three commits on `main`: text-only labels without icon options (`29de9c4`), first-click focus preservation (`246c1c7`), and avoiding extra trailing newlines (`ab97a83`). Until the next version tag is published, build from `main` (see **Build from source & run verification** below) if you want those updates.

### Setup with an AI Agent (Recommended)

Copy this prompt into your AI Agent (Antigravity, Codex, Cursor, etc.) and replace `<vault-path>` with the vault folder you want to install into:

```text
Follow docs/agent-setup.md in https://github.com/Jaaayden/obsidian-snippet-palette-next to install Snippet Palette Next into my Obsidian vault at "<vault-path>". Back up any existing plugin folder first, never read or overwrite another plugin's data.json, and verify the installed files read-only.
```

Full step-by-step instructions and guardrails live in [docs/agent-setup.md](./docs/agent-setup.md).

### Manual Installation

| Environment | Requirement / Assets | Notes |
| --- | --- | --- |
| Obsidian (Desktop & Mobile) | `1.8.7` or newer (`isDesktopOnly: false`) | Tested in simulated `jsdom`; verify touch behavior on physical mobile devices |
| Release files | `main.js`, `manifest.json`, `styles.css` | Download from [GitHub Releases][releases] (optional: `LICENSE`) |
| Plugin folder | `<vault>/.obsidian/plugins/snippet-palette-next/` | Uses new plugin ID `snippet-palette-next` |

1. Download `main.js`, `manifest.json`, and `styles.css` from the latest [GitHub Release][releases] (or copy them from `dist/` after building from `main`).
2. Place those three files inside `<vault>/.obsidian/plugins/snippet-palette-next/`.
3. Reload Obsidian, open **Settings → Community plugins**, and enable **Snippet Palette Next**.
4. Open the palette using the ribbon icon or **Snippet Palette Next: Open palette** in the Command Palette, then drag its tab to any sidebar or split pane.
5. Open a Markdown note in **editing mode**, then click a snippet label to insert it (or run **Snippet Palette Next: Insert \<title\>** from the Command Palette).

> [!WARNING]
> **Migrating from an earlier plugin:** Snippet Palette Next does **not** automatically read or import legacy `data.json` files on startup. Back up your previous plugin folder and Obsidian config first, then convert your configuration explicitly. Do **not** overwrite `<vault>/.obsidian/plugins/snippet-palette-next/data.json` directly with a legacy `data.json` (unsupported formats trigger a safe read error and refuse to overwrite data).

<details>
<summary><strong>Build from source &amp; run verification</strong></summary>

Requires Node.js `^22.22.2 || ^24.15.0 || >=26.0.0`. CI (`.github/workflows/verify.yml`) tests on `ubuntu-latest` (Node 22, 24, 26), `windows-latest` (Node 24), and `macos-15-intel` (Node 24).

```bash
git clone https://github.com/Jaaayden/obsidian-snippet-palette-next.git
cd obsidian-snippet-palette-next
npm ci
npm run verify
```

Build outputs are written to `dist/` (`main.js`, `manifest.json`, `styles.css`, `LICENSE`). Copy the first three files into `<vault>/.obsidian/plugins/snippet-palette-next/`.

To publish a release (maintainers): update `manifest.json`, `package.json`, and `versions.json` to the same version number, then push a matching Git tag **without** a `v` prefix (for example `1.0.1`). `.github/workflows/release.yml` runs `npm run verify` with `RELEASE_VERSION` checked against the manifest and attaches the four verified files from `dist/`.

</details>

<details>
<summary><strong>Keyboard &amp; pointer controls</strong></summary>

| Context | Control | Action |
| --- | --- | --- |
| Palette search | Click search icon | Show filter input and focus it |
| Palette search | <kbd>Esc</kbd> | Collapse search, clear query, return focus to toggle |
| Settings row handle | Drag (pointer / touch) | Reorder with drop marker and edge auto-scroll (within 35px of container edge); 5px drag threshold |
| Settings row handle | <kbd>Esc</kbd> while dragging | Cancel reorder without saving |
| Settings row handle (focused) | <kbd>↑</kbd> / <kbd>↓</kbd>, <kbd>Home</kbd>, <kbd>End</kbd> | Move snippet earlier, later, first, or last (uses full list anchors even when filtered) |
| Settings row buttons | Chevron up / down | Move snippet one position earlier or later |

</details>

---

## Privacy and Data

- **Local storage only:** Settings and snippets are saved only in `<vault>/.obsidian/plugins/snippet-palette-next/data.json` (`format: 1`, `entries[]`, `preferences.flow`). No default file is written until you explicitly save, delete, reorder, or change layout.
- **Scoped note edits:** The plugin modifies only the target Markdown editor in editing mode when you explicitly click a snippet label or run its insert command.
- **No network or telemetry:** Zero HTTP requests, zero analytics, zero external servers, and zero credentials or API keys required.

---

## FAQ

<details>
<summary><strong>Why does nothing happen when I click a snippet?</strong></summary>

Make sure the target Markdown note is open in **editing mode** (not Reading view). If the snippet body is empty or **Skip duplicates** matches the snippet's first line in the note, Obsidian displays a notice instead of editing the file.

</details>

<details>
<summary><strong>Can I use custom icons on snippet labels?</strong></summary>

No on current `main`. Commit `29de9c4` simplified snippets to text-only labels with color accents and removed icon options. Any legacy icon fields present in converted `data.json` entries are ignored while keeping the rest of your snippet data and layout intact.

</details>

<details>
<summary><strong>What is the one ESLint warning during <code>npm run verify</code>?</strong></summary>

`eslint-plugin-obsidianmd` emits one advisory warning (`obsidianmd/settings-tab/prefer-setting-definitions`) noting that `PalettePreferences` does not implement `getSettingDefinitions()`, which is used by Obsidian 1.13.0+ settings search while this plugin targets `minAppVersion: 1.8.7`. There are 0 errors.

</details>

<details>
<summary><strong>Has mobile support been tested on real phones/tablets?</strong></summary>

`manifest.json` sets `"isDesktopOnly": false`, and automated tests cover pointer/touch scrolling, drag capture, and cancellation inside a simulated `jsdom` environment. Automated tests do not replace hands-on verification on physical iOS or Android devices.

</details>

---

## Contributing

Issues for bug reports and feature ideas are welcome. Pull requests are also welcome—for larger changes, opening an issue first helps keep scope aligned.

Before opening a PR, run the full local check:

```bash
npm ci
npm run verify
```

Please keep test fixtures and screenshots free of private vault data. For implementation history and scope boundaries, read [PROVENANCE.md](./PROVENANCE.md).

---

## Acknowledgements

- **[Ribbon Snippets](https://github.com/mriechers/obsidian-ribbon-snippets)** — Initial feature and workflow inspiration (see [PROVENANCE.md](./PROVENANCE.md)).
- **[Obsidian](https://obsidian.md)** & **[`obsidian` API](https://github.com/obsidianmd/obsidian-api)** (`1.8.7`, MIT) — Runtime plugin API, view/settings primitives, and bundled [Lucide](https://lucide.dev) icons (ISC).
- **Development toolchain (not bundled):** [TypeScript](https://www.typescriptlang.org) (`5.9.3`, Apache-2.0), [esbuild](https://esbuild.github.io) (`0.28.2`, MIT), [ESLint](https://eslint.org) (`9.39.5`, MIT), [`eslint-plugin-obsidianmd`](https://github.com/obsidianmd/eslint-plugin-obsidianmd) (`0.4.2`, MIT), and [jsdom](https://github.com/jsdom/jsdom) (`30.1.3`, MIT).

---

## License

Licensed under the [**MIT + No Capture License (`MITNC-1.1`)**](./LICENSE) (`SPDX-License-Identifier: LicenseRef-MITNC-1.1`, source-available — not OSI Open Source). Anyone except an Excluded Party may freely use, copy, modify, distribute, and use this software commercially, provided copyright, license notices, and Section 2 remain intact; AI labs that train on public works while applying asymmetric research restrictions or VIP gating are excluded from license rights and text-and-data-mining uses. Provided "as is", without warranty.

[badge-release]: https://img.shields.io/github/v/release/Jaaayden/obsidian-snippet-palette-next?label=release
[badge-ci]: https://github.com/Jaaayden/obsidian-snippet-palette-next/actions/workflows/verify.yml/badge.svg
[badge-obsidian]: https://img.shields.io/badge/Obsidian-1.8.7%2B-7c3aed
[badge-platform]: https://img.shields.io/badge/platform-desktop%20%26%20mobile-0f766e
[badge-license]: https://img.shields.io/badge/License-MITNC--1.1-red.svg
[releases]: https://github.com/Jaaayden/obsidian-snippet-palette-next/releases
[workflow-verify]: https://github.com/Jaaayden/obsidian-snippet-palette-next/actions/workflows/verify.yml
[obsidian]: https://obsidian.md
[manifest]: ./manifest.json
