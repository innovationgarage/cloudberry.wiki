Some notes on setting up VPN config in django-netjsonconfig:

* NS cert type = Server
* MTU discover = None (Note: not No, but None)
* Device name = tun0 (Note: tun1 doesn't work for some reason)

Use a Files config to upload ca.pem, cert.pem, cert.key.pem and username_and_pass.txt to the server, and reference their paths in the vpn config.

Example client config: [vpnbook-euro1-tcp443.ovpn.txt](https://github.com/Dualog/garage-cloudberry/files/1716539/vpnbook-euro1-tcp443.ovpn.txt)
Corresponding UCI file (what django-netjsonconfig generates for openwrt devices, what you can see under "Preview config): [uci.txt](https://github.com/Dualog/garage-cloudberry/files/1716538/uci.txt)

UCI network config

    config interface 'vpn'
            option ifname 'tun0'
            option defaultroute '0'
            option peerdns '0'
            option proto 'none'

UCI firewall config

    config forwarding 'cfg14ad58'
            option dest 'vpn'
            option src 'lan'

    config forwarding 'cfg12ad58'
            option dest 'lan'
            option src 'vpn'

    config zone 'cfg10dc81'
            option network 'vpn vpn2'
            option output 'ACCEPT'
            option name 'vpn'
            option input 'ACCEPT'
            option forward 'ACCEPT'
            option masq '1'

Note: When generating client certificates, CN _must_ be set!

# Generating Diffie-Hellman prameters for the server

From https://community.openvpn.net/openvpn/wiki/GettingStartedwithOVPN

    openssl dhparam -out dh2048.pem 2048 

# Routing


We need to push routes and set iroutes as detailed [here](https://secure-computing.net/wiki/index.php/OpenVPN/Routing) and [here](https://wiki.openwrt.org/doc/howto/vpn.openvpn).

iroutes must be set in a client-configuration-directory, keyed by the CN of the client, see [here](https://openvpn.net/index.php/open-source/documentation/howto.html). How to do this in OpenWRT with UCI is detailed [here](https://forum.openwrt.org/viewtopic.php?id=55133). Note: Extra attributes on the openvpn object in netjson are correctly translated to UCI entries, so setting e.g. "push" and "client-config-dir" is easy.