# Docker images
## LEDE 17
Image: https://hub.docker.com/r/oskarirauta/lede-docker/

This docker image can run OpenWISP (configure just as described in https://github.com/Dualog/garage-cloudberry/issues/4 )

A thin wrapper around the above image to automate OpenWISP configuration: https://github.com/innovationgarage/cloudberry-lede-openwisp-docker

# How to run the image
From https://github.com/kylemanna/docker-openvpn/issues/39

    docker --cap-add=NET_ADMIN --expose=1194

# Bug workarounds
## /dev/net/tun does not exist

Inbside the machine (might have to run on startup to recreate it, seems to disappear when rebooted)

    mkdir /dev/net
    mknod /dev/net/tun c 10 200

## Start the firewall

    cd /etc/rc.d;
    ln -s ../init.d/firewall S19firewall

Configure zones with "device", not "network". Do not start /etc/init.d/network, see the following issue with netifd inside docker dropping ipnumber & route: https://forum.lede-project.org/t/netifd-inside-docker/11867/3
