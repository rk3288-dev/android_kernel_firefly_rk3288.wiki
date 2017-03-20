## Build

```sh
export ARCH=arm
export CROSS_COMPILE=arm-eabi-
export PATH=$PATH:/path/to/your/arm/arm-eabi-4.8/bin
export C_INCLUDE_PATH=/path/to/your/external/elfutils/libelf # only macOS need this
make firefly-rk3288_defconfig
make firefly-rk3288.dtb
make -j8 zImage
```