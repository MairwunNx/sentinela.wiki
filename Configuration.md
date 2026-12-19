# Configuration

Sentinela reads its settings from three places, each over the one before: the code's defaults, the file `sentinela.toml`, and the environment. Every key is optional, so the service starts without a file, on the defaults and the environment alone.

## Where the file is

Sentinela takes the first of these that exists:

1. the path in `SENTINELA_CONFIG` (a missing file there stops the start),
2. `sentinela.toml` in the working folder,
3. `/etc/sentinela/sentinela.toml`.

Start from [`sentinela.example.toml`](https://github.com/MairwunNx/sentinela/blob/main/sentinela.example.toml): it describes every field. Its first line, `#:schema …`, points your editor (Taplo, Even Better TOML) at the JSON Schema, so you get completion and descriptions as you type.

## The environment

Any key has a variable: `SENTINELA__`, then the path in capitals with a double underscore between the parts. A number picks an item of a list.

```sh
SENTINELA__RECORDING__BUDGET_GB=40
SENTINELA__ARMING__ENTRY_ZONES=entry,hall     # a list as comma-separated text
SENTINELA__CAMERAS__0__ENABLED=false          # the first camera of the file
```

Some variables work under their own names:

| Variable | Sets |
|---|---|
| `SENTINELA_PORT` | `server.port` |
| `CAMERA_USER`, `CAMERA_PASSWORD` | `camera_account.user`, `camera_account.password` |
| `TELEGRAM_BOT_TOKEN` | `telegram.bot_token` |
| `CAMERAS` | the cameras' addresses: `hallway=192.168.1.20,garden=192.168.1.21` |

`CAMERAS` is the same list the [tunnel](Tunnel) reads. A camera the file names gets the address from it and keeps its other fields, and a camera the file lacks joins with the defaults. An empty variable counts as unset.

## References to the environment

Text in the file may take values from the environment, as in docker compose:

| Reference | Gives |
|---|---|
| `${NAME}` | the value, or empty text with a warning in the log |
| `${NAME:-default}` | the value, or `default` when it's unset or empty |
| `${NAME-default}` | the value, or `default` when it's unset |
| `${NAME:?message}` | the value, or stops the start with `message` when it's unset or empty |
| `${NAME?message}` | the value, or stops the start when it's unset |
| `$${` | a literal `${` |

Text that lands where a number or a switch belongs becomes one: `port = "${PORT:-8080}"` is the number 8080.

## Secrets

Keep the bot's token and the cameras' password out of the file: put them in the environment under their own names, or name any variable with `${…}`. The log, the errors, and `sentinela config check` never show a secret's value: the check prints `set …1234` or `unset`, and a password inside a camera's URL becomes `…`.

## Profiles

`[profiles.<name>]` holds tables laid over the rest of the file, and `SENTINELA_PROFILE` picks one. Tables merge key by key, lists replace. A profile can stand on another with `extends`.

```toml
[profiles.prod]
storage = { data_dir = "/data" }

[profiles.away]
extends = "prod"
arming = { exit_delay_seconds = 120 }
```

## Cameras

List as many cameras as you have, each in its own `[[cameras]]` table. A camera that is off, or that doesn't answer, never holds back the others.

```toml
[[cameras]]
name = "hallway"          # lower-case letters, digits, hyphens
address = "192.168.1.20"  # host or IP, :port if not 554
profile = "tapo"          # the default
zones = ["entry"]

[[cameras]]
name = "garage"
profile = "generic"
url = "rtsp://viewer:${GARAGE_PASSWORD}@192.168.1.30:554/live"
sub_url = "rtsp://viewer:${GARAGE_PASSWORD}@192.168.1.30:554/live-low"
enabled = false           # stays in the file, pulls no stream
```

The `tapo` profile builds `rtsp://<user>:<password>@<address>:554/stream1` for the main stream and `/stream2` for the substream from `[camera_account]`. Any other camera gives its full `url` and, if it has one, `sub_url`. A camera's own `user` and `password` win over `[camera_account]`.

## Telegram users

The bot serves a list of people. Each gives a numeric `id` or a `username` (5–32 letters, digits, and underscores, with or without the @), and a role: `admin` arms, disarms, and watches, `viewer` gets the alerts and watches.

```toml
[[telegram.users]]
id = 123456789

[[telegram.users]]
username = "@partner_name"
role = "viewer"
```

## Check it

```sh
sentinela config check     # the file, the profile, every value with its source, then the cameras' streams
sentinela config schema    # the JSON Schema
```

`config check` exits with 1 and the reason when Sentinela wouldn't start. The service itself checks the same way at start: an unknown key, a wrong type, or a value out of range stops it with the field's path, such as `` cameras[1].url: invalid type: integer `5`, expected a string ``. A typo never quietly leaves a default in place.

In the image, run it with `docker exec <container> sentinela config check`.
