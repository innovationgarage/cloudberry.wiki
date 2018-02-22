# Hardware tricks

## Apple usb ethernet dongles

opkg install kmod-usb-net-asix

## usb-net not installable

Hack to work around https://bugs.openwrt.org/index.php?do=details&task_id=893&opened=50&status%5B0%5D= / openwrt/packages#4983

Edit package/kernel/linux/modules/usb.mk. Inside "define KernelPackage/usb-net", delete the "AUTOLOAD:=..." line. Then compile everything or just linux (make package/kernel/linux/compile).