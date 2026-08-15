# 🔧 Troubleshooting

## Login & connection

### I got logged out

The bot exits with `you've been logged out`. Delete the `sessions/` folder and scan the QR again. Credentials never reach the repo — the folder is gitignored.

### The bot keeps reconnecting

Reconnects are automatic with exponential backoff (3s → 60s max), usually caused by network blips. If it loops forever:
- Check your internet connection
- Make sure only **one** instance is using the same `sessions/` folder — two instances kick each other (`status 440`, `connectionReplaced`)
- WhatsApp sometimes flags new devices; re-link after a while

### QR doesn't appear

If you set `PAIRING_CODE=1` or run `start:pairing`, the bot asks for a phone number instead of showing a QR. Unset it to go back to QR.

## Termux

### Keep the phone awake

```bash
termux-wake-lock
```

### Bun install fails on Termux

The installer forces Bun via `npm install -g bun` (works on aarch64) and keeps it on the latest canary. If it ever fails, the installer falls back to **Node ≥ 23.6**, which runs the TypeScript directly.

### `npm install` fails on `sharp`

`sharp` (a peer of baileys) has no Android prebuilt — npm would try to compile libvips from source and fail the whole install. The repo's `.npmrc` sets `omit=peer`, so installs go through. Trade-off: baileys' link-preview thumbnails don't work; media features use the Rust sidecar instead.

## Downloaders

### `.facebook` fails / is slow

`.facebook` relies on the **system `curl`** — it works on Windows and with Bun. On some Linux hosts the fdown challenge may block it; the chain falls back to fvidgo/fvdownloader. Posting links to private/group content fails by design — the bot can't see them.

### `.instagram` stories fail

Stories need `IG_SESSIONID` (a logged-in session cookie). Without it they fall back to snapsave, which is often down. See [Configuration](Configuration).

### "download failed" / media is missing

Mostly the platform changed something or blocked the datacenter IP. Each scraper has fallbacks, but they're best-effort — retry later, or try the same link on another platform.

### Media over 30 MB

Downloads are capped at 30 MB to keep peak RAM low. Long videos may exceed it and fail — that's by design.

## Stickers

### "sticker engine not built"

Run once: `bun run build:sticker`. On Windows the build also ships the MinGW DLLs next to `sticker.exe`.

### Sticker fails for a specific media

Videos >7 s are capped, animated input is re-encoded at 24 fps, and output is limited to ≤500 KB. Very large inputs may time out (30 s limit).

## Updates

### `.update` says "local changes conflict"

You have uncommitted changes. Stash or commit them first, then run `.update` again.

### `.update` failed

It rolled back automatically and restored your `config.json` + `sessions/` — your data is safe. Check the error message; network or git auth issues are the usual cause.

## Other

### Command replies "owner only 🔒"

Owner commands (`.update`) are locked to numbers in `config.json` → `"owners"`. An empty list disables owner commands entirely. See [Configuration](Configuration).

### Bot replies in the wrong language

`.setlang id|en` switches it live and persists to `config.json`.
