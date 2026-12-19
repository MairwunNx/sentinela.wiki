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

## The router: Keenetic

KeeneticOS 4 and later run WireGuard as the “WireGuard VPN” component. The router generates its own keys, and its private key never leaves it. In the router's CLI:

```
interface Wireguard0
description sentinela
security-level public
ip address 10.77.0.2 255.255.255.0
ip tcp adjust-mss pmtu
wireguard peer <server's public key> !server
endpoint <server's address>:51820
keepalive-interval 15
allow-ips 10.77.0.1 255.255.255.255
exit
exit
access-list _WEBADMIN_Wireguard0
permit tcp 10.77.0.1 255.255.255.255 192.168.1.20 255.255.255.255 port eq 554
permit tcp 10.77.0.1 255.255.255.255 192.168.1.20 255.255.255.255 port eq 2020
deny ip 0.0.0.0 0.0.0.0 0.0.0.0 0.0.0.0
exit
interface Wireguard0
ip access-group _WEBADMIN_Wireguard0 in
up
exit
system configuration save
show interface Wireguard0
```

- The router creates the key pair with the interface: `show interface Wireguard0` prints its public key, the value for `WG_PEER_PUBLIC_KEY`.
- Add a pair of `permit` lines for each camera. The server reaches RTSP (554) and ONVIF (2020) of your cameras and nothing else: not the router, not the rest of your network.
- Don't tick “Use for accessing the Internet”: the tunnel carries only the cameras. The web interface shows the same settings under “Other connections” and “Firewall”.

A transparent proxy on the router, such as sing-box with `redirect` and `tproxy`, usually skips private addresses, so it leaves the camera traffic alone. If it also proxies the router's own traffic, exclude the server's address, or every proxy restart drops the tunnel until the next keepalive.

## Check it

- `docker compose exec wg wg show wg0`: the router's peer has a `latest handshake` under two minutes old.
- From the `wg` container, `nc -zw3 192.168.1.20 554` connects, while any other port of the camera times out.
- go2rtc's `/api/streams` lists a producer for each stream once someone watches it.
