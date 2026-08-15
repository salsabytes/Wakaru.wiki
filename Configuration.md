# ⚙️ Configuration

Two places: a **`config.json`** file (gitignored, at the project root) and **environment variables**.

## config.json

Create `config.json` at the project root (it's gitignored — never committed):

```json
{
  "owners": ["6281234567890"],
  "language": "id",
  "stickerPack": "Wakaru",
  "stickerAuthor": "buatan gweh",
  "updateChannel": "master"
}
```

| Key | Default | Purpose |
|---|---|---|
| `owners` | `[]` | Phone numbers allowed to use owner commands (`.update`). Bare number (`628123...`) or full JID. **Empty list disables owner commands.** |
| `language` | `id` | Bot reply language — `id` (Indonesian) or `en` (English) |
| `stickerPack` | `Wakaru` | Default sticker pack name |
| `stickerAuthor` | `""` | Default sticker author name |
| `updateChannel` | `master` | `master` = follow the branch, `release` = follow the latest release tag |

Notes:

- `owners` accepts bare numbers or full JIDs; entries are matched by number only
- `config.json` is **parsed once per process** — restart the bot to pick up edits
- Switch language live with `.setlang id|en` — it persists back to `config.json`

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `SESSION_DIR` | `sessions` | Folder where the login session is stored |
| `PAIRING_CODE` | — | Set to `1` to log in with a pairing code |
| `IG_SESSIONID` | — | Logged-in IG session cookie for `.instagram` **stories** (use a burner account). See below. |

## Getting IG_SESSIONID (for IG stories)

Stories are the one IG feature that needs a real login:

1. Open `instagram.com` in a browser and log in
2. DevTools → *Application* → *Cookies* → `instagram.com` → copy the `sessionid` cookie value
3. Set it: `export IG_SESSIONID="<your sessionid>"` (or add to your start script)
4. Restart the bot

Without it, stories fall back to snapsave (often down). Reels, posts and carousels work without it.

> ⚠️ Use a **burner account** — the cookie grants the bot access to that account's session.

## Where does the AI chat go through?

The `.ai` brain uses **askgpt5.app** — anonymous, free, no API key, nothing to configure. If its guest session expires it re-registers automatically.
