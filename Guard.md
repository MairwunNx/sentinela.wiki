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

By default a person and an opened door (a contact sensor) raise the alarm. Motion and sound are only kept as events while the home is guarded, since light, pets, and the street set them off. Choose your own set in [Configuration](Configuration):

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

A pause silences notifications for up to a day, while the guard keeps watching and recording. Disarming ends it.

## The journal

Every change lands in the `audit` table of the [database](Database), with its time and who made it: `bot`, `web`, `system` (a delay ended, someone was seen), or `local`. Starts and stops are there too, with the version, and a start after a crash says the last run didn't stop cleanly.

## Commands on the machine itself

Until the bot and the web app take these commands, the service answers them on `/local/…`, and only to the machine it runs on. A request through a proxy or a published port gets 404.

```sh
docker exec sentinela curl -s localhost:8080/local/mode
docker exec sentinela curl -s -X POST localhost:8080/local/arm
docker exec sentinela curl -s -X POST localhost:8080/local/disarm
docker exec sentinela curl -s -X POST -H 'content-type: application/json' -d '{"minutes": 30}' localhost:8080/local/pause
docker exec sentinela curl -s -X POST -H 'content-type: application/json' \
  -d '{"kind": "person", "camera": "hallway", "zone": "entry"}' localhost:8080/local/events
```

`/local/events` sends an event as a detector would: `kind` is `motion`, `person`, `sound`, `offline`, `online`, or `contact`. Use it to check the whole chain before you leave.

## Metrics

`GET /metrics` answers on its own port, `metrics.port` (9464 by default), in Prometheus' format: the mode, the changes of mode, and the events by kind. Let Prometheus read it inside your Docker network and never publish the port: the metrics show whether anyone is home. The public `/health` only says the service runs and its version.

## Updates and restarts

`docker stop` sends `SIGTERM`: Sentinela stops taking requests, closes what it records, notes a clean stop, and exits within a second. When it starts again, it takes the mode back, starts the streams if the home is guarded, and ends any delay that ran out meanwhile. After an update it sends no message: the journal notes which version each start ran.

The database only grows forward: a release adds tables and columns, and only a later one drops what nobody reads. So the previous release still opens the database after a rollback, and leaves the newer additions untouched.
