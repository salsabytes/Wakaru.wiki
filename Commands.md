# 📖 Commands

Send `.menu` in WhatsApp for the live list. Every command starts with a dot (`.`), aliases in parentheses.

## 🧠 AI & Utility

| Command | Aliases | What it does |
|---|---|---|
| `.ai <msg>` | — | Agentic chat; runs any command via `@run:`, remembers each sender |
| `.menu` | `.help` | List every command |
| `.setlang <id\|en>` | `.lang`, `.bahasa` | Switch the bot's reply language (Indonesian/English) |
| `.update` | — | Check & apply updates, then restart (owner only) |

## 🎬 Downloaders

| Command | Aliases | What it does |
|---|---|---|
| `.ytmp3 <url>` | `.ytm`, `.music` | Any video link → mp3 audio |
| `.ytmp4 <url>` | `.ytv`, `.video` | Any video link → mp4 video |
| `.play <query>` | `.yt`, `.song` | Search YouTube → pick a result → pick mp3/mp4 |
| `.tiktok <url>` | `.tt`, `.ttdl` | TikTok video, no watermark |
| `.instagram <url>` | `.ig`, `.igdl` | IG reels, videos, photos & carousels, no watermark |
| `.facebook <url>` | `.fb`, `.fbdl` | Facebook video or photos |
| `.pinterest <url\|query>` | `.pin`, `.pins` | Images from a pin link, or a search query |
| `.x <url>` | `.twitter`, `.tw`, `.twdl` | X (Twitter) video or photos, no watermark |

## 🎨 Converter

| Command | Aliases | What it does |
|---|---|---|
| `.sticker` | `.st` | Quoted photo/video → 512×512 webp sticker (optional `.sticker <pack>\|<author>`) |

## 👥 Group (admins/owner only)

| Command | Aliases | What it does |
|---|---|---|
| `.kick @member` | `.tendang`, `.keluarkan` | Kick a member (tag or reply) |
| `.add <number>` | `.tambah` | Add a member by phone number (accepts `+62` with spaces/dashes, multiple at once) |

## Common rules

- **Multi-file results** (IG carousels, Pinterest searches) are sent to your **private chat** to keep groups tidy
- **5-second cooldown** per user on heavy commands (downloaders + sticker)
- **30 MB download cap**
- All commands run in **parallel** (one global slot pool)
- Reply to `.play` results with a number + format (e.g. `1 mp3`) to pick

## Examples

```
.sticker                        → sticker from the quoted photo
.sticker rawr|made by me        → sticker with pack "rawr", author "made by me"
.play nissa sabyan              → search, pick a result, pick mp3/mp4
.pinterest cute cats            → send 10 search images to your private chat
```

## Want a new command?

See [Adding a Command](Adding-a-Command) — drop one file in `src/commands/`, it shows up in `.menu` automatically.
