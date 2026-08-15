# 🧠 AI Brain

`.ai` is Wakaru's agentic chat. It answers questions **and** does things — it can run any other command on your behalf.

## How it works

1. You send `.ai <message>`
2. The bot builds a system prompt (with its identity and the live command list) plus your recent chat history with that sender
3. The LLM replies — and if its reply contains `@run:<command>`, the bot **executes that command for real** and feeds the output back to the LLM
4. The final answer is sent to you, and the exchange is saved to memory

## `@run:` — the tool system

The AI can invoke any command by writing a marker in its reply:

```
@run:sticker
@run:kick 628123@x
@run:join https://chat.whatsapp.com/ABC
```

Rules:

- **No self-recursion** — `@run:ai` is denied
- **Owner-only commands** are denied for non-owners (`.update`, etc.)
- Up to **2 tool rounds** per message, so the AI can chain two actions
- The AI reports **real results** (actual titles, durations, sizes) — not a generic "(ok)"

## Memory

- Each `chat:sender` pair gets its own history
- History is saved after every exchange and included in the next prompt
- Old entries expire via TTL to keep prompts small

## The LLM backend

- Chats through **askgpt5.app** — anonymous, free, zero setup, no API key
- Model: `gpt-4o-mini` (fastest verified ~6s)
- On first use it auto-registers a random guest account (valid 24h) and streams the reply
- If the session expires or gets rate-limited, it **re-registers automatically** — nothing to configure
- If the first request fails, it retries once after 1.5s before giving up

## Examples

```
.ai sticker                                → makes a sticker from your quoted photo
.ai kick budi                              → kicks the member tagged/replied
.ai what commands can you run?             → lists from its own system prompt
.ai cari lagu nissa sabyan                 → runs .play for you
```

## Privacy notes

- History is stored **locally**, keyed by chat + sender number
- The system prompt includes your configured identity (from `src/commands/main/ai/prompt.ts`), including a daily-cached contributor list
- `web_search: true` is enabled on the LLM request — the AI can search the web

See also: [Commands](Commands) · [Configuration](Configuration)
