# Docker images
## LEDE 17
Docker file: https://github.com/innovationgarage/cloudberry-lede-openwisp-docker

This docker image is based on [oskarirauta/lede-docker](https://hub.docker.com/r/oskarirauta/lede-docker) with the OpenWISP configuration as described [here](https://github.com/innovationgarage/cloudberry/wiki/OpenWISP)) applied.

# How to run the image
From https://github.com/kylemanna/docker-openvpn/issues/39

    docker run -d \
      --cap-add=NET_ADMIN --expose=1194 \
      -e OPENWISP_URL=http://openwisp.innovationgarage.tech/cloudberry \
      -e OPENWISP_UUID=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa \
      -e OPENWISP_KEY=aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa \
      cloudberry-lede-openwisp-docker:latest

# Bug workarounds
## /dev/net/tun does not exist

Inbside the machine (might have to run on startup to recreate it, seems to disappear when rebooted)

    mkdir /dev/net
    mknod /dev/net/tun c 10 200

## Start the firewall

    cd /etc/rc.d;
    ln -s ../init.d/firewall S19firewall

Configure zones with "device", not "network". Do not start /etc/init.d/network, see the following issue with netifd inside docker dropping ipnumber & route: https://forum.lede-project.org/t/netifd-inside-docker/11867/3
