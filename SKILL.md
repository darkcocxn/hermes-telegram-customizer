---
name: hermes-telegram-customizer
description: Safely customize a Hermes Agent Telegram channel, including DM reply-keyboard commands, reaction emoji, reply presentation, and channel/chat/topic prompts. Use when modifying or diagnosing Hermes Telegram settings, `gateway/platforms/telegram.py`, Telegram reply keyboards, reactions, `channel_prompts`, `dm_topics`, or `group_topics`.
---

# Hermes Telegram Customizer

Customize a live Hermes Telegram integration without causing repetitive Telegram Desktop UI prompts, group-chat noise, or secret leakage. Inspect the actual Hermes checkout and configuration before editing; version-specific code always overrides assumptions in this skill.

## Guardrails

- Confirm that the requested control is a reply keyboard (input-area shortcuts), an inline keyboard (message buttons), or the Bot command menu before changing code.
- Never read back, log, commit, or write Bot tokens, chat IDs, or other secrets. Keep secrets in `.env`; keep behavioral settings in the Hermes configuration.
- Check the working tree and preserve unrelated changes. Do not restart a gateway or modify production configuration without the user's authorization.
- Default reply keyboards to private chats only. Treat a non-positive Telegram chat ID as a group/supergroup unless the installed Hermes adapter establishes a different rule.
- Keep a reply keyboard foldable. Do not attach the same `ReplyKeyboardMarkup` to every reply merely because `is_persistent=False`.

## Workflow

### 1. Map the installed integration

1. Locate the live Hermes checkout, gateway configuration, service command, and relevant tests.
2. Inspect the installed `gateway/platforms/telegram.py` (or version-equivalent adapter), the current `send` path, message chunking, Markdown fallback, reaction handling, and configuration parsing.
3. Establish the current behavior with focused tests and, where authorized, Telegram Desktop observation.
4. Select only the needed capability sections below and load their corresponding reference file.

### 2. Make a scoped change

- For reply-keyboard work, read [references/reply-keyboard.md](references/reply-keyboard.md).
- For reaction or reply-presentation work, read [references/reactions-and-replies.md](references/reactions-and-replies.md).
- For channel, private-chat, group, or topic prompt work, read [references/channel-topic-configuration.md](references/channel-topic-configuration.md).
- Preserve existing adapter conventions for option parsing, metadata, error handling, and test mocks.
- Add or update focused tests alongside behavioral code. Do not hard-code a user-specific chat ID.

### 3. Verify and hand off

1. Run the project's syntax/lint checks and focused Telegram tests.
2. Verify all message-send branches, including message chunking and Markdown fallback.
3. If a restart is authorized, restart only the actual deployed gateway and check status plus recent logs.
4. Perform the applicable Telegram Desktop checks in the references.
5. Report changed files, behavior, validation evidence, remaining manual checks, and any restart that was intentionally not performed.

## Default personalized reply keyboard

Use this layout unless the requester supplies another layout:

```python
(("/usage", "/reset"), ("/model", "/status"))
```

Treat the button text as ordinary user messages. Confirm that the installed Hermes command router supports `/model` and `/status`; registering buttons does not implement missing commands.

Configure the keyboard with `resize_keyboard=True` and `is_persistent=False`. Install it once per eligible DM by default, attach it only to the first chunk of a response, and omit it from later routine replies. Support explicit suppression and refresh only when the adapter's metadata model permits them.

## Completion criteria

- The requested personalization is scoped to the right Telegram UI mechanism and chat type.
- Keyboard behavior does not re-expand on every normal Telegram Desktop reply.
- Group chats remain unaffected by default.
- All relevant send paths and reaction outcomes have test coverage or concrete verification.
- Secrets are absent from diffs, logs, and the handoff.
