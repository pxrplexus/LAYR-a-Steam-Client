# LAYRS — Project Brief

## What it is

LAYRS is an unofficial Windows companion library for Steam: an independent alternative frontend for browsing, organising and launching games a player already owns.

It is deliberately **not** a replacement for Steam. Steam keeps everything that requires trust and entitlement — accounts, Steam Guard, purchases, downloads, updates, ownership, friends, Workshop, DRM. LAYRS keeps everything that is personal: how the library looks, how it is organised, what the player wrote down about each game, and how a session starts.

The product is the *experience layer* around an existing platform, in the same spirit as third-party chat clients that add themes and layouts without touching the official service.

LAYRS is not affiliated with, endorsed by, or connected to Valve Corporation.

## The problem

Steam's library is functional but rigid:

- One grid density, one visual language, no per-game identity beyond a capsule image.
- Collections exist, but there is no smart filtering by playtime, install state, or arbitrary tags.
- There is no light-weight place for personal notes, mod lists, launch options or "remember to do X".
- Playtime is a single number with no session history a player can inspect.
- Theming the client itself is unsupported or requires unsupported modification.
- Libraries spanning several drives are hard to reason about.

Players who care about their library as a collection end up maintaining spreadsheets, screenshots and notes outside the client.

## The product idea

**LAYRS makes the library feel like the player's own room.**

The signature interaction is per-game context: selecting a game can change the entire interface around it — its accent colour, its theme, its background art, its launch profile and the player's notes — then restore the normal interface when they leave. A library that adapts to what is being played, rather than a fixed shell with interchangeable tiles.

Everything else supports that idea:

| Pillar | What it means in practice |
|---|---|
| **Personal** | Notes, favourites, play profiles, session history — data Steam does not offer. |
| **Expressive** | Themes, per-game accents, custom artwork, adjustable density. |
| **Fast** | Instant local search and keyboard palette; Store discovery loads in small pages without blocking the library. |
| **Honest** | Official launch paths, read-only integration, clear about what it cannot do. |

## Who it is for

- Players with 100+ game libraries who no longer browse by scrolling.
- Players who already customise their setup (wallpaper engine, themes, controller-first setups).
- Players who keep notes about mods, settings and unfinished runs.
- People running libraries across multiple drives who want a single, clear view.

Not for: users wanting free games, account management, region tricks, or automation of Steam itself.

## Principles

1. **Steam owns the account; LAYRS owns the view.** No login, no tokens, no purchases.
2. **Official doors only.** Launch with `steam://rungameid/...`; read manifests read-only.
3. **Local first.** Library and launch work offline; the public Store is optional, anonymous and cached. No telemetry or analytics.
4. **The player's data is portable.** One JSON backup restores everything LAYRS knows.
5. **Never fake depth.** If a feature needs native access, say so and build it in the native layer, not in a screenshot.
6. **Unofficial, visibly so.** The name, icon and copy never imply Valve authorship.

## Scope

### Stage 1 — implemented and build-verified
Library browsing (grid, list, compact), search/sort/filter, collections (manual and smart), game detail pages, per-game themes and accents, artwork replacement, notes, launch profiles, session tracking, seven built-in themes with an editor, theme import/export, settings, backup/restore, command palette, persistent local state, demo library when the desktop shell is absent.

### Stage 2 — native truth
Tauri shell, registry-based Steam discovery, multi-library manifest scan, launches through Steam, SQLite persistence, migration from local storage. The shell is compiled and launched, and the local scan is verified; SQLite and the in-app launch hand-off remain.

### Public Store — implemented
A Store entry in the main navigation provides public Steam discovery, search, sorting/filtering, paged results and detailed game pages with media, reviews, requirements, languages, DLC, news and local-library cross-links. It is discovery only: no login, API key, account ownership check, wishlist write, cart or checkout. **View on Steam** hands commerce to Valve. Startup music and a short launch reveal are included.

### Stage 3 — customisation depth
Saved views, theme packs, per-game profile presets, artwork tools, density presets.

### Stage 4 — platform features
Sandboxed plugins, dashboard widgets, opt-in hardware readings, controller mode, desktop widgets.

### Stage 5 — product quality
Installer, signing, update path, backup scheduling, device matrix, documented limitations.

### Explicit non-goals
Account authentication and Steam Guard · purchasing, wallet, refunds · downloads, updates, verification · ownership/DRM enforcement · friends, chat, matchmaking · Workshop · Steam overlay · achievements and cloud saves · account-linked store actions (wishlist writes, checkout, ownership checks) · trainers, memory editing, FPS overlays · modifying Steam's installation in any way. Public Store discovery is implemented separately and does not add any of these.

## What "success" looks like

Not vanity metrics. Concrete, testable outcomes:

- A player can find and launch any installed game in under three actions from cold start.
- Changing a theme repaints the entire interface instantly, with no restart.
- A game's custom theme, art and notes are still there after a rescan, a reinstall, and an app update.
- A player can export everything LAYRS knows into one file and restore it on another machine.
- Nothing in the app ever asks for a Steam credential.
- Scanning a machine with three library folders produces three correct folders and no crashes.
- An unfamiliar user can tell within ten seconds that this is not official Steam software.

## Risks and how they are handled

| Risk | Handling |
|---|---|
| Valve changes local manifest formats | Treat the parser as best-effort, version it, warn instead of crash, keep a manual "add game" escape hatch in a later stage. |
| Perceived as a Steam mod or DRM tool | Explicit disclaimer, no injection, no binary modification, documented integration boundary. |
| Trademark confusion | Original name, original icon, descriptive use of "Steam" only. |
| Data loss on update | Versioned schema, migrations, one-click backup, never delete unknown data silently. |
| Scope creep into Steam's domain | The in/out table in `FEATURE_SPECIFICATION.md` is authoritative; new ideas go to the roadmap, not the build. |

## Delivery shape

A Tauri 2 desktop app: React 19 + TypeScript frontend, Rust host for filesystem and process work, local persistence. The frontend must remain runnable in a plain browser with demo data so design and UI work never depend on a Rust toolchain — and so reviewers can see the product without building native code.

## Documentation map

| File | Purpose |
|---|---|
| `PROJECT_BRIEF.md` | Why the product exists and what it refuses to be. |
| `FEATURE_SPECIFICATION.md` | Every feature, its stage, status and acceptance criteria. |
| `ARCHITECTURE.md` | Layers, data model, theming contract, persistence plan. |
| `STEAM_INTEGRATION.md` | The exact boundary between LAYRS and Steam. |
| `DEVELOPMENT_ROADMAP.md` | Milestones, checklists, verification. |
| `MASTER_PROMPT.md` | The build prompt: rules, contracts and definition of done. |
