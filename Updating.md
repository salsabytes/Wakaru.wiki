# 🔄 Updating

Two ways to update: the **`.update` command** (from WhatsApp) or the boot-time check.

## `.update` — from WhatsApp

Owner-only. Run `.update` and the bot:

1. **Backs up** `config.json` + `sessions/` to `.backup/`
2. **Pulls** the latest code (or checks out the latest release tag)
3. Reinstalls dependencies
4. Rebuilds the sticker engine (failure only warns — the bot still works)
5. **Typechecks**
6. **Restarts itself** — and exits the old process

On any failure it **rolls back** to the previous commit and restores your config/session.

### Guard rails

- **Dirty tree?** If you have uncommitted local changes, `.update` aborts with "local changes conflict with GitHub" — stash or commit first
- **Already up to date?** It replies "already up to date" and does nothing
- **Auto-restart failed?** It warns you to start manually

## Update channel

`config.json` → `"updateChannel"`:

- `"master"` (default) — follows the `master` branch
- `"release"` — follows the latest `vX.Y.Z` release tag (fetches tags, checks out the newest semver tag)

## Boot-time check

On every start (master channel only), the bot checks for updates and logs when one is available:

```
📦 N update tersedia — jalanin .update
```

It never updates on its own — you run `.update` when you're ready.

## Manual update

Same as any git repo:

```bash
git pull --ff-only
bun install
bun run build:sticker
```
