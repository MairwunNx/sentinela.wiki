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
SENTINELA__STORAGE__BUDGET_GB=40
SENTINELA__ARMING__ENTRY_ZONES=entry,hall     # a list as comma-separated text
SENTINELA__CAMERAS__0__ENABLED=false          # the first camera of the file
```

Some variables work under their own names:

| Variable | Sets |
|---|---|
| `SENTINELA_PORT` | `server.port` |
| `CAMERA_USER`, `CAMERA_PASSWORD` | `camera_account.user`, `camera_account.password` |
| `TELEGRAM_BOT_TOKEN` | `telegram.bot_token` |
| `TELEGRAM_LOGIN_SECRET` | `telegram.login_secret` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | `storage.access_key_id`, `storage.secret_access_key` |
| `DATABASE_URL`, `DATABASE_PASSWORD` | `database.url`, `database.password` |
| `HEARTBEAT_URL` | `link.heartbeat_url` |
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

Keep the bot's token, its login secret, the cameras' password, the bucket's keys, and the database's password out of the file: put them in the environment under their own names, or name any variable with `${…}`. The log, the errors, and `sentinela config check` never show a secret's value: the check prints `set …1234` or `unset`, and a password inside a camera's URL becomes `…`.

## Profiles

`[profiles.<name>]` holds tables laid over the rest of the file, and `SENTINELA_PROFILE` picks one. Tables merge key by key, lists replace. A profile can stand on another with `extends`.

```toml
[profiles.prod]
storage = { data_dir = "/data" }

[profiles.away]
extends = "prod"
arming = { exit_delay_seconds = 120 }
```

## Storage

Sentinela keeps its database on the server, in `storage.data_dir`, and the video in an S3-compatible bucket: Cloudflare R2, MinIO, or AWS S3. The server's disk holds only the segments waiting for the upload, at most `upload_queue_gb` (5 GB by default).

```toml
[storage]
endpoint = "https://<account>.r2.cloudflarestorage.com"
bucket = "sentinela-video"
region = "auto"                 # auto for R2
budget_gb = 30                  # the bucket's space for recordings
incident_retention_days = 90    # how long an incident's recordings and stills stay
```

The keys come from `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. When the budget runs out, the oldest segments no incident holds go first.

## Alarm triggers

`alarm.triggers` lists what raises the alarm while the home is guarded: `person` and `contact` by default, `motion` and `sound` when you add them. [Guard](Guard) shows how to change the set while Sentinela runs.

## Incidents

How events link into [incidents](Guard#incidents), and the rules of sound:

```toml
[incidents]
window_seconds = 60         # 10–600: how long after its latest event an incident takes new ones
sound_follow_seconds = 30   # 5–300: motion or a person this soon after a sound makes it an intrusion
sound_clip_seconds = 10     # 4–60: the clip of a sound alone, half before it and half after
alarm_clip_seconds = 20     # 10–120: each camera's clip of an intrusion, 5 s of it before the start
```

## Database

SQLite in `storage.data_dir` needs no settings. For PostgreSQL or MySQL, set the URL and keep the password in `DATABASE_PASSWORD`:

```toml
[database]
url = "postgres://sentinela@db.example.com:5432/sentinela"   # empty: sentinela.db in data_dir
snapshot_hours = 6    # SQLite only: a copy to the bucket, 0 turns it off
snapshot_keep = 28    # how many copies the bucket keeps
```

[Database](Database) explains the volume, the snapshots, and how to restore one.

## Link

`[link]` sets how Sentinela watches the way to your home, and `go2rtc.url` where it opens the streams. [Guard](Guard) explains what it does with what it sees.

```toml
[link]
check_seconds = 10                    # how often each camera and the router are checked
lost_seconds = 180                    # silence before a camera or the router counts as lost
# router = "10.77.0.2"                # optional: the router's tunnel address, pinged too. Left out: only the cameras are checked
heartbeat_seconds = 60                # how often HEARTBEAT_URL is called
```

`lost_seconds` must cover at least two checks, so one late answer never counts as a lost link. The cameras alone are enough to tell a silent home. Set `router` only when its firewall lets a ping in from the tunnel ([Tunnel](Tunnel) shows the line), and leave it out when you can't add that rule, for example when another tool writes the router's config. `HEARTBEAT_URL` is a URL Sentinela calls while it runs, such as a [healthchecks.io](https://healthchecks.io) check: when the calls stop, that service warns you, even if the whole server is gone. Keep it in the environment, since anyone with the URL can ping it.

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
ptz = false               # it doesn't turn: no arrows in the bot and the web app
```

The `tapo` profile builds `rtsp://<user>:<password>@<address>:554/stream1` for the main stream and `/stream2` for the substream from `[camera_account]`. Any other camera gives its full `url` and, if it has one, `sub_url`. A camera's own `user` and `password` win over `[camera_account]`. `ptz` says whether the camera turns, so the bot and the web app show the arrows: Tapo cameras do by default, others don't. `mask` hides parts of the picture from the motion detector, and `areas` give parts of it to a zone: [Detection](Detection) shows both.

## Detection

`[detection]` sets the motion and sound detectors that run while the home is guarded, and `go2rtc.rtsp_url` where they read the substreams: the host of `go2rtc.url` with port 8554 by default. `[people]` sets the person detector, which motion wakes: the model, its labelmap, how sure it must be, and how many frames must show a person. [Detection](Detection) lists every setting and explains the calibration of the sound thresholds.

A camera turns through its ONVIF service on the same host and with the same account: port 2020 on a Tapo, 80 on any other camera, or the port in `onvif_port`. Behind the tunnel the router has to let that port through too ([Tunnel](Tunnel)). How the turns work: [Web](Web#turning-a-camera).

## Telegram users

The bot serves a list of people. Each gives a numeric `id` or a `username` (5–32 letters, digits, and underscores, with or without the @), and a role: `admin` arms, disarms, and watches, `viewer` gets the alerts and watches. `language` (`en`, `es`, or `ru`) and `min_severity` (`info`, `warning`, or `critical`) choose how the alerts come: [Notifications](Notifications) explains them, with `[notify]` and the webhooks. A `username` binds to its ID when the person first presses Start in the bot, and each person can change their language with `/language`: [Telegram bot](Telegram-bot).

```toml
[[telegram.users]]
id = 123456789
language = "ru"

[[telegram.users]]
username = "@partner_name"
role = "viewer"
```

## Web

`[web]` sets up the sign-in to the [web app](Web), `[go2rtc]` where its live video comes from.

```toml
[web]
public_url = "https://sec.example.com"   # the sign-in in a browser needs it, and TELEGRAM_LOGIN_SECRET. The bot's /live and /archive open it
session_days = 30                        # 1–365
init_data_max_age_seconds = 3600         # 60–86400: how old the Mini App's launch data may be
client_ip_header = "CF-Connecting-IP"    # only behind a proxy nobody can get around

[go2rtc]
url = "http://wg:1984"                   # empty: no live video, no snapshots, and no streams while guarded
```

The people of `telegram.users` sign in with their roles, so the web app needs no list of its own.

## Check it

```sh
sentinela config check     # the file, the profile, every value with its source, then the cameras' streams
sentinela config schema    # the JSON Schema
```

`config check` exits with 1 and the reason when Sentinela wouldn't start. The service itself checks the same way at start: an unknown key, a wrong type, or a value out of range stops it with the field's path, such as `` cameras[1].url: invalid type: integer `5`, expected a string ``. A typo never quietly leaves a default in place.

In the image, run it with `docker exec <container> sentinela config check`.
