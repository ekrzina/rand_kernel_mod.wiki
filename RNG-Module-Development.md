In this part of the documentation, the development environment is set up, and the RNG kernel module is developed. 

## Setting up Development Environment

For the assignment, a Raspberry Pi 5 model and a SD card was used. To set up the Raspberry Pi, a Raspberry Pi OS needs to be flashed to the SD card, which is then inserted into the Raspberry Pi device. To that end, the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) was used on the host device. The application is downloaded and the following options are selected:

* Raspberry Pi Device: `RASPBERRY PI 5`
* Operating System: `RASPBERRY PI OS (64-BIT)`
* Storage: `SDHC CARD`

![write](https://github.com/user-attachments/assets/6e0910b0-6252-48ca-82ef-9faa1f135376)

The software enables writing the OS to the SD card. The OS was also customized to connect automatically to a WiFi so that the host will be able to each the Raspberry Pi device via WLAN.

After finishing the process, the SD card is inserted into the Pi device and the device is booted up. For the development of the kernel module, WSL Ubuntu was used. Instructions on how to natively build a kernel can be found [here](https://www.raspberrypi.com/documentation/computers/linux_kernel.html).

The device will work in headless mode, so an empty `ssh` file is created and added to the SD card. With this change, the IP address of the device is found via WiFi and another terminal is used to connect to the device. 

```
ssh raspel@192.168.1.104
```

## Cross-Compiling the Module

For cross-compilation of the module, the following lines of code are needed for Raspberry PI 5:

```
cd linux
KERNEL=kernel_2712
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2712_defconfig
```

![Snimka zaslona 2024-09-22 123435](https://github.com/user-attachments/assets/23d16323-2914-4a1f-9fff-c82be065dbfe)

The next step is to compile the kernel and modules. This is done with the following line of code inside the `/linux` directory:

```
make -j$(nproc) ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
```

Now, the Makefile available in the code section is created with the path to the cross-compiler set. The `make command` creates the module, which is then transferred to the Raspberry Pi device.

## Compiling, Loading and Testing the Module


## Reflection

