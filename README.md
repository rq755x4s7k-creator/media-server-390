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
