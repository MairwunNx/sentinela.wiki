# Guard

Sentinela guards your home in one of five modes. It keeps the mode in its database, so a restart, an update, or a power cut on the server never turns the guard off.

| Mode | What happens |
|---|---|
| `DISARMED` | Nothing is pulled or recorded. Events only reach the log |
| `ARMING` | The exit delay runs: time to leave. The streams already run |
| `ARMED` | An alarm trigger raises the alarm, or the entry delay in an entry zone |
| `ENTRY_DELAY` | Someone came in by the door: time to disarm. An intrusion in another zone cuts it short |
| `ALARM` | Only disarming ends it |

## What raises the alarm

By default a person and an opened door (a contact sensor) raise the alarm. Motion and sound are only kept as events while the home is guarded, since light, pets, and the street set them off: [Detection](Detection) explains how to tune them first. Choose your own set in [Configuration](Configuration):

```toml
[alarm]
triggers = ["person", "contact", "motion"]   # from motion, person, sound, contact
```

The bot and the web app change the set while Sentinela runs, and the choice survives restarts. Until they take it, the machine itself does:

```sh
docker exec sentinela curl -s localhost:8080/local/triggers
docker exec sentinela curl -s -X PUT -H 'content-type: application/json' \
  -d '{"triggers": ["person", "motion"]}' localhost:8080/local/triggers
docker exec sentinela curl -s -X PUT -H 'content-type: application/json' \
  -d '{"triggers": null}' localhost:8080/local/triggers     # back to the config's set
```

The answer says whether the set is `saved` or the `config`'s, and the journal records each change.

## Delays and the pause

`[arming]` in [Configuration](Configuration) sets the delays: `exit_delay_seconds` (60 by default) and `entry_delay_seconds` (30) in the `entry_zones` (`entry` by default). A camera's `zones` say where it looks. With a delay of 0, arming is instant, and so is the alarm.

A pause silences notifications for up to a day, while the guard keeps watching and recording. It never silences a CRITICAL alert: the alarm, a sound with someone moving after it, and a silent home always reach you. Disarming ends it.

## Incidents

While the home is guarded, Sentinela links the events of one window into an incident: each new event joins the incident whose latest event is at most `incidents.window_seconds` old (60 by default), and an intrusion holds its incident open until you disarm. So a person who walks past both cameras is one incident and one alert.

Two rules make sound useful without the noise of the street:

- A sound, and then within `sound_follow_seconds` (30) motion or a person on any camera: someone is inside. It counts as an intrusion whatever the [triggers](#what-raises-the-alarm) say, so the entry delay starts in an entry zone and the alarm anywhere else.
- A sound nobody moved after: a warning with a clip of the camera that heard it, so you listen and decide whether it matters.

Each incident keeps its events, the clips it sent, the stills its alerts showed ([Recording](Recording#incident-stills)), and who pressed “👌 Got it” and who disarmed, with the time. It holds both streams of every camera from a minute before it to a minute after it for `storage.incident_retention_days` ([Recording](Recording)). `GET /api/incidents` and the [web app](Web) list them. An incident closes once the guard is off, or once its window has passed with no intrusion going on.

## The link home

While the home is guarded, Sentinela keeps each camera's main stream and substream open in go2rtc. Disarmed, it lets go2rtc close them, so the cameras stream nowhere. Every 10 seconds it reads when each camera last sent a frame and a sound, and connects to the camera's RTSP port through the tunnel. With `link.router` set, it also pings your router at the tunnel's far end.

- One camera silent for 3 minutes: an `offline` event of high severity, with the camera's name and what failed, the port or the frames. The router alone counts the same.
- Every camera at once, and the router too when it is checked: one `offline` event, CRITICAL, “No link or no power at home”. Without a UPS a power cut takes the cameras and the router down together, and from the outside a cut, a cut cable, and a Wi-Fi jammer look the same. The last frames are on the server by then.
- The link back: an `online` event that says how long it was gone.

Each of them reaches you on every channel too: a lost camera or router as a `warning`, a silent home as `critical`, the return as `info`. The return closes the message about the loss where the channel can edit it. A pause mutes a lost camera or router, but never a silent home: that may be someone who cut the power, and nothing else would tell you.

An outage lasts until a camera proves it's back: its port answers and a new frame comes. Sentinela keeps the outages in its database, so a restart neither repeats the alarm nor ends an outage by mistake. Disarmed, a silent camera is no outage and reaches only the log. `[link]` in [Configuration](Configuration) sets the periods and the router.

You arm with a camera out of reach only on purpose: `/local/arm` answers 409 and names the camera, and `/local/arm?confirm=true` arms without it. The journal notes which cameras were missing.

## The journal

Every change lands in the `audit` table of the [database](Database), with its time and who made it: `bot`, `web`, `system` (a delay ended, someone was seen), or `local`. Starts and stops are there too, with the version, and a start after a crash says the last run didn't stop cleanly.

## Commands on the machine itself

Until the bot and the web app take these commands, the service answers them on `/local/…`, and only to the machine it runs on. A request through a proxy or a published port gets 404.

```sh
docker exec sentinela curl -s localhost:8080/local/mode
docker exec sentinela curl -s -X POST localhost:8080/local/arm
docker exec sentinela curl -s -X POST 'localhost:8080/local/arm?confirm=true'   # arm with a camera out of reach
docker exec sentinela curl -s -X POST localhost:8080/local/disarm
docker exec sentinela curl -s -X POST -H 'content-type: application/json' -d '{"minutes": 30}' localhost:8080/local/pause
docker exec sentinela curl -s -X POST -H 'content-type: application/json' \
  -d '{"kind": "person", "camera": "hallway", "zone": "entry"}' localhost:8080/local/events
```

`/local/recordings` and `/local/recordings/pin` list and hold the recordings: [Recording](Recording#clips-and-the-archive).

`/local/events` sends an event as a detector would: `kind` is `motion`, `person`, `sound`, `offline`, `online`, or `contact`. Use it to check the whole chain before you leave.

## Metrics

`GET /metrics` answers on its own port, `metrics.port` (9464 by default), in Prometheus' format: the mode, the changes of mode, the events by kind, and the link: `sentinela_camera_up`, `sentinela_camera_rtsp_up`, `sentinela_camera_frame_age_seconds`, and `sentinela_camera_sound_age_seconds` for each camera, `sentinela_router_up` and `sentinela_router_round_trip_seconds`, `sentinela_link_lost`, and `sentinela_heartbeat_up`, and the recordings: `sentinela_storage_up`, `sentinela_recording_queue_bytes`, and `sentinela_recording_stored_bytes`. Let Prometheus read it inside your Docker network and never publish the port: the metrics show whether anyone is home. The public `/health` only says the service runs and its version.

## Updates and restarts

`docker stop` sends `SIGTERM`: Sentinela stops taking requests, closes the segment each stream holds and uploads what it can ([Recording](Recording#stops-and-restarts)), notes a clean stop, and exits within 10 seconds, usually within one. The streams stay open in go2rtc over the restart, so no frame is lost. When it starts again, it takes the mode back, opens the streams if the home is guarded, and ends any delay that ran out meanwhile. After an update it sends no message: the journal notes which version each start ran.

The database only grows forward: a release adds tables and columns, and only a later one drops what nobody reads. So the previous release still opens the database after a rollback, and leaves the newer additions untouched.
