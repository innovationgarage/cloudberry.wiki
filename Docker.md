# Docker images
## LEDE 17
Image: https://hub.docker.com/r/oskarirauta/lede-docker/

This docker image can run OpenWISP (configure just as described inhttps://github.com/Dualog/garage-cloudberry/issues/4 )

# How to run the image
From https://github.com/kylemanna/docker-openvpn/issues/39

    docker --cap-add=NET_ADMIN --expose=1194

# Bug workarounds
## /dev/net/tun does not exist

Inbside the machine (might have to run on startup to recreate it, seems to disappear when rebooted)

    mkdir /dev/net
    mknod /dev/net/tun c 10 200

