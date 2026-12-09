# LAYRS — Architecture

This document describes the implemented Stage 1 architecture and the Stage 2 target. Sections marked **planned** are not built; do not describe them as features.

## 1. Shape of the application

```
┌──────────────────────────────────────────────────────────┐
│  Tauri 2 shell (Windows, WebView2)         [src-tauri/]  │
│  ┌────────────────────────────────────────────────────┐  │
│  │  React 19 + TypeScript UI                         │  │
│  │  components/  pages/  styles/                     │  │
│  └───────────────┬────────────────────────────────────┘  │
│                  │ useStore / actions                    │
│  ┌───────────────▼────────────────────────────────────┐  │
│  │  store/store.ts  (single typed store)             │  │
│  └───────┬───────────────────────────┬────────────────┘  │
│          │                           │                   │
│  ┌───────▼──────────┐    ┌───────────▼────────────────┐  │
│  │ lib/persistence  │    │ lib/platform (IPC bridge)  │  │
│  │ localStorage v1  │    │ detect shell, invoke, http │  │
│  └──────────────────┘    └───────────┬────────────────┘  │
│                                      │ invoke            │
│  ┌───────────────────────────────────▼────────────────┐  │
│  │  Rust commands: scan_steam_library, launch_game,   │  │
│  │  reveal_path                                       │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

Two rules make the rest of this document hold together:

1. **The UI never talks to the OS.** Only `lib/platform.ts` invokes native commands.
2. **The UI never renders persisted bytes directly.** Everything goes through the store, which loads, validates and migrates.

The frontend runs identically in a plain browser (`bun run dev`), where `lib/platform.ts` reports "no desktop shell" and the app uses demo data. That keeps UI work independent of Rust and makes review possible without a native build.

## 2. Directory responsibilities

| Path | Responsibility | Must not |
|---|---|---|
| `src/components/` | Reusable presentation: sidebar, top bar, cards, dialogs, palette, icons. | Import `platform`, `persistence`, or touch Tauri. |
| `src/pages/` | Screen composition and page-level derived data. | Own persistence or launch logic. |
| `src/store/store.ts` | State shape, actions, subscriptions, persistence scheduling. | Import React components or native APIs. |
| `src/themes/` | Theme types, built-in presets, token application, contrast helper. | Contain component styles. |
| `src/game-library/` | Pure query functions: filter, sort, search, smart collections, playtime. | Mutate state. |
| `src/types.ts` | Shared data model, including the typed scan result. | Depend on React or Tauri. |
| `src/lib/platform.ts` | The only IPC/bridge surface. | Contain UI decisions. |
| `src/lib/persistence.ts` | Versioned load/save, validation, backup serialisation. | Know about React. |
| `src/data/` | Demo seed library, collections, profiles. | Be imported by production scan paths. |
| `src-tauri/` | Native scan, launch, path reveal. | Inject, hook, or write to Steam config. |

## 3. State

```ts
AppState = {
  data: PersistedData   // written to storage
  view: View            // { dashboard | library | game(id) | themes | settings }
  search: string
  paletteOpen: boolean
  launchRequest: string | null   // gameId awaiting confirmation
  toasts: Toast[]
}

PersistedData = {
  schemaVersion: 1
  settings: Settings
  library: SteamGame[]
  profiles: Record<gameId, GameProfile>
  collections: Collection[]
  themes: Theme[]            // user themes only; built-ins live in code
  activeSession: { gameId, startedAt } | null
  steam: { root, libraries[], lastScan, warnings[], mode: 'demo' | 'steam' }
}
```

Why this split: the persisted object is the unit of backup, migration and (later) SQLite mapping. Ephemeral UI state must never leak into storage, and storage must never depend on the current screen.

### Derived, not stored

- **Playtime** = imported base minutes + completed session durations + the running session's elapsed time.
- **Smart collection membership** = evaluated on read from the current library and profiles.
- **Search, filter, sort** = pure functions in `game-library/query.ts`.

Storing any of these would create divergence after edits, rescans and imports.

### Mutations

All writes go through named actions (`toggleFavorite`, `updateProfile`, `createCollection`, `saveTheme`, `startSession`, …). The store schedules a debounced persist after each change. Actions are synchronous except `performLaunch`, which awaits the bridge and reports success/failure through a toast.

### Loading and failure

- On boot: read the storage key, verify `schemaVersion`, coerce settings with defaults, then render.
- Missing or corrupt data → fall back to seed data and continue; never block the app with a migration screen in Stage 1.
- Storage write failure (quota, private mode) → toast; app stays usable in memory.

## 4. Persistence

### Stage 1 (implemented)

- Key `vapor.launcher.v1`, JSON, `schemaVersion: 1`.
- The backup file is the same object, so export/import and internal storage share one validator.
- Artwork overrides are stored as data URLs with a size limit; oversized uploads are rejected with a clear message rather than silently dropped.
- Unknown fields in imported backups are preserved where harmless and ignored otherwise.

### Stage 2 (planned, SQLite)

```sql
settings(id INTEGER PRIMARY KEY CHECK (id = 1), json TEXT NOT NULL);
games(app_id INTEGER PRIMARY KEY, payload TEXT NOT NULL, scanned_at TEXT NOT NULL);
game_profiles(app_id INTEGER PRIMARY KEY REFERENCES games(app_id),
              favorite INTEGER NOT NULL DEFAULT 0, notes TEXT NOT NULL DEFAULT '',
              launch_args TEXT NOT NULL DEFAULT '', accent TEXT,
              theme_id TEXT, artwork_cover BLOB, artwork_hero BLOB);
sessions(id TEXT PRIMARY KEY, app_id INTEGER NOT NULL,
         started_at TEXT NOT NULL, ended_at TEXT);
collections(id TEXT PRIMARY KEY, name TEXT NOT NULL, kind TEXT NOT NULL,
            rule TEXT);
collection_games(collection_id TEXT REFERENCES collections(id),
                 app_id INTEGER NOT NULL, PRIMARY KEY(collection_id, app_id));
themes(id TEXT PRIMARY KEY, name TEXT NOT NULL, payload TEXT NOT NULL,
       created_at TEXT NOT NULL);
schema_migrations(version INTEGER PRIMARY KEY, applied_at TEXT NOT NULL);
```

Rules for the migration:

- Import the existing localStorage payload once, into a transaction; keep the JSON export unchanged.
- Artwork moves from data URLs to BLOBs or app-data files; keep a stable public API (`artwork.hero`, `artwork.cover`) so UI code does not change.
- Use parameterised statements only.
- A failed migration must leave the previous data intact and report the failure.

## 5. Theming engine

Themes are plain data:

```ts
interface Theme {
  id: string; name: string; author?: string; description?: string;
  colors: { background, surface, surfaceRaised, border, text, textMuted,
            accent, accentContrast, success, warning, danger: string };
  shape: { radius: number; tileRadius: number };
  effects: { glass: number; glow: number };
  typography: { font: 'sans' | 'mono' | 'serif'; scale: number };
}
```

Application is a single mapping onto document-level CSS custom properties (`--bg`, `--surface`, `--surface-raised`, `--border`, `--text`, `--text-muted`, `--accent`, `--accent-contrast`, `--success`, `--warning`, `--danger`, `--radius`, `--tile-radius`, `--glass`, `--glow`, `--font-ui`) plus a root font size for scale.

Consequences:

- Switching themes is instant and does not re-render component trees.
- Per-game themes work by applying a different theme while that page is mounted and restoring when it unmounts.
- A per-game accent overrides only `--accent` and `--accent-contrast`, with contrast chosen by relative luminance.
- User CSS is impossible by construction: themes can only select from the token set.

Derived colours (hover tints, borders, scrims) use `color-mix()` over tokens, so a theme only defines the primitives.

### Built-in themes

`layrs` (default, graphite/violet), `deep-space` (teal), `ember` (warm orange), `vaporwave` (magenta), `paper` (light), `midnight-gold` (gold, tight radii), `terminal` (mono, green, square). Existing saved theme selections are left untouched.

A light theme is part of the contract: any hard-coded white text or black shadow will be visible there. Test `paper` after UI changes.

### Validation of imported themes

`font` must be one of the three keys (fallback `sans`); `glass`/`glow` clamped to 0..1; radii to 0..28; scale to 0.9..1.15; colours must be hex strings; missing required colours reject the theme. Invalid JSON produces a toast with the reason.

## 6. Native boundary

`src-tauri` exposes exactly three commands (see `STEAM_INTEGRATION.md`). The contracts:

- `scan_steam_library() -> SteamScanResult` — never throws for a missing Steam install; returns `steamRoot: null` with a warning.
- `launch_game({ appId })` — validates the id, opens `steam://rungameid/<id>` through the OS handler, reports failure if no handler exists.
- `reveal_path({ path })` — opens Explorer for an absolute, existing path; rejects quotes and NUL. It is not wired into the UI yet, and it does not currently restrict paths to known libraries.
- `fetch_steam_public({ url })` — reads an allowlisted public Steam Store/API URL anonymously; no cookies, credentials or API key. Cached five minutes and spaced at least 120 ms apart.
- `open_store_url({ url })` — opens only official Steam app/news pages or `steam://store/<app id>` through the OS handler.

No command accepts a shell string. No command reads game memory. No command writes into Steam's directories.

## 7. Security and privacy

- Stage 1/2 library and launch paths make no network calls. Stage 3 Store requests are anonymous, allowlisted public Steam Store/API URLs with no cookies, credentials or API key.
- No credentials, tokens, cookies or `config.vdf` ever enter the app's data model.
- The Store window embeds Steam's public artwork and trailer media. It does not navigate to a remote page inside LAYRS; official links are handed to the OS browser or Steam client.
- Imported JSON is validated and size-bounded before parsing into state.
- Data URLs from user artwork are displayed as CSS backgrounds only, never parsed as HTML.

## 8. Performance targets

| Operation | Target |
|---|---|
| Cold start to interactive (demo library) | < 1.5 s |
| Theme switch repaint | < 16 ms (single style recalculation) |
| Search keystroke to filtered grid, 2,000 games | < 50 ms |
| Library scroll | 60 fps with ~300 rendered covers |
| Persist write | debounced ≥ 250 ms; no layout work |

At larger libraries the grid should virtualise before adding new decoration.

## 9. Known limitations (Stage 1)

- Demo data unless the desktop shell is compiled and run.
- `src-tauri` is compiled and launched on this machine (Rust 1.100 MSVC, Tauri 2.13); the scan is exercised, the launch hand-off is not.
- Playtime from Steam is not imported; sessions tracked by LAYRS are complete within the app only.
- Local manifests provide no genres, descriptions, developers or release years; those fields appear only when the player opens that app in the public Store detail view.
- Launch options cannot be passed through `steam://rungameid`; the app stores them for copying into Steam's Properties dialog.
- Artwork replacement is stored in local storage; very large images will hit quota (limited and reported).
- Frontend verification is typecheck, build and manual exercise; the Rust side has 11 unit/scan tests. The native Store click-through was not automated.

## 10. Decisions worth keeping

| Decision | Reason |
|---|---|
| One store module over a state library | Small app, explicit actions, no dependency. |
| CSS variables over CSS-in-JS | Themes are data; instant switching; no runtime cost per component. |
| localStorage first, SQLite later | Ships the experience before native work; forces a clean data model and migration path. |
| Browser-runnable frontend | UI review without Rust; prevents native coupling from creeping into components. |
| Read-only manifests | Respects the platform, survives client updates, avoids tampering. |
| Launch through `steam://` only | Same path a user takes; no DRM or ownership logic in LAYRS. |
| Demo library in code | Deterministic review data; never presented as the user's real library. |
