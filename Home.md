# Sentinela

Sentinela guards your home with ordinary RTSP cameras. While you're away it pulls their streams to your server, keeps the last hours of recordings, and tells you in Telegram when someone walks in.

## Set it up

- [Configuration](Configuration): one `sentinela.toml` for every setting, the environment over it, and how to check both.
- [Guard](Guard): the modes, the delays, the journal, and the commands that arm and disarm.
- [Tunnel](Tunnel): reach the cameras at home from your server through WireGuard, without opening a port at home.

## Work on it

- [Development](Development): build and run the server, the web app, and the image, and release a version.
- [Telegram sign-in for agents](Telegram-sign-in-for-agents): let a coding agent test the bot from your own Telegram account.
