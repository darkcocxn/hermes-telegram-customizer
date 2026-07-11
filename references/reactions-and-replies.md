# Reactions and Reply Presentation

Use this reference for lifecycle reaction emoji and non-content reply presentation.

## Reaction lifecycle

First inspect the installed adapter's reaction API and configuration gate. Preserve its error handling and silently tolerate Telegram messages that cannot receive a reaction.

For the personalized lifecycle requested in the guide, use:

| Lifecycle state | Emoji | Action |
| --- | --- | --- |
| Processing begins | `😘` | Set a reaction on the incoming message. |
| Processing succeeds | `🥰` | Replace the processing reaction. |
| Processing fails | `😭` | Replace the processing reaction. |
| Processing is cancelled | — | Clear the reaction. |

Only use one supported non-premium reaction unless the installed Bot API integration explicitly supports more. Respect the existing `TELEGRAM_REACTIONS` or configuration bridge rather than adding a competing gate.

## Reply presentation

- Apply a requested prefix emoji in one centralized outbound formatting path; do not duplicate it in retries or split chunks.
- Keep presentation separate from message content, command parsing, and keyboard attachment.
- Ensure Markdown fallback emits equivalent content and follows the same reply-keyboard first-chunk rule.
- Test emoji handling with UTF-8 strings rather than byte-oriented length assumptions.

## Verify

Test enabled, disabled, success, failure, cancellation, and reaction-API failure paths. When live verification is authorized, use a normal user message, confirm the processing reaction, then exercise one success and one controlled failure without exposing tokens or chat IDs in logs.
