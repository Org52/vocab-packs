# Vocab Master — language packs (host on GitHub Pages)

This folder is the **website** that serves downloadable language packs to the app.

```
manifest.json        ← list of available packs
packs/en.json        ← English  (also bundled in the app)
packs/es.json        ← Español
packs/ta.json        ← Tamil
packs/sa.json        ← Sanskrit
packs/te.json        ← Telugu
```

Each pack file is one language: `{ "easy": [ … ], "medium": [ … ], … }`.
`manifest.json` lists every pack with its word count and relative `file` path.

## Publish on GitHub Pages (one time)

1. Create a **public** GitHub repo, e.g. `vocab-packs`.
2. Copy the **contents of this `langpacks-site/` folder** into the repo root
   (so you have `/manifest.json` and `/packs/...` at the top level). Commit & push.
3. Repo **Settings → Pages → Build and deployment → Deploy from a branch →
   Branch: `main`, Folder: `/ (root)` → Save.**
4. After a minute your site is live at:
   `https://YOUR-USERNAME.github.io/vocab-packs/`
   Check it loads: open `https://YOUR-USERNAME.github.io/vocab-packs/manifest.json`.

## Point the app at it

In the app, edit **`app/src/main/java/com/vocabmaster/app/Packs.kt`**:

```kotlin
const val BASE_URL = "https://YOUR-USERNAME.github.io/vocab-packs/"   // must end with /
```

Rebuild. In **Settings → Language packs** the app fetches `manifest.json`, shows each
language, and a **Download** button caches the pack on the device (offline afterwards).

## Add or update a language later — no app rebuild needed

1. Add/replace a file under `packs/` (e.g. `packs/hi.json`).
2. Add (or edit) its entry in `manifest.json` and bump the top-level `version`.
3. Commit & push.

Existing users pick up the new/updated list the next time they open Settings (the app
re-fetches the manifest). They just tap **Download** for the new language.

> Notes: GitHub Pages is HTTPS (required by Android by default). The app falls back to its
> **bundled** `manifest.json` + English pack when offline, so it always works without a network.
