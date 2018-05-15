TODO: revise this document

```
opkg update
opkg install coova-chilli
/etc/init.d/chilli stop
# Do configuration changes
/etc/init.d/chilli start
# Check log for errors
logread
```

If some weird issues arise, check the configuration first and restart if still not resolved.

## Example configuration

```
config chilli
    option radiusserver1="r.ubrus.no"
    option radiusserver2="r.ubrus.no"
    option radiussecret="InnovationGarage2018"
    option dhcpif="br-lan"
    option uamserver="https://r.ubrus.no/login/cp/index.html"
    option dns1="8.8.8.8"
    option uamsecret="InnovationGarage2018"
    option net="192.168.56.1/24"
    option radiusnasid="nasid01"
```

## Useful links

- [CoovaChilli captive portal](https://openwrt.org/docs/guide-user/services/captive-portal/wireless.hotspot.coova-chilli?s[]=coovachilli&s[]=openwrt)
- [Freeradius docker](https://github.com/marcelmaatkamp/docker-compose-applications/tree/master/freeradius)