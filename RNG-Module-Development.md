In this part of the documentation, the development environment is set up, and the RNG kernel module is developed. 

## 1. Setting up Development Environment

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

## 2. Cross-Compiling the Module

For cross-compilation of the module, the following lines of code are needed for Raspberry PI 5:

```
cd linux
KERNEL=kernel_2712
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2712_defconfig
```

![Snimka zaslona 2024-09-22 123435](https://github.com/user-attachments/assets/a5e2c8bc-edc1-4f75-a24a-72e7378b3ce6)

The kernel is built used the following line:

```
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

Now, the Makefile available in the `code` section is created with the configuration to the cross-compiler set. The `make` command creates the module, which is then transferred to the Raspberry Pi device.

SCREENSHOT OF SUCCESS CROSS-COMPILE

## 3. Loading and Testing the Module on Raspberry Pi

To load the module to the Raspberry Pi, the following line of code is used after successful compilation:

```
scp rngen.ko raspel@192.168.1.104:/home/raspel/
```

This code copies the `.ko` kernel object file for the random number generator module and sends it to the Raspberry Pi device to the user directory.

To start the module, the following lines are used:

```
cd /home/raspel/
sudo insmod rngen.ko

```

To read from the `proc` file, this line is used:

```
cat /proc/rngen
```

To retrieve the latest kernel messages, the following line of code is used:

```
 dmesg | tail
```

MODULE OUTPUT SCREENSHOT

## 4. Reflection

Building this application, I've learned how to flash a Raspberry PI OS to a Raspberry Pi device, connect to the Raspberry Pi device and how to set up the environment in headless mode by connecting the device to the same WiFi network as my host device via a Linux Ubuntu terminal. 

Most challenges I've encountered in this section was connecting to the Pi device as I didn't have a display device and could only work in headless mode. The first challenge was finding the IP address of the device connected to the WiFi, which was resolved by displaying the default WiFi gateway and checking all connected devices. Additionally, connecting to the device with the `ssh` command was challenging as new versions of Raspberry Pis disable enabling SSH automatically. This was resolved by physically adding a `ssh` file to the boot device of the SD card.

I've also learned how to successfully set up a Raspberry Pi cross-compiler for a C application file. The challenging aspect here was setting up the necessary environment, including building the kernel before making the application files.

Once the file has been cross-compiled, it was sent to the Raspberry Pi device using the `scp` command and loaded and tested successfully.