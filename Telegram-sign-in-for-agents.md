# Telegram sign-in for agents

A coding agent can test the bot from your own Telegram account through [chigwell/telegram-mcp](https://github.com/chigwell/telegram-mcp).

1. Install telegram-mcp from git with a pinned tag.
2. Put `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` from https://my.telegram.org/apps into the `[telegram]` section of your `secrets.toml`.
3. Sign in once, in a regular terminal:

   ```sh
   "$(uv tool dir)/telegram-mcp/bin/python" -I scripts/telegram_session.py --secrets /path/to/secrets.toml
   ```

   Scan the QR code, or add `--phone` to sign in with a code. With two-step verification on, the script asks for your cloud password without echoing it. The `SENTINELA_SECRETS_TOML` environment variable can stand in for `--secrets`.

The session string goes straight into `[telegram] TELEGRAM_SESSION_STRING` and never reaches the screen. If the folder of your `secrets.toml` holds `scripts/secrets.py`, the script then runs `scripts/secrets.py local` there to hand the value on.

The session gives full access to your account. Revoke it in Settings → Devices, where it shows as “Claude Code (sentinela)”.
