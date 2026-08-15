# 🏗️ Architecture & Scrapers

One codebase, three runtimes: **Bun** on desktop, **Bun or Node ≥ 23.6** on Termux. TypeScript runs directly — no build step.

## Runtime & stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | **Bun** (canary) · Node ≥ 23.6 fallback | TypeScript runs directly — no build step, no `tsx` |
| WhatsApp protocol | **Baileys** | The battle-tested Web API client |
| Sticker engine | **Rust sidecar** (`native/sticker`) | 512×512 webp, animated support, all codecs compiled in |
| Audio remux | **Rust sidecar** (`native/audio`) | M4A remux for iOS compatibility (ytmp3) |
| Scrapers | **Pure TypeScript** | No yt-dlp / ffmpeg / Python — nothing to maintain |
| Logging | **pino** | Fast, structured, prettified |
| CI | **GitHub Actions** | Real installs on Ubuntu, macOS, Windows + simulated Termux |

## Source layout

```
src/
├── index.ts                 # entry: boot + signal handling
├── socket.ts                # Baileys connection lifecycle (reconnect, QR, pairing)
├── handlers/
│   └── messages.ts          # upsert → drop rules → dispatch
├── commands/
│   ├── index.ts             # auto-discovery: walks folders, registers name/aliases/category
│   ├── main/                # ai/ (prompt, tools, exchange), menu, setlang, update
│   ├── downloader/          # ytmp3, ytmp4, play, tiktok, instagram, facebook, pinterest, x
│   ├── converter/sticker.ts
│   └── group/               # kick, add
└── lib/
    ├── scrapers/            # one module per platform + shared http helpers
    ├── queue.ts             # global slot pool + per-user cooldown
    ├── serialize.ts         # WAMessage → flat SerializedMessage (incl. tap parsing)
    ├── sender.ts            # reply/audio/video/sticker/react/list/buttons
    ├── media.ts             # requireUrl, sendMedia (multi-file routing), duration/size sniffing
    ├── llm.ts               # askgpt5 streaming client (anonymous, auto re-register)
    ├── aiHistory.ts         # per chat:sender memory with TTL
    ├── updater.ts           # .update: backup → pull → build → typecheck → rollback
    └── config · lang · logger · store · factory · buttons
```

## Command dispatch flow

1. `handlers/messages.ts` receives `messages.upsert`, applies drop rules, serializes
2. `commands/index.ts` resolves the command (name or alias) — commands are **lazy-loaded** on first use
3. The command's `run(ctx)` executes — heavy ones go through `queue.ts` (one global slot pool, per-user cooldown)
4. Senders in `lib/sender.ts` push the reply/media back to WhatsApp

## Scrapers — one module per platform

Each scraper in `lib/scrapers/` exports a `download*(rawUrl)` returning `{ media: {type, buf}[], title? }`, plus shared HTTP helpers (`lib/scrapers/http.ts`): a `curl` wrapper and `fetchBuffer`.

Strategy per platform (fastest first, chained fallbacks):

- **YouTube** — ytmp3/ytmp4 via one-shot fetch; `.play` searches via the YouTube API, two-stage pick
- **TikTok** — one-shot POST, no watermark
- **Instagram** — internal GraphQL/web API with an auto-fetched session; carousels download all items with a total-size cap; stories need `IG_SESSIONID`
- **Facebook** — fdown (HD) → fvidgo signed API (photos + videos, works from flagged IPs) → fvdownloader JSON
- **Pinterest** — pin link or search query → images
- **X/Twitter** — fxtwitter embed API (video + photos)

### Scraper conventions

- Fallbacks are chained with try/catch — a dead service degrades to the next
- Each scraper validates the URL shape before scraping
- Media is buffered in memory, capped at 30 MB
- Non-trivial parsers carry a `SELFTEST` block (`X_SELFTEST=1 bun src/lib/scrapers/x.ts`) asserting fixture parsing — the lazy, framework-free test approach

## Concurrency & limits

- One **global slot pool** — every command runs in parallel, no per-command flags
- **Per-user cooldown** (5 s) on heavy commands
- **30 MB download cap** (lower peak RAM)
- Media metadata (duration, size) sniffed from buffers — no ffprobe

## Adding a scraper

See [Adding a Command](Adding-a-Command) — the scraper + command pattern is the same for every platform.
