# Notifications

Sentinela tells you what happens through channels: Telegram and webhooks today, more later. Every channel gets the same alert, and each recipient reads it in their own language, English, Spanish, or Russian.

## What you get

| Severity | When |
|---|---|
| `info` | The exit delay is over and the guard is on, or a lost camera or the link home is back. Telegram delivers it without a sound |
| `warning` | Someone came in through an entry zone: time to disarm. Or one camera or the router went silent |
| `critical` | The alarm, or every camera went silent at once: no link or no power at home |

An alert about an intrusion carries two buttons: “✅ It's me – disarm” and “🔇 Pause for 15 min”. A channel without buttons, such as a webhook, gets a link to the web app for each instead. While a [pause](Guard) runs, alerts stay in the log, except a silent home: the [link home](Guard#the-link-home) is no false alarm of a detector.

Alerts of one incident belong together. When the entry delay ends in the alarm, the alarm comes as a new message, so your phone rings. A later alert of the same or a lower severity rewrites the incident's first message where the channel can edit it.

## Who gets what

Each recipient names their language and the least severe alerts they want. A recipient without a language gets `notify.language`, English by default.

```toml
[[telegram.users]]
id = 123456789
language = "ru"              # en, es, or ru
min_severity = "info"        # info, warning, or critical

[notify]
language = "en"
web_url = "https://sentinela.example.com"   # where a channel without buttons links its actions
```

Only users with an `id` get alerts for now. A user given by `username` joins once the bot learns the ID.

## Telegram

Set the bot's token in `TELEGRAM_BOT_TOKEN` and list the people in `[[telegram.users]]` ([Configuration](Configuration)). The bot reads commands by long polling, so no port opens. It answers only the users in the list:

| Command | Does |
|---|---|
| `/status` | Says the mode and the pause |
| `/arm` | Arms, after the exit delay |
| `/disarm` | Disarms |
| `/mute [minutes]` | Pauses alerts, 15 minutes by default, `/mute 0` ends the pause |
| `/calibrate [minutes]` | Listens to the background for the sound thresholds, 30 minutes by default ([Detection](Detection)) |
| `/calibrate apply` | Takes the latest calibration's suggested thresholds |

A `viewer` gets the alerts and `/status`, and only an `admin` changes the guard or calibrates. A stranger gets a refusal, and the log records the attempt. The buttons and the commands run the same actions as the web app and `/local/…`, and the journal records them with the actor `bot`.

Each button is signed and works for a day. The key lives in the database, so a button sent before a restart or an update still works after it.

## Webhooks

A webhook receives each alert as a POST of JSON. One block per webhook is enough:

```toml
[[notify.webhooks]]
name = "home-assistant"                               # lower-case letters, digits, hyphens
url = "https://ha.example.com/api/webhook/sentinela"
token = "${HA_WEBHOOK_TOKEN:-}"                       # optional: sent as Authorization: Bearer …
language = "es"
min_severity = "warning"
```

The body:

```json
{
  "source": "sentinela",
  "event": "notify",
  "severity": "warning",
  "language": "en",
  "title": "Someone came in",
  "text": "hallway/entry. Disarm within 30 s, or the alarm starts.",
  "incident": "intrusion-1797723502517",
  "at": 1797723502517,
  "actions": [
    { "action": "disarm", "label": "✅ It's me – disarm", "url": "https://sentinela.example.com/action?token=…" },
    { "action": "mute", "label": "🔇 Pause for 15 min", "url": "https://sentinela.example.com/action?token=…" }
  ],
  "media": []
}
```

`at` is in milliseconds since the Unix epoch. `url` of an action is `null` without `notify.web_url`. Answer with any 2xx. A 5xx, a 408, a 429, or no answer makes Sentinela try again, other answers don't.

## When a channel fails

Each channel and recipient gets its own delivery. A failure waits 1, 2, 4, 8, then 16 seconds between six attempts, or as long as the channel asks, and the other channels never wait for it. Every delivery, sent or failed, lands in the `deliveries` table of the [database](Database) with its channel, the number of attempts, and the error.

## A new channel

A channel is an adapter in `src/shared/infra/notify/<channel>/` that implements `Notifier` and states what it can do: photos, video and their size, buttons, edits, two-way commands. Add its block to the config and its line in `src/app/container.rs`. No feature changes.
