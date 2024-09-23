In this part of the documentation, the setup for the development environment is explained.

## 1. Setting up the Environment

### 1.1. Setting up Raspberry Pi

For the assignment, a Raspberry Pi 5 model and a SD card was used. To set up the Raspberry Pi, a Raspberry Pi OS needs to be flashed an available SD card, which is then inserted into the Raspberry Pi device to boot up the OS. To that end, the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) was used on the host device. The application is downloaded and the following options are selected:

* Raspberry Pi Device: `RASPBERRY PI 5`
* Operating System: `RASPBERRY PI OS (64-BIT)`
* Storage: `SDHC CARD`

![write](https://github.com/user-attachments/assets/6e0910b0-6252-48ca-82ef-9faa1f135376)

The software enables writing the OS to the SD card. The OS was also customized to connect automatically to a WLAN so that the Raspberry Pi device connects to the network on startup. That way, the host device will be able to reach the Raspberry Pi device via WLAN.

After finishing the process, the SD card is inserted into the Pi device and the device is booted up. For the development of the kernel module, Linux Ubuntu was used. Instructions on how to natively build a kernel can be found [here](https://www.raspberrypi.com/documentation/computers/linux_kernel.html). The device works in headless mode, so an empty `ssh` file is created and added to the SD card. With this change, the IP address of the device is found via WiFi and another terminal is used to connect to the device. 

```
ssh raspel@192.168.1.104
```

### 1.2. Setting up Development Environment

The development environment is set up on Linux Ubuntu. It's highly important to update the Linux packages as compatibility with new modules and devices is crucial. The following command is used:

`sudo apt-get update`

For development in C and kernel development by cross-compiling it, the following lines download all necessary files:

```
sudo apt install gcc
sudo apt install build-essential

sudo apt install bc bison flex libssl-dev make libc6-dev libncurses5-dev
sudo apt install crossbuild-essential-arm64

cd linux
KERNEL=kernel_2712
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2712_defconfig
```

For development in Go, Go is downloaded, unpacked and the path to Go is exposed.

```
wget https://go.dev/dl/go1.23.1.linux-amd64.tar.gz
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.23.1.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin
go version
```

## 2. Reflection

Building this application, I've learned how to flash a Raspberry PI OS to a Raspberry Pi device, connect to the Raspberry Pi device and how to set up the environment in headless mode by connecting the device to the same WiFi network as my host device via a Linux Ubuntu terminal. 

Most challenges I've encountered in this section was connecting to the Pi device as I didn't have a display device and could only work in headless mode. The first challenge was finding the IP address of the device connected to the WiFi, which was resolved by displaying the default WiFi gateway and checking all connected devices. Additionally, connecting to the device with the `ssh` command was challenging as new versions of Raspberry Pis disable enabling SSH automatically. This was resolved by physically adding a `ssh` file to the boot device of the SD card.