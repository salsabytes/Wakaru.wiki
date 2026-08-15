# 🔐 Login & Pairing

Wakaru connects to WhatsApp as a linked device. Two ways in: **QR code** (default) or **pairing code** (for phones that can't scan).

## QR code (default)

1. Run the bot — a **QR code** appears in the terminal
2. On your phone: WhatsApp → *Settings → Linked devices → Link a device*
3. Scan. Done.

The session is saved to `sessions/` (or `$SESSION_DIR`) and reused on restart — you don't need to scan again.

## Pairing code (no QR)

Run with:

```bash
bun run start:pairing
# or
PAIRING_CODE=1 bun run start
```

The bot will ask for your **phone number in international format** (e.g. `628123456789` — no leading `+` or `0`), then prints a pairing code. In WhatsApp, enter it under *Settings → Linked devices → Link with phone number instead*.

## Logged out?

The bot detects `loggedOut` and exits with a clear message. **Delete the `sessions/` folder and scan again** — credentials never reach the repo (the folder is gitignored).

## Tips

- **One session per folder** — never run two instances sharing the same `sessions/`; they kick each other (`status 440`, `connectionReplaced`)
- Reconnects are automatic with exponential backoff (3s → 60s max)
- `SESSION_DIR` env var changes where the session lives (default `sessions`)
