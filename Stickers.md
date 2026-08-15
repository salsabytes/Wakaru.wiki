# 🎨 Stickers

`.sticker` turns a quoted photo or video into a WhatsApp sticker — powered by a tiny **Rust sidecar** (`native/sticker`), so no ffmpeg or image libraries are needed.

## Usage

```
.sticker                          → sticker from the quoted photo/video
.sticker <pack>|<author>          → also set the sticker pack name
.sticker rawr|made by me          → example
```

Send it as a reply to a photo/video message, or send the media directly with `.sticker` in the caption.

## How it works

- The media is downloaded, passed to `bin/sticker` (or `bin/sticker.exe` on Windows)
- Output: 512×512 webp, **edge-to-edge with a transparent letterbox** (no cropping)
- Animated input: **24 fps, 7 s cap**
- Size ladder capped at **≤500 KB** so WhatsApp accepts it
- Optional `pack|author` embeds WhatsApp sticker EXIF metadata — the pack name shows in WhatsApp
- Defaults come from `stickerPack` / `stickerAuthor` in `config.json` (see [Configuration](Configuration))

## Requirements

- The engine must be built once: `bun run build:sticker`
- If it's missing, the bot replies "sticker engine not built" — run the build command
- On Windows, `sticker.exe` ships its MinGW DLLs next to the exe (the installer handles this)

## Limits

- Photos and **videos** only — quoted documents/audio won't work
- 30 s processing timeout; 30 MB input cap applies like other commands
