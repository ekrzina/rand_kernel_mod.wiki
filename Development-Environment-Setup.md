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
The necessary development modules are downloaded. The application developed as a kernel module can be found in the code section. It's also necessary to download kernel modules for the Raspberry Pi on the device. This is done for the C programming language. For the REST API, Go is downloaded and set up.

## 2. Reflection

Building this application, I've learned how to flash a Raspberry PI OS to a Raspberry Pi device, connect to the Raspberry Pi device and how to set up the environment in headless mode by connecting the device to the same WiFi network as my host device via a Linux Ubuntu terminal. 

Most challenges I've encountered in this section was connecting to the Pi device as I didn't have a display device and could only work in headless mode. The first challenge was finding the IP address of the device connected to the WiFi, which was resolved by displaying the default WiFi gateway and checking all connected devices. Additionally, connecting to the device with the `ssh` command was challenging as new versions of Raspberry Pis disable enabling SSH automatically. This was resolved by physically adding a `ssh` file to the boot device of the SD card.