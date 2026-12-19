# Development

Sentinela is one Rust binary that serves the API and the web app. The web app is Svelte 5 on Vite and Bun, and a release binary embeds its build.

## Run it

1. Build the web app: `cd web && bun install && bun run build`.
2. Run the server: `cargo run`. It listens on port 8080, and `SENTINELA_PORT` changes it. For more settings, copy `sentinela.example.toml` to `sentinela.toml` (git ignores it): [Configuration](Configuration) explains every source, and `cargo run -- config check` shows what the server would run with.
3. Check it: `curl localhost:8080/health` answers `{"status":"ok","version":"0.1.0"}`. Every other path serves the web app.

The server keeps its database in `data/sentinela.db` (`storage.data_dir`) and serves `/metrics` on port 9464. [Guard](Guard) lists the `/local/…` commands that arm, disarm, and send events by hand.

During UI work, run `bun run dev` in `web/`: Vite serves the app on port 5173 and passes the API on to port 8080.

## Build the image

`docker build -t sentinela .` builds the web app, then the server, then a Debian slim image with FFmpeg. The image runs as user 10001, keeps its data in `/data`, and checks `/health` every 30 seconds.

## Before you commit

- Rust: `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings`.
- Web app: `bun run check` in `web/`.

CI runs the same checks on every push and pull request, builds the image, and waits for `/health` to answer.
