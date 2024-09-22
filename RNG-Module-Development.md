In this part of the documentation, the development environment is set up, and the RNG kernel module is developed. 

## Setting up Development Environment

For the assignment, a Raspberry Pi 5 model and a SD card was used. To set up the Raspberry Pi, a Raspberry Pi OS needs to be flashed to the SD card, which is then inserted into the Raspberry Pi device. To that end, the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) was used on the host device. The application is downloaded and the following options are selected:

* Raspberry Pi Device: `RASPBERRY PI 5`
* Operating System: `RASPBERRY PI OS (64-BIT)`
* Storage: `SDHC CARD`

![write](https://github.com/user-attachments/assets/6e0910b0-6252-48ca-82ef-9faa1f135376)

The software enables writing the OS to the SD card. The OS was also customized to connect automatically to a WiFi so that the host will be able to each the Raspberry Pi device via WLAN.

After finishing the process, the SD card is inserted into the Pi device and the device is booted up. For the development of the kernel module, WSL Ubuntu was used. Instructions on how to natively build a kernel can be found [here](https://www.raspberrypi.com/documentation/computers/linux_kernel.html).


## Compiling, Loading and Testing the Module


## Cross-Compiling the Module

For cross-compilation of the module, the following lines of code are needed for Raspberry PI 5:

```
cd linux
KERNEL=kernel_2712
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2712_defconfig
```

## Reflection

