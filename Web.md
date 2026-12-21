# Web

The web app opens two ways: as a site in any browser, and as a Mini App inside Telegram. Both sign in with Telegram, and both let in only the people of [`telegram.users`](Configuration#telegram-users), with the same role: `admin` arms, disarms, pauses, and watches, `viewer` watches and changes nothing. A person listed by `username` signs in once they have pressed Start in the bot, which binds the name to their ID: whoever takes that username later doesn't get in ([Telegram bot](Telegram-bot#a-username-binds-once)).

Without a sign-in the site shows the sign-in page for every path and nothing else: no script of the app, no API answer but 401.

## The page

The page is made for a phone first: you may open it in a hurry, so everything that matters sits on the first screen.

- **The guard.** One switch between “I'm home” and “Guarded”. While the exit delay runs, it counts down the time left to leave and lets you cancel. When someone comes in through an entry zone, it counts down the time left to disarm, and an alarm turns the card red with what raised it. An admin can also mute the notifications for 15 or 60 minutes.
- **Link and storage.** How many cameras answer, the tunnel's latency (the router's round trip, when [`link.router`](Configuration) is set), and how much of the bucket's budget the recordings take, with what still waits for the upload.
- **Cameras.** Each one plays live, muted until you tap **Sound**. **SD** plays the substream, lighter on a slow link, and **HD** the main stream. **⛶** in the corner fills the screen with the camera, its buttons kept, and **✕** or Esc brings it back. Inside Telegram the Mini App takes the whole phone screen for it. On a camera that turns, an admin holds an arrow over the picture to turn it. A camera out of reach shows “No link”, and arming asks you to confirm first.
- **Archive.** A camera's recordings over a day, as a line from midnight to midnight: blue where it recorded, red marks above for incidents, and gaps where the home wasn't guarded. Tap the line to play from that moment, with sound. **1 h** and **10 min** zoom in around what plays, ‹ and › move along the day, and the date picks another day. The clock under the picture shows when it was recorded, **−1 min** and **+1 min** jump, and **Download 5 min** saves an MP4 from that moment. **SD** plays the substream, kept as long as the budget allows, and **HD** the main stream, kept for 15 minutes and around incidents. `/archive` in the bot opens the Mini App right on it.
- **What raises the alarm.** An admin switches the person, motion, sound, and entry-sensor triggers, the same setting as in the bot.
- **Sound calibration.** Shows each camera's background, peak, and suggested threshold from the latest [calibration](Detection), starts a new one, and lets an admin apply the suggestions or set a threshold by hand.
- **Incidents.** The newest first, each with what happened, camera by camera, who took the alarm and who disarmed. A row of stills shows what the alerts saw: tap one to see it large and download it. The clips the alerts carried play again, and a clip of every camera from half a minute before it to its end plays or downloads too.

A viewer sees all of it and changes nothing. A tab in the background stops its live video, so go2rtc lets the cameras go.

Inside Telegram the page takes Telegram's colours and fills the screen.

## Language

The page speaks English, Spanish, and Russian. It starts in the language of your entry in [`telegram.users`](Configuration#telegram-users), or in `notify.language` when the entry names none. Pick another in the corner of the page: Sentinela keeps your choice and opens the page in it on every device. The choice touches only the web app: the bot's alerts and answers keep the language of the config.

A refusal of the API, such as “the guard is off already”, comes in all three languages, so the page shows it in yours.

## Sign in from the Mini App

Inside Telegram the sign-in needs no click. Telegram hands the Mini App its launch data, signed with the bot's token, and Sentinela checks the signature and that Telegram signed it no longer than `web.init_data_max_age_seconds` ago (an hour by default). The bot's token is all it needs.

Telegram Web runs a Mini App in a frame of its own site, where browsers keep no cookie for Sentinela. Open the Mini App from the Telegram app on your phone or computer instead: the sign-in page says so when it happens.

## Sign in from a browser

In a browser the button leads to Telegram's own sign-in page (Telegram Login with OpenID Connect). Telegram asks you to confirm in the app, then sends the browser back with a code, and Sentinela trades it for an `id_token` signed with Telegram's keys. It needs three things:

1. `web.public_url`: the address people open, such as `https://sec.example.com`.
2. Open the [@BotFather Mini App](https://t.me/botfather?startapp) (the chat menu has no such item), pick your bot, then **Login Widget**: add `https://sec.example.com` and `https://sec.example.com/api/auth/telegram/callback` to the allowed URLs. Keep the signing algorithm at RS256 under **Advanced**.
3. The **Client Secret** that BotFather shows there, in `TELEGRAM_LOGIN_SECRET`. The client ID is your bot's number, the part of its token before the colon.

Without all three only the Mini App signs in, and the button explains why.

## Sessions

A sign-in lasts `web.session_days` (30 by default). The browser holds a random token in an HttpOnly, Secure, SameSite=Lax cookie, and the database keeps only its SHA-256, so a copy of the database opens no session. Take someone off `telegram.users` and restart: their sessions stop at the next request. A changed role applies at the next request too.

The API refuses a request that another site's page started. Each change (POST, PUT) also needs the `X-CSRF-Token` header with the token from `GET /api/me`. Sign-in attempts are limited to 10 a minute from one address and 60 a minute in all, then the answer is 429.

Behind a proxy every visitor seems to come from the proxy's address. Name the header that carries the real one in `web.client_ip_header`, such as `CF-Connecting-IP` behind Cloudflare, but only when nobody can reach Sentinela around the proxy: a visitor can set any header.

## Live video

The browser watches a camera through Sentinela: MSE over a WebSocket, which passes through Cloudflare Tunnel where WebRTC doesn't. Sentinela checks the session, opens the stream in go2rtc, and passes the fragments of MP4 on, so go2rtc stays unpublished. Set `go2rtc.url` to its API, `http://wg:1984` in the stack of `deploy/compose.yaml`.

Live video and snapshots work in any mode, for `admin` and `viewer` alike. go2rtc dials a camera only while someone watches, so a disarmed home streams nowhere when nobody looks, and nothing is recorded until you arm. The journal notes each look with the camera and the person.

## Turning a camera

An admin turns a camera that has `ptz` on, in any mode, while watching it live. Sentinela speaks ONVIF to the camera, port 2020 on a Tapo, through the tunnel. A step turns about 12° left or right, or 10° up or down, on a Tapo C210, then stops by itself. A move turns as long as the button stays pressed: the web app repeats it every half second and sends the stop only after the last move, and a move that nobody repeats stops after 1.5 seconds, so a lost connection never leaves the camera spinning. A stop ends it at once.

Each turn tells the detectors that the view changed, so they drop the background they learned and the turn itself raises no alarm. The journal notes each step and each move with the camera, the direction, the person, and whether the bot or the web app asked. A camera that doesn't answer, or refuses its account, gets you a 503 with the reason within a few seconds.

## API

Every path but the sign-in needs a session. Times are milliseconds since the Unix epoch.

| Request | Who | What it does |
|---|---|---|
| `POST /api/auth/mini-app` `{"init_data": "…"}` | anyone | signs in with the Mini App's launch data |
| `GET /api/auth/telegram` | anyone | starts the sign-in in a browser |
| `GET /api/auth/telegram/callback` | Telegram | finishes it |
| `POST /api/auth/sign-out` | signed in | ends the session |
| `GET /api/me` | signed in | who you are, your role, your language, and the CSRF token |
| `PUT /api/me/language` `{"language": "es"}` | signed in | keeps your language: `en`, `es`, or `ru` |
| `GET /api/mode` | signed in | the guard's mode, its delays, and the pause |
| `POST /api/mode/arm`, `POST /api/mode/disarm` | admin | arms or disarms |
| `POST /api/mode/pause` `{"minutes": 30}` | admin | silences the alerts, 0 ends the pause |
| `GET /api/triggers`, `PUT /api/triggers` `{"triggers": ["person"]}` | signed in, admin to change | what raises the alarm ([Guard](Guard)) |
| `GET /api/status` | signed in | each camera's link: whether its RTSP port answers, the age of its last frame and sound, since when it is lost. The router's round trip in milliseconds, whether the whole home is silent, and the bytes in the bucket and in the upload queue against their limits |
| `GET /api/cameras` | signed in | the cameras: name, zones, on or off, whether they turn |
| `GET /api/cameras/{name}/snapshot?sub=true` | signed in | a JPEG of the main stream, or of the substream |
| `GET /api/cameras/{name}/live?sub=true` | signed in | a WebSocket: send `{"type":"mse","value":"avc,mp4a"}`, get the MIME type, then MP4 |
| `POST /api/cameras/{name}/turn/step` `{"direction": "left"}` | admin | a short turn: `left`, `right`, `up`, or `down`. 204 once it stopped |
| `POST /api/cameras/{name}/turn/move` `{"direction": "left"}` | admin | turns for 1.5 s, repeat it to keep turning |
| `POST /api/cameras/{name}/turn/stop` | admin | stops the turn |
| `GET /api/incidents?before=…&limit=20` | signed in | incidents, newest first, each with its clips and its `stills`: `id`, `camera`, `at` |
| `GET /api/stills/{id}` | signed in | the JPEG of an incident's still ([Recording](Recording#incident-stills)) |
| `GET /api/calibration` | signed in | each camera's sound threshold and the latest calibration ([Detection](Detection)) |
| `POST /api/calibration` `{"minutes": 30}` | admin | starts a calibration, the body is optional |
| `PUT /api/calibration/thresholds` `{"thresholds": {"hallway": 18.5}}` or `{"apply": "suggested"}` | admin | saves the thresholds, `null` goes back to the config's |
| `GET /api/recordings?camera=…&from=…&to=…` | signed in | what was recorded, as stretches without a break ([Recording](Recording)) |
| `GET /api/cameras/{name}/clip?from=…&to=…` | signed in | an MP4 of the span, up to 50 MB ([Recording](Recording#clips-and-the-archive)) |
| `GET /api/cameras/{name}/archive.m3u8?from=…&to=…&stream=sub` | signed in | an HLS playlist of the recording, up to 6 hours ([Recording](Recording#clips-and-the-archive)) |
| `GET /api/recordings/segments/{id}`, `…/{id}/init` | signed in | a recorded segment and its init, for the playlist |

An error answers with `{"error": "…"}`. A refusal a person reads adds `"texts": {"en": "…", "es": "…", "ru": "…"}`.
