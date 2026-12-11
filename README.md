# pi-telegram (fork)

> Fork of [badlogic/pi-telegram](https://github.com/badlogic/pi-telegram) maintained by Rob. Local changes are committed to this repo; see "Fork changes" at the bottom.

![pi-telegram screenshot](screenshot.png)

> Full pi build session: [View the session transcript](https://pi.dev/session/#14acfe07b7844c8abec55ed9fbddc17f), which captures the full pi session in which `pi-telegram` was built.

Telegram DM bridge for pi.

## Install

From git:

```bash
pi install git:github.com/RobWasley/pi-telegram
```

Or for a single run:

```bash
pi -e git:github.com/RobWasley/pi-telegram
```

## Configure

### Telegram

1. Open [@BotFather](https://t.me/BotFather)
2. Run `/newbot`
3. Pick a name and username
4. Copy the bot token

### pi

Start pi, then run:

```bash
/telegram-setup
```

Paste the bot token when prompted.

The extension stores config in:

```text
~/.pi/agent/telegram.json
```

## Connect a pi session

The Telegram bridge is session-local. Connect it only in the pi session that should own the bot:

```bash
/telegram-connect
```

To stop polling in the current session:

```bash
/telegram-disconnect
```

Check status:

```bash
/telegram-status
```

## Pair your Telegram account

After token setup and `/telegram-connect`:

1. Open the DM with your bot in Telegram
2. Send `/start`

The first DM user becomes the allowed Telegram user for the bridge. The extension only accepts messages from that user.

## Usage

Chat with your bot in Telegram DMs.

### Send text

Send any message in the bot DM. It is forwarded into pi with a `[telegram]` prefix.

### Send images and files

Send images, albums, or files in the DM.

The extension:
- downloads them to `~/.pi/agent/tmp/telegram`
- includes local file paths in the prompt
- forwards inbound images as image inputs to pi

### Ask for files back

If you ask pi for a file or generated artifact, pi should call the `telegram_attach` tool. The extension then sends those files with the next Telegram reply.

Examples:
- `summarize this image`
- `read this README and summarize it`
- `write me a markdown file with the plan and send it back`
- `generate a shell script and attach it`

### Stop a run

In Telegram, send:

```text
stop
```

or:

```text
/stop
```

That aborts the active pi turn.

### Queue follow-ups

If you send more Telegram messages while pi is busy, they are queued and processed in order.

## Streaming

The extension streams assistant text previews back to Telegram while pi is generating by sending one message and editing it in place (`editMessageText`) as tokens arrive. The final edit becomes the delivered reply, so there is no separate draft to clean up and no leftover indicator bubble.

## Notes

- Only one pi session should be connected to the bot at a time (a second session triggers a 409 conflict, which the bridge now reports and stops polling on)
- Replies quote-reply your message (only the first chunk of a multi-part reply, to keep it quiet)
- Reaction status on your message: 👀 when it's received and being worked on, 👍 when the reply is delivered (cleared on abort/error)
- Long replies are split below Telegram's 4096 character limit, at paragraph boundaries and never inside fenced code blocks
- Inbound attachments are kept for 7 days, then swept on session start
- Edited Telegram messages are ignored; unauthorised senders get silence, not a reply
- Replies are rendered as Telegram HTML (bold, italic, code blocks, links, headings→bold); if Telegram rejects the HTML the bridge falls back to plain text for the session
- Outbound files are sent via `telegram_attach`

## Fork changes (vs badlogic/pi-telegram)

- Auto-connect on `session_start` when configured (needed for headless resident sessions; also makes `/new` re-attach)
- `/new` command from Telegram (via a `tg-new-session` command wrapper — event contexts have no `newSession`)
- Queued messages acknowledged with position instead of silently queued
- Retries on transient Telegram API failures (429 honours `retry_after`), for both text and attachment uploads, so replies/attachments aren't lost to a blip
- Typing indicator waits out its ~5s TTL before the final reply lands
- Queued messages are no longer stranded after a failed turn or a dispatch failure (failures are announced in chat)
- Markdown rendered as Telegram HTML with plain-text fallback
- Fence-aware long-message splitting
- 409 getUpdates conflict detected and reported instead of retry-looping
- Native Telegram command menu (`setMyCommands` at connect)
- Quote-replies on outgoing messages (with fallback if the quoted message was deleted); quoted-reply context forwarded into the prompt
- `/new` and `/compact` abort an active turn and proceed instead of refusing while busy
- Edited messages ignored; unauthorised senders silently dropped; no auto-pairing via `/help`
- 7-day retention sweep for inbound attachments
- 👀/👍 reaction status on received messages via `setMessageReaction`
- `/status` context line shows exact tokens / window / percent / remaining (via pi's `getContextUsage()`), not just the percentage
- Streaming uses `editMessageText` only. The old `sendMessageDraft` path was removed: its draft was never properly cleared (it passed a non-existent `draft_id` and "cleared" with an empty draft), which left a "…" bubble under delivered replies. The streamed message is also now quote-reply threaded, and long (>4096) replies no longer leave a truncated fragment behind

## License

MIT
