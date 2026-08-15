# 🚀 Installation

Three ways to install: **one-liner** (all platforms), **install.bat** (Windows), or **manual** (Bun/Node). Pick one.

## One-liner (any platform)

```bash
curl -fsSL https://raw.githubusercontent.com/salsabytes/Wakaru/master/install.sh | bash
cd wakaru && bun run start
```

The installer automatically:
- Detects your platform, installs the runtime and dependencies
- Builds the Rust sticker engine (`native/sticker`)
- Keeps Bun on the latest canary (`bun upgrade --canary`) on every re-run

## Windows

Download [`install.bat`](https://raw.githubusercontent.com/salsabytes/Wakaru/master/install.bat) and double-click it (or run it in `cmd`).

It installs Git + Bun (via `winget`), clones the repo, installs dependencies, compiles the sticker engine, and starts the bot.

## Termux (Android)

Runs without root. The installer forces Bun in via `npm install -g bun` (works on aarch64). If that fails, it falls back to Node ≥ 23.6 — TypeScript still runs directly.

> 💡 Keep your phone awake with `termux-wake-lock`.

## Manual (Bun)

```bash
git clone https://github.com/salsabytes/Wakaru.git
cd Wakaru
bun install
bun run build:sticker   # one-time: compile the Rust sticker engine
                        # (on Windows it also ships the MinGW DLLs next to the exe)

bun run start            # scan the QR
bun run start:pairing    # or use a pairing code
```

You need **Bun** (canary) or **Node ≥ 23.6**. No build step — TypeScript runs directly.

## Next steps

1. [Login & Pairing](Login-and-Pairing) — how to connect your WhatsApp
2. [Commands](Commands) — everything the bot can do
3. [Configuration](Configuration) — owners, language, sticker pack
