# Telegram bot

The bot is how Sentinela reaches you and how you run it from your phone. Each home runs its own bot: you create it in @BotFather, and Sentinela reads its token from `TELEGRAM_BOT_TOKEN`. The bot reads updates by long polling, so no port opens.

## Set it up

1. In @BotFather send `/newbot`, give it a name and a username, and keep the token it shows.
2. Put the token in `TELEGRAM_BOT_TOKEN` and list the people in `[[telegram.users]]` ([Configuration](Configuration)):

   ```toml
   [[telegram.users]]
   id = 123456789            # your numeric Telegram ID
   language = "ru"           # en, es, or ru: the default until you choose with /language

   [[telegram.users]]
   username = "partner_name" # or a username: it binds to the ID at the first /start
   role = "viewer"           # admin by default
   min_severity = "warning"
   ```

3. Each person opens the bot and presses **Start**. Telegram lets a bot write only to those who wrote to it first: until then the person can't get alerts. `/status` and the log at every start name who hasn't pressed it yet.
4. Optional: `web.public_url` turns on the menu button, `/live`, and `/archive`, which open the [web app](Web) inside Telegram. Without it, `/live` lists the steps to get an address.

At its start Sentinela sets the command menu in English, Spanish, and Russian and, with `web.public_url`, the menu button that opens the web app.

## A username binds once

A user listed by `username` binds to the ID of the first person who writes to the bot under that name, and the first admin gets “@name is bound as ID …”. The database keeps the ID, so a new username changes nothing. Somebody who takes the old username later is a stranger.

A stranger gets a refusal, and the journal (`audit`, action `stranger`) and the log record the attempt.

## The keyboard and the commands

After `/start` a keyboard stays under the chat: 🛡 Arm, 🔓 Disarm, 📊 Status, 📸 Snapshots, 🔇 Pause 15 min, 📺 Live, 🌐 Language, ❓ Help. `/help` brings it back and lists every command:

| Command | Does | Who |
|---|---|---|
| `/status` | The mode, the pause, and who can't get alerts, with buttons for the next step | everyone |
| `/arm` | Arms after the exit delay. A camera out of reach stops it with “⚠️ Arm anyway” | admin |
| `/disarm` | Disarms | admin |
| `/snap [camera]` | A full-size picture of every camera, in albums of up to 10, then a row per camera: take it again or turn it | everyone |
| `/clip [camera] [minutes]` | The last 1–10 minutes of a camera's recording as a video with sound, 1 minute of the first camera by default | everyone |
| `/live` | Opens the web app on the live video | everyone |
| `/archive` | Opens the web app on the archive of the recordings | everyone |
| `/mute [minutes]` | Pauses alerts, 15 minutes by default, `/mute 0` ends the pause | admin |
| `/triggers` | What raises the alarm, with a switch for each: a person, motion, sound, an entry sensor | admin |
| `/calibrate` | Each camera's background, threshold, and suggestion, with “🎧 Listen” and “✅ Take the suggestions” ([Detection](Detection)) | everyone sees, admin changes |
| `/calibrate <minutes>`, `/calibrate apply`, `/calibrate <camera> <dB>` | Listen now, take the suggestions, or set one threshold by hand | admin |
| `/tone` | A siren to set as this chat's notification sound | everyone |
| `/language` | Your language, saved in the database | everyone |

The arrows under a picture turn a camera that has `ptz` one step, and the new picture takes the old one's place in the same message. Under an album the new picture comes as a message of its own. The journal records each turn, snapshot, and clip with the actor `bot` and your Telegram ID.

## Alerts

An intrusion's alert comes with a picture of the camera that saw it and the buttons “✅ It's me – disarm”, “🔇 Pause for 15 min”, “📸 Snapshots”, and “🖼 Incident stills”. The last sends what the incident's alerts showed so far as one album, each still captioned with its camera and time in UTC: the camera's frame of the first alert and every frame the person detector drew around someone. More than 10 stills come as the first and the latest 9, and the web app shows them all ([Recording](Recording#incident-stills)). When that camera has `ptz`, its arrows follow in one row: each press turns it a step and puts the new picture in place of the old one, the alert's text and buttons kept. Clips of the incident follow as messages of their own, with sound and the same buttons but no arrows ([Notifications](Notifications#incidents-and-their-clips)). While the intrusion goes on, each new trigger rewrites the same message with the latest one and the count, instead of a new message.

The alarm adds “👌 Got it”. Until somebody presses it, the alarm comes again every 30 seconds as a new message, so the phone rings again, at most 10 times. Each reminder says that “👌 Got it” stops them, and the tenth says it is the last: the alarm itself goes on until someone disarms. The reminders carry no arrows, since they carry no picture. The first press from any listed person stops the repeats for everyone and rewrites the message with who took it. A later press answers who took it already.

The buttons name their intrusion: a press under an alert that is over, after a disarm or under an older alarm, does nothing and says so. Each button works for a day, and its key lives in the database, so a restart keeps it working. A restart does stop the repeats of an alarm nobody took.

## Do Not Disturb

A bot can't break through Do Not Disturb. Send `/tone`, tap the file, and choose “Save for notifications”. Then in the chat's profile open Notifications → Sound and pick it: an alarm in this chat rings as a siren.
