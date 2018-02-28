# Packages

Build instructions: https://wiki.openwrt.org/doc/howto/build

## LEDE v. 17 for RPi:

Packages: http://192.168.1.194/openwrt/
SD-card image: http://192.168.1.194/openwrt/targets/brcm2708/bcm2708/lede-brcm2708-bcm2708-rpi-ext4-sdcard.img 

Note: The image is to be written directly to the card device, not to a single partition, as it contains two partitions. You should resize partition 2 (an ext4 filesystem) after writing the image to utilize the full size of the card.

# Hardware tricks

## Apple usb ethernet dongles

opkg install kmod-usb-net-asix

## usb-net not installable

Hack to work around https://bugs.openwrt.org/index.php?do=details&task_id=893&opened=50&status%5B0%5D= / openwrt/packages#4983

Edit package/kernel/linux/modules/usb.mk. Inside "define KernelPackage/usb-net", delete the "AUTOLOAD:=..." line. Then compile everything or just linux (make package/kernel/linux/compile).