# AI Agent Setup Guide — Snippet Palette Next

This guide is an executable checklist for AI coding agents installing **Snippet Palette Next** (`snippet-palette-next`) into a user's Obsidian vault.

## Safety Boundaries (Read First)

- Ask the user for the exact target `<vault-path>` if it was not provided. Do **not** scan unrelated folders or personal cloud vaults to guess it.
- Do **not** read, print, upload, or copy the contents of the user's notes or any existing `data.json` file (neither from this plugin nor from any older snippet plugin).
- Do **not** automatically overwrite `<vault-path>/.obsidian/plugins/snippet-palette-next/data.json` with a legacy plugin's `data.json`.
- If `<vault-path>/.obsidian/plugins/snippet-palette-next/` already exists, back it up (preserving `data.json`) before replacing `main.js`, `manifest.json`, and `styles.css`.
- Snippet Palette Next is **not** listed in the Obsidian community plugin directory; remind the user of that status and point to [`../PROVENANCE.md`](../PROVENANCE.md).

## 1. Confirm Prerequisites

1. Verify the target path exists and contains `.obsidian/`:
   ```bash
   test -d "<vault-path>/.obsidian" && echo "OK" || echo "Missing .obsidian directory"
   ```
2. Check whether the user wants:
   - **Latest tagged release** (`1.0.0`, commit `c715dde`) — prebuilt assets on GitHub Releases; note it predates commits `29de9c4` (text-only labels), `246c1c7` (first-click focus preservation), and `ab97a83` (no extra trailing newlines).
   - **Current `main` branch** — requires Node.js `^22.22.2 || ^24.15.0 || >=26.0.0` and `npm ci && npm run verify`.
3. Confirm Obsidian is version `1.8.7` or newer (`minAppVersion` in `manifest.json`).

## 2. Obtain Plugin Files

### Option A — Download Tagged Release Assets

Download `main.js`, `manifest.json`, and `styles.css` from `https://github.com/Jaaayden/obsidian-snippet-palette-next/releases/latest` into a temporary directory (do not write directly over an existing plugin folder yet):

```bash
mkdir -p /tmp/spn-release
gh release download --repo Jaaayden/obsidian-snippet-palette-next \
  --pattern 'main.js' --pattern 'manifest.json' --pattern 'styles.css' \
  --dir /tmp/spn-release --clobber
```

*(If `gh` is unavailable, fetch those three release asset URLs with `curl -fsSL` or instruct the user to download them from the Releases page.)*

### Option B — Build Current `main` from Source

```bash
git clone https://github.com/Jaaayden/obsidian-snippet-palette-next.git /tmp/spn-src
cd /tmp/spn-src
node -v
npm ci
npm run verify
```

Verified files are written to `/tmp/spn-src/dist/` (`main.js`, `manifest.json`, `styles.css`, `LICENSE`).

## 3. Back Up (If Installed) and Copy Files

```bash
TARGET="<vault-path>/.obsidian/plugins/snippet-palette-next"
if [ -d "$TARGET" ]; then
  BACKUP="${TARGET}.bak-$(date +%Y%m%d-%H%M%S)"
  cp -a "$TARGET" "$BACKUP"
  echo "Backed up existing folder to: $BACKUP"
fi
mkdir -p "$TARGET"
cp "<source-dir>/main.js" "<source-dir>/manifest.json" "<source-dir>/styles.css" "$TARGET/"
```

Replace `<source-dir>` with `/tmp/spn-release` (Option A) or `/tmp/spn-src/dist` (Option B). Do **not** touch `$TARGET/data.json` if one already exists.

## 4. Read-Only Verification

```bash
TARGET="<vault-path>/.obsidian/plugins/snippet-palette-next"
ls -la "$TARGET/main.js" "$TARGET/manifest.json" "$TARGET/styles.css"
node -e "const m=require('fs').readFileSync(process.argv[1],'utf8'); const j=JSON.parse(m); console.log({id:j.id, version:j.version, minAppVersion:j.minAppVersion, isDesktopOnly:j.isDesktopOnly});" "$TARGET/manifest.json"
```

Expected output fields:
- `id`: `"snippet-palette-next"`
- `minAppVersion`: `"1.8.7"`
- `isDesktopOnly`: `false`

Clean up temporary download/build folders in `/tmp/` after verification.

## 5. Finish in Obsidian (Manual User Step)

Tell the user to:
1. Reload Obsidian (or restart the app).
2. Open **Settings → Community plugins** and enable **Snippet Palette Next**.
3. Open the panel via the ribbon icon or **Snippet Palette Next: Open palette**, and dock it where preferred.
4. Open a Markdown note in **editing mode** before clicking a snippet label.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Plugin does not appear in Community plugins | Files placed in wrong folder or Obsidian not reloaded | Confirm exact path `<vault>/.obsidian/plugins/snippet-palette-next/manifest.json`, then reload Obsidian |
| Notice says saved palette data could not be read | Incompatible or legacy `data.json` placed in plugin folder | Restore a backup; do not drop a legacy plugin's `data.json` directly into this directory |
| Clicking a snippet shows a notice and inserts nothing | Target note is in Reading view, body is empty, or duplicate check matched line 1 | Switch target note to editing mode, add text, or toggle **Skip duplicates** off |
| `npm run verify` reports 1 ESLint warning | Advisory `obsidianmd/settings-tab/prefer-setting-definitions` for Obsidian 1.13.0+ | Expected while targeting `minAppVersion: 1.8.7`; 0 errors is a pass |
