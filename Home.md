## Building ISOs

There are 3 custom parts:
* DRM driver in the Kernel
https://github.com/ayufan-pine64/linux-pine64 (Build instructions [here](https://github.com/longsleep/build-pine64-image/blob/master/kernel/README.md))

* Proprietary GLES implementation ( libMali.so )
https://github.com/shadeslayer/pine64-mali-x11

* X11 driver
https://github.com/shadeslayer/xf86-video-armsoc

## Resources:
 
## Boot charts:

Bootcharts require a custom kernel. Ping dave if you want it.

Current Netrunner:

System: http://static.davidedmundson.co.uk/pinebook/system-startup.svg

User session: http://static.davidedmundson.co.uk/pinebook/user-startup.svg

We can then make changes and quantatively and accurately compare results.

------

App timing:
https://github.com/davidedmundson/tinytimer

This app times from a process launch to a window appearing.

## Flashing to eMMC
* Flash image to microsd card as usual
* Once booted into the live system, flash microsd card to emmc with :
```
sudo dd if=/dev/mmcblk0 of=/dev/mmcblk1 bs=4M status=progress
```
* Power off machine
* Remove microsd card
* Power on machine
* Run installer as usual
