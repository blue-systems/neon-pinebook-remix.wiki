## New DRM and Wayland drivers
Around Christmas there two packages were added to the [Pine64 Wiki Mali Driver page](http://wiki.pine64.org/index.php/Mali_Driver#Wayland_MALI_Driver).

The first one `mali400-r6p2-01rel0-km-003.tar.7z`
* contains a kernel module providing a DRM driver,
* includes precompiled mali.ko file in the source code,
* recompiling with our current kernel was unsuccessful because includes are missing.

The second one `mali400-r6p2-01rel0-um009-wayland.tar.bz2`
* contains libEGL, libGLES, **libgbm**, **libwayland-egl** and libMali blobs,
* does not seem to work when directly replacing the current blobs in `/usr/lib/aarch64-linux-gnu/mali-egl`.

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
