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

The application will now serve on the IP address `192.168.1.104:2315`. The application successfully reads the kernel module's randomly generated numbers.

![image](https://github.com/user-attachments/assets/547b8ad8-197e-48fb-9f97-d37c0a03c4ea)

Three tests for the REST API application have been created. To run the unit tests in Go, the following line is used in the terminal:

```
go test ./...
```

This will test all the Go unit tests in the Go project. This outputs the following response:

![image](https://github.com/user-attachments/assets/bed68840-d6b4-4225-9b3a-534d70e42d86)

The displayed status `ok` means that all tests have passed.

## 3. Reflection

In this section, a REST API in the Go programming language was developed and cross-compiled to the Raspberry Pi 5 model. The module was compiled with Raspberry Pi's architecture in mind, and the Go application was developed so that it reads from the developed kernel. Unit tests for serving the application and reading a temporary file were created to test whether the application works as intended. GIN was used as a framework for serving the data in JSON format. No challenges have been encountered.