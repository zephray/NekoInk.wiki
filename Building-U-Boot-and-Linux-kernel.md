The NekoInk uses out-of-tree U-boot and Linux kernel. This page describes how to get the source and build them.

First make sure you have all the tools installed for building. I am using Ubuntu 21.10 with GCC 10 to build the system. If your system have a higher GCC version and having issue building the system, probably consider using a linaro toolchain.

To install the dependencies on Ubuntu:

```
sudo apt install build-essential git gcc-arm-linux-gnueabihf flex bison libncurses5-dev
```

To build the U-Boot:

```
git clone https://github.com/zephray/uboot-imx
cd uboot-imx
make nekoink_defconfig
make -j4
```

The u-boot-spl.imx is the file to use.

To build the linux:

```
git clone https://github.com/zephray/linux-imx
cd linux-imx
make nekoink_defconfig
make -j4
```

The arch/arm/boot/zImage and arch/arm/boot/dts/imx6ull-nekoink.dtb are the file to use.