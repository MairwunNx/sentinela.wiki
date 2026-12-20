# Detection

While the home is guarded, Sentinela watches and listens to each enabled camera's substream and sends `motion`, `person`, and `sound` events. Disarmed, it decodes nothing. The events reach the [guard](Guard), which keeps them and raises the alarm when their kind is one of the alarm triggers. By default a person is, and neither motion nor sound: add them in `[alarm]` once the thresholds fit your home.

Detection runs in every guarded mode, from the exit delay through the alarm, so an intrusion keeps its trail of events. It reads the substreams from go2rtc's RTSP server, so go2rtc stays the cameras' only client: set `go2rtc.url`, and `go2rtc.rtsp_url` if the RTSP server isn't on port 8554 of the same host.

## Motion

FFmpeg decodes the substream into small grey frames, 5 a second at 320 × 180 by default. Sentinela compares each frame with a slowly learned background, after it matches the frame's brightness and contrast to the background's, so the camera's exposure or a dimmer light moves nothing. A pixel counts as changed past `pixel_threshold`, and only blocks of 8 × 8 pixels where most pixels changed count as motion, so noise in the dark stays quiet.

A zone moves when at least `min_area_percent` of it changes for `frames` frames in a row. The event names the camera, the zone, and the share that moved, such as “3.2 % of zone entry moved”. While the zone keeps moving, the next event comes after `repeat_seconds`.

A change of most of the picture at once (`light_change_percent`), or the whole picture 20 % brighter or darker, is a light switched on or off, or the camera's switch to night vision. Then the detector takes the new picture as its background and sends nothing for `settle_seconds` after the picture calms down. A camera that turns does the same: its new view becomes the background. So does a camera whose stream broke, since a camera that rebooted turns through its self-test.

### Masks and areas

A mask hides a part of the picture from the motion detector: a window onto the street, a TV, a curtain in a draught, the camera's own clock. An area gives a part of the picture to a zone, such as the front door to `entry`, so its motion starts the entry delay instead of the alarm. Each is `[left, top, right, bottom]` in fractions of the picture, from 0 to 1. The rest of the picture belongs to the first of the camera's zones that no area names.

```toml
[[cameras]]
name = "hallway"
address = "192.168.1.20"
zones = ["entry", "hall"]
mask = [[0, 0, 0.36, 0.06]]                    # the Tapo clock in the upper left corner
areas = [{ zone = "entry", rect = [0.4, 0.1, 0.6, 0.65] }]   # the front door; the rest is hall
```

A frame of the substream, `GET /api/cameras/{name}/snapshot?sub=true` in the [web app](Web), shows what the camera sees: measure the rectangles on it.

## People

While the home is guarded, the person detector keeps each camera's substream open in colour, 3 frames a second at 1280 × 720, and remembers the last `window` frames. Motion on a camera hands it those frames and then each new one, and it asks a model who is in the picture until the motion has been gone for `watch_seconds`. No FFmpeg has to start and wait for a key frame, and the frames from just before the motion count too, so the `person` event comes within a second of the motion. A quiet home runs no model at all.

A person in at least `hits` of the last `window` frames, 2 of 4 by default, is a `person` event: “A person, 83 % sure, in 2 of the last 4 frames”. Its zone is the one under the person's feet, so someone at the front door starts the entry delay, and a person whose feet stand under a mask doesn't count. While people stay, the next event comes after `repeat_seconds`. The event carries a still of the frame with a red frame around everyone found, and the alert takes it along: the channels that show photos, such as Telegram, send it with the alarm. The stills stay in `<data_dir>/snapshots` for a week, and those of an incident go to the bucket with it ([Recording](Recording#incident-stills)).

The model is D-FINE-N, trained on COCO, under Apache-2.0. The image builds it while it's built: it downloads the published weights at a pinned revision, checks their SHA-256, and exports them to ONNX with `scripts/export_detector.py`. ONNX Runtime runs it on one thread, and one picture at a time goes through it, so however many cameras move, the detector takes one core at most.

| `input` | A frame on one core of an AMD EPYC Rome | What it finds |
|---|---|---|
| 640 (default) | 0.19 s | People across a living room, 80–84 % sure |
| 416 | 0.08 s | The same people, 67–75 % sure |
| 320 | 0.07 s | Not everyone, about 52 % sure |

At 640 and 3 frames a second, one camera that moves takes about 60 % of a core. Each camera has a model of its own by default, so two cameras that move at once take two cores and neither waits for the other. Each model adds about 100 MB of memory, and each camera adds an FFmpeg of about 50 MB while the home is guarded, on top of the FFmpegs of motion and sound. Give two cameras 1 GB. On a small machine, `parallel = false` keeps one model for all cameras on one core: they take turns, each at about 2.5 frames a second, and the second camera's `person` event comes a few seconds later.

Any detector of the DETR family in ONNX fits: D-FINE, DEIM, or RT-DETR exported from Hugging Face Transformers. It takes `pixel_values`, the picture stretched to a square of `input` pixels with RGB from 0 to 1, and gives `logits` (queries × classes, before the sigmoid) and `pred_boxes` (each query's centre, width, and height, in fractions of the picture). Point `model` at it, `labels` at a text file with one label a line in the order of its classes, and `label` at the one that means a person. With the model or the labelmap missing, Sentinela warns and runs without person detection, and so it does with `detection.motion` off, since the detector waits for motion.

## Sound

FFmpeg hands the substream's audio over as 8 kHz A-law (G.711, the codec of Tapo cameras), and Sentinela decodes it and measures the loudness of each 100 ms in dBFS. The background follows a quieter level within a second or two and a louder one only over about 20 seconds, so a fridge that starts humming becomes the background and a bang doesn't. A window louder than the background by the camera's threshold is a `sound` event: “−31.4 dBFS, 27.0 dB over the background of −58.4 dBFS”.

Each camera's threshold is 20 dB over the background (`sound_threshold_db`) until you confirm a calibration or set your own. Your thresholds live in the database and survive restarts.

## Calibration

A calibration listens to every camera's background for 30 minutes (`calibration_minutes`), in any mode: go2rtc opens the substream for it and closes it after. Run it when the home is as it will be while you're away: empty, the windows as you leave them, the fridge on. For each camera it keeps the median level (the background), the 95th and 99th percentiles, the loudest window, and a suggested threshold: how far the quiet home rose over its background once in a thousand windows, plus 6 dB, within 6–40 dB. The result comes to you as a notification. Nothing changes until you confirm it or set your own.

- In Telegram, `/calibrate` shows each camera's background, threshold, and suggestion with the buttons “🎧 Listen” and “✅ Take the suggestions”. `/calibrate 10` listens for 10 minutes, `/calibrate apply` takes the suggestions, and `/calibrate hallway 25` sets one camera's threshold by hand ([Telegram bot](Telegram-bot)).
- In the [web app](Web) and its API, `POST /api/calibration` starts it, `GET /api/calibration` shows the thresholds and the latest run, and `PUT /api/calibration/thresholds` saves them.
- On the machine itself:

```sh
docker exec sentinela curl -s -X POST -H 'content-type: application/json' -d '{"minutes": 30}' localhost:8080/local/calibration
docker exec sentinela curl -s localhost:8080/local/calibration
docker exec sentinela curl -s -X PUT -H 'content-type: application/json' \
  -d '{"apply": "suggested"}' localhost:8080/local/calibration/thresholds
docker exec sentinela curl -s -X PUT -H 'content-type: application/json' \
  -d '{"thresholds": {"hallway": 18.5, "living": null}}' localhost:8080/local/calibration/thresholds   # null: back to sound_threshold_db
```

Only an admin starts a calibration or changes a threshold, one calibration runs at a time, and the journal records both. A threshold is 3–60 dB.

## Settings

`[detection]` in [Configuration](Configuration) holds every setting, with these defaults:

```toml
[detection]
motion = true                 # watch for motion
sound = true                  # listen for sound
fps = 5                       # frames a second, 1–15
width = 320                   # the grey frames' size
height = 180
pixel_threshold = 25          # of 255: how much a pixel must change
min_area_percent = 0.5        # of a zone: how much must move
frames = 3                    # frames in a row
light_change_percent = 40     # of the picture at once: the light, not motion
settle_seconds = 3            # quiet after a light change or a turn
repeat_seconds = 10           # between two events of one zone, or of one camera's sound
sound_threshold_db = 20       # over the background, until a calibration
calibration_minutes = 30
```

`[people]` sets the person detector:

```toml
[people]
enabled = true
model = "/usr/local/share/sentinela/dfine-n-coco.onnx"   # the image's model
labels = "/usr/local/share/sentinela/coco-labels.txt"    # one label a line, in the model's order
label = "person"
input = 640                   # 160–1280 pixels: the square the model sees
confidence_percent = 50       # how sure the model must be
fps = 3                       # frames a second while something moves, 1–10
width = 1280                  # the frames' and the stills' size
height = 720
hits = 2                      # a person in at least hits
window = 4                    # of the last window frames
watch_seconds = 10            # how long it looks after the motion ends
parallel = true               # a model for each camera, so cameras that move at once don't wait
```

## Resources

The person detector's cost is under [People](#people). Two Tapo cameras at the defaults, with a 1280 × 720 substream at 25 frames a second, take about 7 % of one core of an Apple M4 and about 130 MB of memory: FFmpeg decodes each substream on one thread, and Sentinela compares the frames and measures the sound. Expect two or three times the CPU on an older server core. A larger `width` and `height` or more `fps` cost more, the decoding of the substream costs the most.
