# Tunnel

Sentinela reaches your cameras through a WireGuard tunnel that your router opens to the server, so you open no port at home. `deploy/compose.yaml` runs WireGuard (`wg`) and go2rtc in one network namespace: only they see your home network. The server publishes one port, UDP 51820.

## Set it up

1. Generate the server's key with `wg genkey` and put it in `.env` as `WG_PRIVATE_KEY`. The server takes the tunnel address `WG_ADDRESS` (`10.77.0.1/24` by default), the router `WG_PEER_ADDRESS` (`10.77.0.2/32`). Pick a subnet that neither your home network nor Docker uses.
2. Copy `deploy/go2rtc.example.yaml` to `go2rtc.yaml`. Set `CAMERA_USER` and `CAMERA_PASSWORD` in `.env`: the cameras' local RTSP account.
3. List your cameras in `CAMERAS` as name=address pairs: `CAMERAS=hallway=192.168.1.20,garden=192.168.1.21`. A name takes lowercase letters, digits, and hyphens.
4. Configure your router as a WireGuard client of the server, then set `WG_PEER_PUBLIC_KEY` to its public key.
5. Run `docker compose up -d`. Until the router's key is set, `wg0` comes up without a peer.

## Cameras

`CAMERAS` is the one place to add or drop a camera. Change the list and run `docker compose up -d` again.

- The tunnel lets exactly these addresses through, plus the router's tunnel address. Nothing comes in through the tunnel unless the server asked for it.
- Each camera gets two streams: `hallway` (the main stream) and `hallway-sub` (the substream).
- go2rtc dials a camera only when someone asks for its stream. A camera that is off fails only its own streams.
- A mistake in the list, such as a bad name or address, stops the stack with a clear message in the log instead of skipping the camera.

`CAMERAS` assumes Tapo's RTSP paths, `stream1` and `stream2`. A camera with other paths goes into `go2rtc.yaml` under `streams:`, and its address into `CAMERAS` too, so the tunnel lets it through.
