# LAYRS — Development Roadmap

Five stages, each independently reviewable. Do not start a stage before the previous one meets its acceptance criteria. Status reflects the workspace as it stands: the Stage 1 interface is built, the native shell compiles and launches, and the local Steam scan has been exercised.

## Status at a glance

| Stage | Scope | Status |
|---|---|---|
| S1 | Core application and customisation UI | **Implemented** — typecheck, production build and app load verified; interaction checks below remain pending |
| S2 | Native shell, Steam discovery, launches, SQLite | **Shell built and launched** — scan verified (1 library, 5 games); launch hand-off and SQLite pending |
| S3 | Customisation depth and metadata | Not started |
| S4 | Plugins, widgets, controller mode | Not started |
| S5 | Stability and packaging | Not started |

Verification legend: ✅ actually run · 🟡 compiled, not exercised end to end · ⬜ not started.

---

## S1 — Core application

**Goal:** a fast, coherent library client that runs with local data, looks premium, and makes customisation feel native.

### Delivered

- [x] App shell: sidebar, collapsible rail, top bar, global search, content area.
- [x] Hash routing: dashboard, library, game, themes, settings.
- [x] Dashboard: spotlight, recently played, favourites, statistics, notes digest.
- [x] Library: grid / list / compact layouts, tile-size control.
- [x] Search across name, developer, genres, tags.
- [x] Sort by recently played, name, playtime, size.
- [x] Filters: installed only, favourites only.
- [x] Collections: manual membership and smart rules (installed, favourite, min hours, tag).
- [x] Game page: hero, overview, notes, sessions, launch profile, artwork, accent, theme.
- [x] Session tracking with start/stop and derived playtime.
- [x] Seven built-in themes including a light theme.
- [x] Theme editor with live preview, duplication, import/export, deletion.
- [x] Per-game theme and accent applied while the game page is open.
- [x] Artwork replacement from local images with size limits and reset.
- [x] Settings: launch confirmation, session tracking, reduced motion, reset.
- [x] Backup export/import of all app data.
- [x] Command palette with keyboard navigation.
- [x] Persistence with `schemaVersion: 1` and defensive loading.
- [x] Demo library and profiles used when the desktop shell is absent.
- [x] Responsive layout down to the 1100×700 minimum window.

### Acceptance criteria

| Criterion | State |
|---|---|
| `bun run typecheck` passes | ✅ verified |
| `bun run build` passes | ✅ verified (Vite 7.3.8, 60 modules) |
| App loads and is usable with demo data | ✅ dashboard rendered with demo data; not clicked through |
| Theme change repaints without reload | ⬜ exercise in the running app |
| Per-game theme restores on leaving the page | ⬜ exercise in the running app |
| Reload preserves favourites, notes, collections, sessions, artwork | ⬜ exercise in the running app |
| No component imports Tauri or reads localStorage directly | ✅ verified by search (bridge is `src/lib/platform.ts`) |
| Keyboard-only path to launch a game | ⬜ exercise in the running app |

### Known gaps accepted for S1

- No automated tests; verification is typecheck, build and manual exercise.
- Artwork is data-URL based and quota-bound.
- Descriptions/genres are demo data, not Steam data.
- The browser preview still uses demo data; the desktop exe scans Steam on first launch.

---

## S2 — Native shell and Steam integration

**Goal:** replace demo data with the player's real library, and prove the native boundary works.

### Work items

- [x] Rust project scaffold: `Cargo.toml`, `tauri.conf.json`, capabilities, main entry. ✅ compiles to `release/LAYRS.exe`
- [x] Steam root detection through the Windows registry with conventional fallback. ✅ verified
- [x] `libraryfolders.vdf` parsing across multiple libraries. ✅ parser tested; one live library verified
- [x] `appmanifest_*.acf` parsing with per-file error isolation. ✅ parser tested; five local manifests verified
- [x] `launch_game` command using the official URI handler. 🟡 compiled, not exercised from the app
- [x] `reveal_path` command for absolute existing paths. 🟡 compiled, not wired into the UI
- [x] Build the shell on Windows and launch it: `bun run desktop:build`. ✅
- [x] Wire the scan result into the store with a visible mode/status panel. ✅ auto-scan on first desktop launch
- [ ] SQLite layer per `ARCHITECTURE.md` §4 with parameterised statements.
- [ ] One-time lossless migration from localStorage.
- [ ] Scan progress, partial-failure and empty-library states.
- [ ] Manual "add game" escape hatch for libraries the parser cannot read.

### Acceptance criteria

| Criterion | How it is checked |
|---|---|
| Shell builds and opens | Release build (✅ done), then launch `release/LAYRS.exe` (✅ done) |
| Steam found via registry | Run on a machine with Steam installed |
| Three library folders produce three entries | Machine with a second drive or Steam library |
| Installed games show correct name, size, last played | Compare against Steam's own UI |
| Uninstalled game reports correctly | `StateFlags` check |
| Launch starts the game through Steam | Manual, one installed game |
| Missing game fails with a readable message | Manual |
| Disconnected library warns, does not crash | Unplug drive or rename path |
| SQLite survives restart and migration is lossless | Export before/after; compare |
| No writes under the Steam directory | Code review + filesystem timestamps |

### Verification

```bash
bun install
bun run typecheck
bun run build
bun run dev            # UI only, demo data
bun run desktop:build  # release exe at src-tauri/target/release/vapor.exe
bun run desktop:dev    # hot-reloading desktop shell
cargo test --manifest-path src-tauri/Cargo.toml
```

Verified: the release build produced an exe that was copied to and launched from `release/LAYRS.exe`; `cargo test` passes 6/6; the live scan found Steam, one library and five installed games on this machine. Still unverified: the in-app launch hand-off, three-library machines, disconnected libraries, SQLite migration.

---

## S3 — Customisation depth and metadata

**Goal:** make the customisation system a reason to use LAYRS, not a gimmick.

### Work items

- [ ] Saved library views (filter + sort + layout, named, reorderable).
- [ ] Smart-collection rule builder with a proper editor and validation.
- [ ] Theme packs: import several themes atomically with a preview.
- [ ] Per-game logo artwork and focal-point cropping.
- [ ] Layout density presets independent of theme.
- [ ] Animation controls (speed/intensity) respecting reduced motion.
- [x] Public Steam Store discovery: search, sections, filters, paging, detail media/reviews/news/DLC and local-library cross-links. No login or API key.
- [ ] Optional account-linked Steam Web API metadata, only if a future feature needs account data; keep the public Store functional without it.
- [ ] Metadata cache with staleness indicator and "clear cached metadata".
- [ ] Import/export of a single game profile.
- [ ] Better large-library performance: virtualised grid, deferred artwork.

### Acceptance criteria

- A theme pack of three themes imports atomically; a bad file changes nothing and explains why.
- A saved view restores the exact filter, sort and layout after restart.
- Metadata is clearly attributed, cached, and absent-safe without a key or network.
- 2,000-game demo library maintains 60 fps while scrolling.
- Per-game artwork survives a rescan and a reinstall.

---

## S4 — Advanced features

**Goal:** platform features that stay within the supported boundary.

### Work items

- [ ] Plugin host with a declared manifest, version compatibility, enable/disable.
- [ ] Plugin API: read-only library snapshot, launch, filter; no filesystem/shell/IPC/network.
- [ ] Plugin isolation and error boundaries with per-plugin diagnostics.
- [ ] Dashboard widget registry; reorder, resize, persist per profile.
- [ ] Opt-in hardware monitor (CPU, GPU, RAM) using a supported read-only source.
- [ ] Controller mode: fullscreen, focus-driven, every primary action reachable.
- [ ] Desktop widgets: always-on-top notes, clock, now-playing.
- [ ] Automatic session detection **only** if a safe, documented signal exists; otherwise stay manual.
- [ ] Game notes upgrade: checklists, mod lists, pinned reminders.

### Acceptance criteria

- A deliberately broken plugin is isolated and reported; the shell keeps working.
- No plugin can read a file, start a process or make a network request.
- Widget layout persists and degrades gracefully.
- Hardware readings show an explicit unavailable state; no fabricated values.
- Controller-only navigation can reach launch, search, filter and settings.

---

## S5 — Stability and packaging

**Goal:** a build a stranger can install, use, update and remove without surprises.

### Work items

- [ ] Windows installer via Tauri bundling, with icons and metadata.
- [ ] Code signing and a documented update channel.
- [ ] Opt-in crash reporting with a visible, revocable consent step.
- [ ] Scheduled local backups with retention.
- [ ] Device matrix: Windows 10/11, 125–200% scaling, integrated and discrete GPUs.
- [ ] Failure matrix: missing Steam, moved library, deleted game folder, readonly disk, corrupt backup.
- [ ] Accessibility pass: contrast in all themes, focus order, screen-reader labels.
- [ ] README limitations section kept honest; no unsupported claims.
- [ ] Uninstall behaviour documented (what user data remains and where).

### Acceptance criteria

- Clean install → scan → launch works on a fresh Windows VM.
- Restore from backup on a second machine reproduces library profiles, notes, themes and collections.
- Every documented failure has an actionable message, not a stack trace.
- No unsupported claim remains in product copy or docs.

---

## Working agreement

- One stage at a time; new ideas go to the backlog, not the build.
- Every change: typecheck, build, then exercise the affected screen.
- Native changes require a successful desktop build, and scan/launch changes also need an in-app check, before being reported as working.
- Update `FEATURE_SPECIFICATION.md` statuses in the same change that alters them.
- Never mark a checkbox on the basis that the code "should" work.
