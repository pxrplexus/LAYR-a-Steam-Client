# LAYRS — Steam Integration

The boundary between LAYRS and Steam is the most important design decision in the project. This document defines what LAYRS reads, what it launches, and what it must never touch.

## 1. Principle

**Steam is the platform; LAYRS is a lens on it.**

LAYRS has no account system, no entitlement logic and no write access to Steam's installation. Every action that requires trust — signing in, proving ownership, downloading, updating, purchasing, chatting — is handed to the official client or left alone.

```
                 ┌───────────────────────────────┐
  LAYRS reads →  │ libraryfolders.vdf            │  (read-only)
                 │ appmanifest_*.acf             │  (read-only)
                 │ registry: SteamPath           │  (read-only)
                 └───────────────────────────────┘
                 ┌───────────────────────────────┐
  LAYRS launches │ steam://rungameid/<appid>     │  (official URI)
                 └───────────────────────────────┘
                 ┌───────────────────────────────┐
  LAYRS never   │ login, Steam Guard, tokens    │
  touches       │ purchases, wallet, refunds    │
                 │ downloads, updates, DRM       │
                 │ friends, chat, Workshop       │
                 │ config.vdf, localconfig.vdf   │
                 │ Steam binaries and memory     │
                 └───────────────────────────────┘
```

## 2. Supported integration points

### 2.1 `steam://rungameid/<appid>` — implemented (compiled, not exercised end to end)

The official URI handler used by shortcuts, browsers and Steam itself. Steam performs its own entitlement check, update check and DRM handshake. LAYRS receives no result beyond "the OS accepted the request".

Implementation notes:

- Launch with the OS shell handler, not a guessed `steam.exe` path.
- Validate that `appId` is a positive integer before building the URI.
- Treat "no handler registered" as a normal error with a readable message.
- **`steam://rungameid` does not accept launch options.** Any `+set` flags appended to the URI are ignored by Steam. LAYRS therefore stores launch options as a personal *launch profile* and offers a **Copy launch options** action so the player can paste them into Steam → game → Properties → Launch Options. LAYRS never edits `localconfig.vdf` to apply them silently.
- The same limitation applies to environment variables and per-game compatibility overrides; both remain Steam's business.

### 2.2 Library discovery — implemented and verified (read-only)

Read-only discovery in three steps:

1. **Find Steam root.** On Windows, read `HKCU\Software\Valve\Steam\SteamPath`, then `HKCU\Software\WOW6432Node\Valve\Steam\SteamPath`. If the registry is unavailable, check the conventional `C:\Program Files (x86)\Steam` and `C:\Program Files\Steam` paths. If none exists, report "Steam not found" — not an error state that blocks the app.
2. **Read library folders.** Parse `<root>/steamapps/libraryfolders.vdf` (Valve KeyValues text). Each entry has a `path` and, in newer clients, an `apps` map. Some entries are drives that are currently disconnected: keep them, mark them unreachable, and continue.
3. **Read installed manifests.** For each reachable library, enumerate `steamapps/appmanifest_<appid>.acf` and parse: `appid`, `name`, `installdir`, `SizeOnDisk`, `LastPlayed`, `StateFlags`.

Parsing is best-effort and line-oriented enough to survive format drift: unknown keys are ignored, malformed files are skipped with a warning, and a single bad manifest never aborts the scan.

Verified on the development machine: Steam was found through the registry, one library and five installed manifests were read, and there were no warnings. Multi-library and disconnected-drive handling are covered by parser tests but have not been exercised against a second drive.

### 2.3 What local data cannot provide

Local manifests contain no genres, tags, descriptions, developers, publishers, screenshots or playtime totals. A real import therefore has names, install folders, sizes, install state and last-played times only; the rest stays empty until the player opens that app in the public Store detail view. Consequences to keep visible:

- The UI must not imply that descriptions or genres came from Steam.
- Steam's own playtime lives in `userdata/<id>/config/localconfig.vdf`, which LAYRS deliberately does **not** parse or modify — it contains account-linked state and is fragile across client versions.
- LAYRS's playtime is its own: tracked sessions plus any base value the player or a future import supplies.

### 2.4 Public Steam Store — implemented, no account or API key

Layer 3 adds read-only discovery from the same public storefront an anonymous visitor sees. It uses
the public search results, featured categories, app details and news feed, plus the public app page for
tags, reviews and DLC. It never sends cookies, credentials, API keys or account identifiers.

- Hosts are allowlisted (`store.steampowered.com`, `api.steampowered.com`); redirects are re-checked.
- Requests are read-only, spaced and cached. Search is paged at 25 results; nothing is bulk-harvested.
- Missing fields are omitted, never invented.
- **View on Steam** and **Open in Steam client** only hand off to Valve's official destination.
- There is no cart, checkout, payment form, ownership check, Steam login or wishlist write.
- Store availability is not an ownership signal; local-library status is labelled separately.

### 2.5 OpenID — future, optional

Steam OpenID can prove "this is my SteamID" without handing LAYRS a password. If used later, it is only for a display name and public profile link. It is not needed for any Stage 1 or Stage 2 feature, and LAYRS must remain fully usable without linking an account.

## 3. Explicitly unsupported

| Request | Why it is refused |
|---|---|
| "Log into Steam inside the app" | Credentials, Steam Guard and session tokens belong to Valve. Building this invites phishing comparisons and violates the project's hard rules. |
| "Show my games even if not installed" | Requires ownership data; only the Web API (with a key) could supply it, and only for public library data. Not a Stage 1/2 feature. |
| "Apply launch options automatically" | Requires writing `localconfig.vdf`; that is modifying Steam's configuration. The copy-to-clipboard flow is the supported alternative. |
| "Overlay FPS/GPU on games" | Requires injection into another process. Out of scope permanently. |
| "Auto-update games / queue downloads" | Download and update logic is Steam's; no public supported API for it. |
| "Skin the actual Steam client" | Modifies Steam's UI, which the Subscriber Agreement does not permit and which this project exists to avoid. |
| "Import friends / chat" | Social graph and messaging are Steam services; out of scope. |
| "Family sharing / account switching" | Entitlement and account handling; Steam only. |
| "Buy this game in LAYRS" | No checkout, cart, wallet, payment fields or purchase API exists; LAYRS links to the official Steam page. |
| "Check whether I own this game" | Ownership requires an account session. LAYRS shows only the local read-only library and never treats Store visibility as ownership. |

## 4. Scanning algorithm (target behaviour)

```
scan():
  root = registry_steam_path() ?? conventional_path()
  if root is null: return { steamRoot: null, warnings: ["Steam installation not found"] }

  libraryPaths = [root]
  vdf = read(root/steamapps/libraryfolders.vdf)          # read-only
  for each entry in vdf: libraryPaths += entry.path

  games = []
  libraries = []
  for path in unique(libraryPaths):
    if not reachable(path):
      warnings += "Library offline: " + path
      continue
    manifests = glob(path/steamapps/appmanifest_*.acf)
    for manifest in manifests:
      parsed = parse(manifest)   # skip + warn on parse failure
      games += map(parsed)
    libraries += { path, gameCount: manifests.length }

  dedupe games by appId (first library wins)
  sort by name
  return { steamRoot: root, libraries, games, warnings }
```

Mapping details:

| Manifest field | Game field | Notes |
|---|---|---|
| `appid` | `appId`, `id` | `id` is the string form for stable keys. |
| `name` | `name` | Empty names fall back to `App <id>`. |
| `installdir` | `installDir` | Relative folder name only. |
| `SizeOnDisk` | `sizeOnDiskGb` | Bytes → GB, one decimal. |
| `LastPlayed` | `lastPlayed` | Unix seconds → ISO 8601 UTC; `0` means never. |
| `StateFlags` | `installed` | Fully installed bit set; partial downloads reported as not installed. |
| — | `playtimeMinutes` | Always `0` from local data. |
| — | `genres`, `tags`, `description` | Empty until Web API enrichment. |

Unreachable libraries are reported, not dropped silently: a player with an unplugged drive should see why games vanished.

## 5. Launch flow

```
user clicks Play
  → store requests confirmation (default on)
  → platform.launchGame(appId)
      desktop: invoke("launch_game", { appId })
      browser: window.location = "steam://rungameid/<id>"
  → toast: request handed to Steam / failed
  → if session tracking is on: startSession(gameId)
```

LAYRS cannot observe whether the game actually started. A failed Steam update, a missing install, or a cancelled DRM prompt all look identical from the outside. The UI must therefore say **"Launch request sent to Steam"**, never "Game running", unless LAYRS itself started the session and labelled it as tracked, not detected.

Session tracking is manual by design in Stage 1: a session starts on launch and ends when the player stops it. No process scanning, no window-title matching, no memory reads.

## 6. Multi-library and edge cases

| Case | Behaviour |
|---|---|
| Steam installed on another drive | Registry path is authoritative; conventional path is fallback only. |
| Library folder on a disconnected drive | Kept but flagged; games from it are omitted with a warning. |
| Same app installed in two libraries | Deduplicate by `appId`, prefer the first reachable library. |
| Manifest exists, files missing | Still listed from the manifest; launch may fail in Steam, which is Steam's report to make. |
| Steam not installed at all | Demo/manual mode; the app remains usable with imported data. |
| Permission denied on a library | Warning; other libraries still scanned. |
| Proton / Linux prefixes | Not applicable to the Windows-first target; do not add Linux paths speculatively. |
| Non-Steam shortcuts | Not read from `shortcuts.vdf` in Stage 1; possible later as a read-only import. |

## 7. Safety checklist for native work

- [ ] All Steam paths opened with read-only flags.
- [ ] No write, rename or delete call anywhere under a Steam directory.
- [ ] No child process other than the OS URI handler / Explorer.
- [ ] No shell interpolation; arguments passed as discrete values.
- [ ] No reading of credentials, tokens, cookies, `loginusers.vdf` or `config.vdf`.
- [ ] No network call during scan or launch; public Store requests happen only while browsing the Store.
- [ ] No cookies, credentials or API keys in Store requests; only public storefront responses.
- [ ] Failures produce warnings and leave the app usable.
- [ ] Integration code reviewable in one sitting; no obfuscation.

## 8. Legal and product posture

- LAYRS is independent and unaffiliated; the README and About screen say so.
- The product name and icon are original; "Steam" appears only descriptively.
- No Valve assets are bundled; Store artwork is loaded at runtime from Steam's public CDN and remains Valve's.
- No Steam client modification, no injection, no bypassing of Steam's DRM or entitlement checks.
- The project does not encourage users to violate the Steam Subscriber Agreement, and it does not itself tamper with Steam's execution or interface.
- Users are directed to Steam for anything account-related.

This posture is a feature: it is what allows the project to exist as a supported companion rather than an unsupported patch.
