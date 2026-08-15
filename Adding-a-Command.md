# 🧩 Adding a Command

Commands are **auto-discovered** — drop a file in `src/commands/` and it shows up in `.menu` automatically. No registry edits, no index changes.

## Minimal command

```ts
// src/commands/example/hello.ts
export default {
  name: 'hello',
  desc: 'say hello back',
  aliases: ['halo'],
  cooldown: 5,
  run: async (ctx: CommandContext) => {
    await ctx.reply(`hello, ${ctx.sender}!`)
  },
} satisfies Command
```

That's it. Restart the bot, send `.hello` (or `.halo`).

## Where to put it

The **category comes from the folder name** (first path segment):

```
src/commands/
├── main/          # ai, menu, setlang, update
├── downloader/    # ytmp3, ytmp4, play, tiktok, instagram, facebook, pinterest, x
├── converter/     # sticker
├── group/         # kick, add
└── example/       # your new command → category "example"
```

Helpers that aren't commands (like `main/ai/prompt.ts`) are skipped automatically — a file only registers if it exports a default with `name` + `run`.

## The Command shape

| Field | Required | Purpose |
|---|---|---|
| `name` | ✅ | Canonical command name (lowercased) |
| `desc` | — | Shown in `.menu` |
| `aliases` | — | Extra names that map to `name` |
| `ownerOnly` | — | `true` → only numbers in `config.json` owners |
| `cooldown` | — | Seconds per-user cooldown (downloaders/sticker use 5) |
| `run(ctx)` | ✅ | The handler |

## What you get in `ctx`

`ctx.text` (full text after the command), `ctx.args` (split), `ctx.sender`, `ctx.chat`, `ctx.isGroup`, `ctx.mtype`, `ctx.quoted` (quoted message), `ctx.download()` (quoted media buffer), plus senders: `ctx.reply`, `ctx.sendImage`, `ctx.sendVideo`, `ctx.sendAudio`, `ctx.sendSticker`, `ctx.sendList`, `ctx.sendButtons`, `ctx.react`.

## Media helpers (for downloaders)

```ts
import { requireUrl, sendMedia } from '../../lib/media.ts'
import { downloadTikTok } from '../../lib/scrapers/index.ts'

export default {
  name: 'mydl',
  desc: 'download from my platform',
  cooldown: 5,
  run: async (ctx: CommandContext) => {
    const url = await requireUrl(ctx, 'mydl', '<link>')
    if (!url) return
    const r = await downloadTikTok(url)
    await sendMedia(ctx, r.media.map((m, i) => ({ type: m.type, buf: m.buf, caption: i === 0 ? r.title : undefined })))
  },
} satisfies Command
```

- `requireUrl` replies with a usage message when the link is missing, and adds a ⏳ reaction
- `sendMedia` handles **multi-file routing** automatically — 2+ files in a group chat go to the sender's private chat (with a "sent to your private chat" note), and falls back to the group if the DM fails

## Adding a scraper

`download*(rawUrl)` returns `{ media: { type: 'image' | 'video', buf: Buffer }[], title?: string }`. Export it from `src/lib/scrapers/index.ts` and reuse it from any command — see [Architecture & Scrapers](Architecture).

## Verify

```bash
bun run typecheck
```

Then test live in WhatsApp. Non-trivial scrapers also carry a `SELFTEST` block (`process.env.X_SELFTEST` — run `X_SELFTEST=1 bun src/lib/scrapers/foo.ts`) that asserts parsing logic with fixtures.
