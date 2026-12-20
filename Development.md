# Development

Sentinela is one Rust binary that serves the API and the web app. The web app is Svelte 5 on Vite and Bun, and a release binary embeds its build.

## Run it

1. Build the web app: `cd web && bun install && bun run build`.
2. Run the server: `cargo run`. The build downloads ONNX Runtime for the person detector once and links it in: Linux needs g++, macOS the Xcode command line tools. It listens on port 8080, and `SENTINELA_PORT` changes it. For more settings, copy `sentinela.example.toml` to `sentinela.toml` (git ignores it): [Configuration](Configuration) explains every source, and `cargo run -- config check` shows what the server would run with.
3. Check it: `curl localhost:8080/health` answers `{"status":"ok","version":"0.1.0"}`. Every other path serves the web app.

The server keeps its database in `data/sentinela.db` (`storage.data_dir`) and serves `/metrics` on port 9464. [Guard](Guard) lists the `/local/…` commands that arm, disarm, and send events by hand.

During UI work, run `bun run dev` in `web/`: Vite serves the app on port 5173 and passes the API on to port 8080.

## Build the image

`docker build -t sentinela .` builds the web app, then the person detector's model from its checked weights, then the server, then a Debian slim image with FFmpeg and the model. The image runs as user 10001, keeps its data in `/data`, and checks `/health` every 30 seconds.

## Before you commit

- Rust: `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings`.
- Web app: `bun run check` in `web/`.

CI runs the same checks on every push and pull request, builds the image, and waits for `/health` to answer. Then `scripts/smoke.sh` runs the image with go2rtc, a test camera made of FFmpeg's test picture and a tone, and an S3-compatible bucket: it arms, waits for the first segment in the bucket, stops with `SIGTERM`, and first opens the database with the last release. Run it yourself after `docker build -t sentinela .`: `scripts/smoke.sh sentinela`.

## Release a version

1. Set the version in `Cargo.toml` and run `cargo build` so `Cargo.lock` follows: the binary reports this version in `/health`, the log, and `/metrics`. Write the version's `## <version>` section in `CHANGELOG.md`, push to `main`, and let CI pass.
2. Open Actions → Release → Run workflow and fill in the fields:
   - `version`, like `0.2.0`: required.
   - `changelog`: the notes in Markdown. Leave it empty to take the version's section from `CHANGELOG.md`. With neither, the release stops.
   - `ship`: on by default, deploys the release to my server.
3. The workflow stops if the version isn't like `0.2.0` or `0.2.0-rc.1`, if `v<version>` is out already, if `Cargo.toml` says another version, or if CI hasn't passed on the commit. A run that is still going counts as not passed: wait for it and run the release again.
4. It builds the image on an amd64 and an arm64 runner and pushes `ghcr.io/mairwunnx/sentinela:<version>`, never `latest`. Then it tags the commit `v<version>` and publishes the GitHub release with the notes and the `docker pull` line.
5. With `ship` on, it starts `ship.yml` in my infrastructure repository, which pins the stack to the new version and pushes, and the push deploys it. Without the `FAMILY_ACTIONS_TOKEN` secret the job warns and the server keeps its version.

Nothing waits for a quiet moment, checks the server after the deploy, or rolls back: CI is the only gate, and the service survives a restart in any mode. `scripts/release-notes.sh <version>` prints the notes a release would get.
