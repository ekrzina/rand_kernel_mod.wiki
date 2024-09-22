In this part of the documentation, the setup for the development environment is explained.

## 1. Setting up the Environment

For the assignment, a Raspberry Pi 5 model and a SD card was used. To set up the Raspberry Pi, a Raspberry Pi OS needs to be flashed to the SD card, which is then inserted into the Raspberry Pi device. To that end, the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) was used on the host device. The application is downloaded and the following options are selected:

* Raspberry Pi Device: `RASPBERRY PI 5`
* Operating System: `RASPBERRY PI OS (64-BIT)`
* Storage: `SDHC CARD`

![write](https://github.com/user-attachments/assets/6e0910b0-6252-48ca-82ef-9faa1f135376)

The software enables writing the OS to the SD card. The OS was also customized to connect automatically to a WiFi so that the host will be able to each the Raspberry Pi device via WLAN.

After finishing the process, the SD card is inserted into the Pi device and the device is booted up. For the development of the kernel module, Linux Ubuntu was used. Instructions on how to natively build a kernel can be found [here](https://www.raspberrypi.com/documentation/computers/linux_kernel.html).

The device will work in headless mode, so an empty `ssh` file is created and added to the SD card. With this change, the IP address of the device is found via WiFi and another terminal is used to connect to the device. 

```
ssh raspel@192.168.1.104
```
The necessary development modules are downloaded. The application developed as a kernel module can be found in the code section. It's also necessary to download kernel modules for the Raspberry Pi on the device.

## 2. Reflection