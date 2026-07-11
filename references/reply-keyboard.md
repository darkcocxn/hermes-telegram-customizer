# Reply Keyboard

Use this reference for input-area shortcut panels. A `ReplyKeyboardMarkup` is chat-level state; it is not an inline button row and it is unrelated to Telegram's slash-command menu.

## Default layout

```python
_QUICK_REPLY_KEYBOARD_BUTTONS = (
    ("/usage", "/reset"),
    ("/model", "/status"),
)
```

Keep this layout in one constant near the adapter's other Telegram presentation constants. The command text is sent as an ordinary user message when tapped. Verify that `/model` and `/status` already work in the installed Hermes command dispatcher before adding these buttons.

## Required behavior

- Build `ReplyKeyboardMarkup` with `resize_keyboard=True` and `is_persistent=False`.
- Enable it only for direct messages by default. Do not install chat-level UI in a group unless explicitly requested.
- Install the keyboard once per eligible chat and track only a non-secret chat identifier in the adapter's in-memory state.
- Attach `reply_markup` to the first outgoing message chunk only. Apply the same rule in a Markdown/plain-text fallback path.
- Let the user hide and recall the keyboard through Telegram's client UI. Do not use `ReplyKeyboardRemove` merely to collapse it.

`is_persistent=False` permits hiding but does not prevent an incoming message carrying `reply_markup` from reopening the panel. The key Desktop compatibility rule is to avoid resending unchanged markup on every reply.

## Recommended controls

Use the adapter's existing `extra` settings style. Suitable defaults are:

```yaml
telegram:
  extra:
    quick_reply_keyboard: true
    quick_reply_keyboard_persistent: false
    quick_reply_keyboard_refresh_every_reply: false
```

When the adapter's metadata type supports it, honor these narrow overrides:

- `suppress_reply_keyboard: true` prevents keyboard attachment for one outgoing message.
- `force_reply_keyboard: true` explicitly reinstalls or refreshes the keyboard.

Avoid expanding configuration surface area if an equivalent established setting exists in the installed version.

## Implementation shape

Keep keyboard selection separate from message transport. A helper should answer whether the current send should include markup, without changing how content is chunked:

```python
keyboard_kwargs = self._quick_reply_keyboard_kwargs(chat_id, metadata)
for index, chunk in enumerate(chunks):
    await bot.send_message(
        chat_id=chat_id,
        text=chunk,
        **(keyboard_kwargs if index == 0 else {}),
    )
```

Mark a chat as installed only after the first keyboard-bearing send succeeds. Do not mark it before an API exception, otherwise temporary send failures can permanently suppress the keyboard in the running process.

## Tests and desktop validation

Cover at least:

1. Default DM markup has `/usage`, `/reset`, `/model`, and `/status` in two rows.
2. `is_persistent` defaults to false and keyboard resizing is enabled.
3. Groups and disabled configuration produce no markup.
4. A normal second DM reply does not contain markup.
5. Forced refresh and explicit suppression behave as designed.
6. Only the first chunk contains markup, including Markdown fallback.

On Telegram Desktop, open the keyboard after the first reply, hide it, and trigger two further normal replies. They must not automatically reopen it; the keyboard control must still make it manually available.
