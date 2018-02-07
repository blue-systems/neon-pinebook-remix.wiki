## Intro to embedded development on ARM
Development on ARM is in many ways very different from development on x86.

If you are just starting with it **an absolute necessity** is to watch this talk: [a tour of the ARM architecture and its Linux support](https://www.youtube.com/watch?v=NNol7fRGo2E).

## Mainline kernel / Sunxi project
As mentioned in the video above a Linux kernel is normally forked by a SoC vendor (in our case Allwinner) and then stays on some retarded legacy version (in our case 3.10).

[Sunxi](http://linux-sunxi.org/Main_Page) is a community project to support Allwinner chips in mainline. In our case (A64) this not yet fully achieved. But even when it is at some point, Allwinner needs to release userland EGL blobs for our Mali GPU working together with the mainline kernel. There is a chance though since this was done previously for all Allwinner ARM chips (the 32 bit version, not our ARM-v8 A64 chip) in [September 2017](https://free-electrons.com/blog/mali-opengl-support-on-allwinner-platforms-with-mainline-linux/).

The default mainline kernel on that image has a too old version of the r6p2 driver: you need to update it and inject the wayland mali blobs, following the follwing procedure:

From the developer x86 machine:
* So, step 1, clone kernel source from https://github.com/anarsoul/linux-2.6
* Step 2, wget the config https://raw.githubusercontent.com/anarsoul/PKGBUILDs/master/core/linux-pine64/config and put it into .config inside the source
* Step 3, export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
* Step 4, make modules_prepare
* Step 5, clone sunxi-mali from https://github.com/mripard/sunxi-mali
* Step 6, export KDIR=/path/to/kernel/source
* Step 7, ./build.sh -r r6p2 -b
   * At this point you will have a mali.ko
   * Put that onto your microsd card at the right position
   * Use find to figure out where to put it in /lib/modules
* Step 8, download http://files.pine64.org/doc/MALI/mali400-r6p2-01rel0-um009-wayland.tar.bz2
* Step 9, copy libmali to /usr/lib/arch-triplet/mali-egl
