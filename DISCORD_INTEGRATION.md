# LAYRS — Discord Hub

The Hub page connects one Discord **bot** that the user owns. It is the only part of LAYRS that talks to a service other than Steam.

## What is allowed

| Action | How |
|---|---|
| Read text channels the bot can see | Discord REST `GET /guilds/{id}/channels`, `GET /channels/{id}/messages` |
| Receive new messages live | Discord Gateway (WebSocket), intents `GUILDS`, `GUILD_MESSAGES`, `DIRECT_MESSAGES`, `MESSAGE_CONTENT` |
| Send a message | Discord REST `POST /channels/{id}/messages` |
| Know which bot is connected | Discord REST `GET /users/@me` |

## What is refused

| Request | Why |
|---|---|
| "Log in as me and read my DMs" | Automating a normal user account (a "self-bot") breaks Discord's rules and can end the account. LAYRS only uses bot tokens. |
| "Read messages in servers the bot was not invited to" | Discord does not permit it, and no permission exists to ask for. |
| "Upload a shared LAYRS bot for everyone" | Every install must act for its own user. A shared token would let one person read another person's servers. |
| "Edit, delete or manage the server" | The Hub is a reader and a sender. Moderation stays in Discord. |
| "Show a Discord password field" | The app never asks for an account password; the bot token is a separate credential the user can reset at any time. |

## Token handling (public-release requirements)

- The token is written to the **Windows Credential Manager** under service `LAYRS`, account `discord-bot-token`, for the current Windows user only.
- It is **never** written to `localStorage`, the JSON backup, logs or crash messages.
- It is sent only to `discord.com` (REST) and `gateway.discord.gg` (WebSocket), inside this process.
- **Disconnect** aborts the gateway task and deletes the saved credential.
- A rejected token (HTTP 401 / gateway 4004) is deleted automatically, so a stale token never stays behind.
- No LAYRS-owned Discord application, client ID or token is shipped. Each install brings its own bot.

## Setup steps shown in the app

1. Discord Developer Portal → **New Application**.
2. **Bot** tab → turn on **Message Content Intent** → copy the token.
3. Invite the bot to a server with **View Channels** and **Send Messages**.
4. Settings → **Discord** → paste the token → **Connect**.

`MESSAGE_CONTENT` is a privileged intent. Without it Discord closes the gateway with code `4014`; the app shows that code with the exact switch to flip.

## Verification status

- `cargo check --release` passes with no warnings.
- The gateway, channels and message flows are compiled and wired. They have **not** been exercised against a live Discord bot in this session, because that needs a bot token from the user.
- Connect, disconnect, unread badge, channel list and sending must be checked with a real token:

```
1. Settings → Discord → Connect      expect: "Connected as <bot name>"
2. Hub → pick server → pick channel  expect: last 50 messages
3. Send a message in Discord         expect: it appears in LAYRS within ~1 s
4. Type in the Hub and press Enter   expect: it appears in Discord
5. Restart LAYRS                     expect: still connected, no token re-entry
6. Disconnect                        expect: credential removed (check Credential Manager)
```

## Limits to keep visible

- The bot only sees channels it has been given access to.
- Attachments show as a count, not as previews.
- Message history is fetched newest-first in pages of 50; older pages are not requested yet.
- DMs: only messages sent directly to the bot are visible, and only if the user shares a server with it.
