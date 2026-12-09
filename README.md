# OptiPlex 390 media server

Docker compose stack for the Dell OptiPlex 390 SFF media server: navidrome
for music, jellyfin for video, with an Intel Arc A310 low profile card
doing hardware transcode.

## The box

- Dell OptiPlex 390 SFF (reg plate D04S / D04S001)
- Intel i3 (sandy bridge, LGA1155, H61)
- 8GB DDR3
- Intel Arc A310 low profile, 75w, slot powered, no 6-pin needed

No cpu upgrade. The H61 board tops out at a used i7-2600 and it is not
worth the money. navidrome runs fine on the i3.

## Layout

    docker-compose.yml    navidrome + jellyfin
    README.md             this file

Music and video libraries are expected at /mnt/media/music,
/mnt/media/movies, and /mnt/media/tv on the host. Adjust the volumes in
docker-compose.yml if the 5TB disk mounts somewhere else.

## Debian setup before this works

The Arc A310 needs the intel media driver stack, which is newer than
what an old debian stable ships by default. On the box:

    sudo apt update
    sudo apt install -y docker.io docker-compose-plugin intel-media-va-driver-non-free
    # if intel-media-va-driver-non-free is not available, add the non-free
    # components to /etc/apt/sources.list first

Then confirm the render node exists and the card is seen:

    ls -l /dev/dri
    # expect renderD128 (and card0)

In jellyfin, under Dashboard > Playback > Transcoding, set the hardware
acceleration to VAAPI and pick /dev/dri/renderD128 as the device. Test
with a video that forces transcode and watch the GPU usage climb.

## Tailscale

Samara has tailscale. To reach the box from her devices, install
tailscale on the box and join the tailnet:

    curl -fsSL https://tailscale.com/install.sh | sh
    sudo tailscale up

Then navidrome is at http://<box-tailnet-ip>:4533 and jellyfin at
http://<box-tailnet-ip>:8096 from any device on the tailnet, with no
ports opened on the router.

## Start

    docker compose up -d

Check with:

    docker compose logs -f navidrome
    docker compose logs -f jellyfin


## Discord rich presence for Samara's navidrome

Samara plays through her phone or web browser, and the official navidrome
plugin shows what she is playing in her Discord status. The plugin runs
server side, so it works no matter which client she streams from.

Setup, one time:

    mkdir -p navidrome/plugins
    curl -fsSL -o navidrome/plugins/discord-rich-presence.ndp \
      https://github.com/navidrome/discord-rich-presence-plugin/releases/download/v2.0.0/discord-rich-presence.ndp

Then restart navidrome:

    docker compose restart navidrome

In the navidrome web UI, go to Settings > Plugins > Discord Rich Presence
and fill in the configuration. On Samara's side she just needs the Discord
desktop app open with activity sharing enabled; the plugin talks to Discord
over a local websocket, so her status updates while she listens from her
phone or browser.

The plugin also scrobbles to last.fm as a side effect if she has it.


## slskd: grabbing music from soulseek

slskd is a soulseek client with a web UI and an API, so samara's claude can
drive it to search and download tracks. It lands downloads in the navidrome
music folder, so new stuff shows up in her library automatically.

One time:

1. Set a password in a `.env` file next to the compose file:

       echo "SLSKD_PASSWORD=a-strong-password-here" > .env

2. Start it:

       docker compose up -d slskd

3. Open the web UI at http://<box-ip>:5030 from the tailnet, log in, and
   connect a soulseek account. If samara does not have one she can register
   at soulseek.net, it is free.

How samara's claude uses it: slskd has a REST API and a web UI. To grab a
track, search by artist and title, pick a user with a good speed and file
quality, and enqueue the download. Finished files land in the complete
volume, which is mounted into navidrome's music folder.

Note: the compose binds the web UI to 127.0.0.1 only. To reach it from
another device on the tailnet, either access it through the box itself or
change the port binding. Keep the password set; do not expose this to the
open internet.
