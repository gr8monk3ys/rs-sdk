---
name: bot-chat
description: Send or read in-game chat and private messages with sdk/chat.ts in observe mode, without taking control from the script that owns the bot. Use when asked to talk in-game, DM a player or watch chat while a script runs.
---

### Chatting Without Taking Control

To talk in-game (or read chat) without disturbing whatever script currently
owns the bot, use the chat CLI — it connects in `observe` mode, which can send
chat (and nothing else) and never pre-empts (or gets pre-empted by) a
controller:

```bash
bun sdk/chat.ts {username} "meet me at the bank"   # send public chat
bun sdk/chat.ts {username} --to {player} "on my way"  # send a private message
bun sdk/chat.ts {username}                          # recent chat
bun sdk/chat.ts {username} --watch                  # tail live
```

Public chat is capped at 400 chars per message; `sdk.say()` auto-splits longer
text into wire-safe chunks.

Private messages (`sdk.dm(name, text)` / `sdk.sendPrivateMessage(name, msg)`)
reach the target anywhere in the world - no friends-list setup needed - and
show up in `getChat()` as type 3 (received) / 6 (sent). The server accepts one
social packet (say or PM) per tick; `dm()` paces its chunks automatically.
