# 🎬 Downloaders

Wakaru resolves media through **pure TypeScript scrapers** — no yt-dlp, no ffmpeg, no Python. Every downloader is one module in `src/lib/scrapers/`, tried in a chain so the fastest/freshest source wins.

Common behavior: all downloads are capped at **30 MB**, heavy commands have a **5 s cooldown**, and **multi-file results** (carousels, searches) are sent to your **private chat**.

## YouTube — `.ytmp3`, `.ytmp4`, `.play`

- `.ytmp3 <url>` / `.ytmp4 <url>` — download audio/video from any video link
- `.play <query>` — search by title, tap a result, pick mp3/mp4 (reply `1 mp3`, `2 mp4`…)
- ytmp3's output is remuxed by the Rust `native/audio` engine to standard M4A — fixes iOS refusing to play AAC-in-fragmented-MP4
- Results render as buttons **and** numbered text, so it works on every client

## TikTok — `.tiktok`

Video without watermark, one-shot POST, real titles.

## Instagram — `.instagram`

Reels, videos, photos and **carousels** (all items), no watermark.

- Uses Instagram's internal GraphQL/web API with an auto-fetched session
- **Stories** need `IG_SESSIONID` — a logged-in session cookie from your own account (use a burner). Without it, stories fall back to snapsave, which is often down; with it, stories work even when snapsave is blocked. See [Configuration](Configuration)

## Facebook — `.facebook`

Videos **and photos** (all photos in a post).

Chain: `fdown` (fastest, HD) → fvidgo API (photos + videos, works from flagged IPs) → fvdownloader (clean JSON, last resort for videos).

## Pinterest — `.pinterest`

Images from a **pin link** or a **search query** (sends up to ~10 results).

## X / Twitter — `.x`

Video (no watermark) and photo posts, resolved via the fxtwitter embed API.

## Adding a platform

Each scraper exports one `download*(rawUrl)` function returning `{ media: {type, buf}[], title? }`. Wire it into a command and it's done — see [Adding a Command](Adding-a-Command) and [Architecture & Scrapers](Architecture).
