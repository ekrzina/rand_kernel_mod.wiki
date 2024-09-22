In this part of the documentation, the development REST API for displaying the random number generator from the created kernel module in Go is recorded. In it, the cross-compilation of the Go application is shown and the application functionality is explained and shown.

## 1. Cross-compiling the Application

The Go cross-compilation process is done using the Go built-in feature for compiling for different systems. The following line of code creates a Linux file which uses the ARMv7 processor for Linux and names the build file `restapirng`.

```
GOARCH=arm GOARM=7 GOOS=linux go build -o rngapi
```

This file is then transferred to the Raspberry Pi device using the following command line:

```
scp rngapi raspel@192.168.1.104:/home/raspel/
```

The `rngapi` application, created for the Raspberry Pi 5, is sent to the IP address `192.168.1.104` in the user directory of the user `raspel`.

## 2. Loading and Testing the Application on Raspberry Pi

To start the application, the following command line is used:

```
./rngapi
```

The application will now serve on port 23

Three tests for the REST API application have been created. To run the unit tests in Go, the following line is used in the terminal:

```
go test ./...
```

This will test all the Go unit tests in the Go project. This outputs the following response:

![image](https://github.com/user-attachments/assets/bed68840-d6b4-4225-9b3a-534d70e42d86)

The displayed status `ok` means that all tests have passed.

## 3. Reflection