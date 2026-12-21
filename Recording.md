# Recording

Sentinela records only while the home is guarded: from `ARMING` to `DISARMED`. Disarmed, no stream is pulled and nothing is written.

## What it keeps

Each camera has two streams in go2rtc, `<name>` (the main stream) and `<name>-sub` (the substream). Sentinela reads both as fragmented MP4 straight from go2rtc, H.264 with AAC sound, which go2rtc encodes from the cameras' G.711 by itself, so no FFmpeg runs while recording. It cuts each stream at a key frame into segments of 2–4 seconds.

| Stream | How long it stays |
|---|---|
| Main | `recording.buffer_minutes` (15 by default): a ring buffer, the older minutes go |
| Substream | As long as `storage.budget_gb` allows (30 GB by default) |
| Anything an incident holds | `storage.incident_retention_days` (90 by default), whatever the buffer and the budget say |

An incident holds both streams of every camera from a minute before it to a minute after it. Over the budget, the oldest segments no incident holds go first. Two Tapo C210 take about 0.5 GB an hour on the main stream each and 0.07–0.13 GB on the substream, so 30 GB holds the buffer and about four days of both substreams.

## Where it goes

A segment lands in the upload queue, `queue/` in `storage.data_dir`, and goes to the bucket of `[storage]` within a few seconds. Once the bucket has it, the server's copy goes. The bucket holds:

```text
<camera>/<main|sub>/init/<hash>.mp4             # the stream's init: what a player needs in front of the segments
<camera>/<main|sub>/<YYYY-MM-DD>/<HHMMSS>-<ms>.m4s  # a segment, named by its start in UTC
```

Any S3-compatible bucket works: Cloudflare R2, AWS S3, MinIO, RustFS. [Configuration](Configuration#storage) shows the settings. Without a bucket the segments only wait in the queue, up to its ceiling.

The database keeps an index of every segment: its camera and stream, its start, length, and size, its SHA-256, and the SHA-256 of the camera's segment before it. Change one segment and its hash no longer matches, nor does the next one's link to it. A clip checks each segment against its hash before it hands it out.

## Incident stills

Every picture an incident's alerts showed stays with the incident: the camera's frame that came with the first alert, and each frame in which the [person detector](Detection) drew a frame around someone. A still waits in `queue/stills/` and goes to the same bucket within seconds:

```text
stills/<incident>/<camera>-<ms>.jpg   # a still, named by the moment it was taken
```

The stills live as long as their incident's recordings: `storage.incident_retention_days` after the incident closes, then they leave the bucket and the database together. One still takes 100–200 KB, so they don't count toward `storage.budget_gb`, and the budget never pushes them out. While people stay in view during an alarm, each camera adds a still every `detection.repeat_seconds`, about 50 MB an hour.

When the bucket is out of reach, the stills wait on the server's disk, the web app and the bot show them from there, and they go up by themselves once the bucket answers. Without a bucket they stay on the disk for the same time. The [web app](Web) shows them under each incident, and the bot sends them with “🖼 Incident stills” under the alert ([Telegram bot](Telegram-bot)).

## When the bucket is out of reach

The segments wait in the queue and go up by themselves once the bucket answers again, the oldest first. The queue may take `storage.upload_queue_gb` of the server's disk (5 GB by default). Past that, the oldest waiting segments no incident holds go, so the newest minutes always stay.

Two minutes without an upload, or the first segment lost to the ceiling, send you a warning on every channel: “Recordings can't reach the storage”. Once the uploads go through again, a second message closes it, with how long it lasted and how many segments were lost. `/metrics` shows it too: `sentinela_storage_up`, `sentinela_recording_queue_bytes`, and `sentinela_recording_stored_bytes`.

## A stream that breaks

When go2rtc's stream breaks off, as when the camera reboots or the link drops, the segment up to that moment is kept: it starts with a key frame, so it plays. Sentinela asks go2rtc again every 2 seconds, and the recording goes on in a new segment. The archive shows the gap.

## Stops and restarts

`SIGTERM` closes the segment each stream holds and uploads what fits in the next 8.5 seconds, then the service exits: within 10 seconds, the time `docker stop` grants. Whatever didn't fit waits in the queue for the next start. A start in a guarded mode records again at once.

## Clips and the archive

The web app reads the recordings through the API, signed in, with times in milliseconds since the Unix epoch:

| Request | What it does |
|---|---|
| `GET /api/recordings?camera=hallway&from=…&to=…` | stretches of recording without a break, by camera and stream, over the last day by default and up to 7 days |
| `GET /api/cameras/{name}/clip?from=…&to=…` | one MP4 of the span, up to an hour |
| `GET /api/cameras/{name}/archive.m3u8?from=…&to=…&stream=sub` | an HLS playlist of one stream over up to 6 hours, `sub` by default or `main` |
| `GET /api/recordings/segments/{id}`, `…/{id}/init` | a segment as fragmented MP4, and the init a player needs in front of it |

A clip is the segments as they are, put into a plain MP4 with its index in front, so a player starts before the whole file arrives. Nothing is encoded again. It takes the main stream when that fits in 50 MB, what Telegram takes from a bot, and the substream when it doesn't. `X-Sentinela-Stream` names the one it took, and the journal notes who took the clip.

The archive in the [web app](Web#the-page) plays through the playlist: hls.js in most browsers, Safari's own player on an iPhone or a Mac. Sentinela builds it from the segment index, so it needs no FFmpeg and no copy of the video. A new init after a reconnection, or a gap in the recording, starts a new run with its date, so the player always knows the moment on screen. Each segment comes from the upload queue or the bucket, and one that no longer matches its SHA-256 answers 409. A segment never changes, so the browser keeps it for a day. The journal notes who opened which span, as for a clip.

On the server itself:

```sh
docker exec sentinela curl -s localhost:8080/local/recordings
docker exec sentinela curl -s -X POST -H 'content-type: application/json' \
  -d '{"from": 1797728200000, "to": 1797728260000, "camera": "hallway"}' localhost:8080/local/recordings/pin
```

`/local/recordings/pin` holds a span as an incident would, a minute on each side, for `incident_retention_days`. The camera is optional.

## How much it costs

Measured on the server at night, recording two Tapo C210 with both streams each for ten minutes:

| | CPU, one core | Memory |
|---|---|---|
| Sentinela | 2.8 % on average, at most 5.8 % | 5–12 MB |
| go2rtc | 7.9 % on average, at most 10.5 % | 11–13 MB |

The two cameras sent 1.01 GB an hour: 0.34 and 0.51 GB on the main streams, 0.06 and 0.10 GB on the substreams. The 15-minute buffer holds 0.21 GB, and 30 GB keeps about a week of both substreams.
