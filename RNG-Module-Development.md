In this part of the documentation, the cross-compilation of the created kernel module is explained and the functionality of the kernel module is shown. See the code for the kernel module application [here](https://github.com/ekrzina/rand_kernel_mod/tree/main/rng_module_c).

## 1. Cross-Compiling the Module

For cross-compilation of the module, the following lines of code are needed for Raspberry PI 5:

```
cd linux
KERNEL=kernel_2712
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2712_defconfig
```

To fetch the kernel version of the Raspberry Pi device, the command `uname -r` can be used.

![Snimka zaslona 2024-09-22 123435](https://github.com/user-attachments/assets/a5e2c8bc-edc1-4f75-a24a-72e7378b3ce6)

Before building the code developed in C, the kernel with its current configuration needs to be built. The kernel is built used the following line:

```
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

After building, the Makefile available in the `code` section is created with the configuration to the cross-compiler set. The `make` command creates the module, which is then transferred to the Raspberry Pi device.

![image](https://github.com/user-attachments/assets/745e1e78-fca6-4610-b1f6-71175b5c79fc)

To check module info, `modinfo` can be used. This outputs the filename, author, description, license, source version, depends, name and vermagic of the file. The `file` command can also be used to check the file specifics.

![image](https://github.com/user-attachments/assets/96b6e786-71f4-4f8f-b133-866f570972ae)

## 2. Loading and Testing the Module on Raspberry Pi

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

To retrieve the latest kernel messages of the loaded module, the following line of code is used:

```
 dmesg | tail
```

To read from the `proc` file, this line is used:

```
cat /proc/rngen
```

![image](https://github.com/user-attachments/assets/77e52987-f769-42d9-bf1f-e3d70a010bb9)

## 3. Reflection

In this section of the development, I've learned how to successfully set up a Raspberry Pi cross-compiler for a C application file and learned how to use the `kernel.h` header file and `profcs`. I've written code for the C programming language for generating a number and have exposed the number to the user space, and have learned about the usage of kernel modules. The C file has an initialization function that prints kernel information once the module is inserted into the device's kernel, which can be seen by reading from `dmesg`. It also has a function that prints kernel information once the module is removed. The module has been given a license, a description and an author. The random number is generated using the `get_random_bytes` function, which is copied from the kernel space to the user space in the form of a character array if all data is read.

The challenging aspect was setting up the necessary environment, including building the kernel before making the application files. Once the file has been cross-compiled, it was sent to the Raspberry Pi device using the `scp` command and loaded and tested successfully.