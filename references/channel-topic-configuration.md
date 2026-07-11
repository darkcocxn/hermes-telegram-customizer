# Channel, Chat, and Topic Configuration

Use this reference for behavior that differs by Telegram channel, DM, group, or topic.

## Configuration boundaries

- Store behavioral configuration in the Hermes config file; store credentials only in `.env` or the deployment secret store.
- Inspect the installed configuration schema before adding keys. Common configuration areas can include `channel_prompts`, `dm_topics`, and `group_topics`, but names and precedence are version-specific.
- Preserve the distinction between a private chat, a group, a channel, and a topic/thread. Do not derive behavior solely from the display name.
- Limit reply keyboards to DMs by default. Scope prompt or skill changes to the narrowest requested channel/topic selector.

## Change procedure

1. Locate and back up the exact non-secret configuration section through version control or the deployment's existing mechanism.
2. Identify precedence among global, channel, chat, and topic settings from source/tests.
3. Add the smallest selector and prompt/skill binding that meets the request.
4. Confirm whether the gateway reloads configuration dynamically. Restart only with authorization.
5. Start a new session or use the installed reset procedure when a skill/tool visibility change requires it.

## Verify

Validate the intended chat/topic and one nearby non-target chat/topic. Confirm routing, prompt selection, tool/skill visibility, and absence of a reply keyboard in groups unless explicitly enabled. Inspect gateway status and recent logs after any authorized deployment action.
