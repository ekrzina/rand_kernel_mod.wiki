In this part of the documentation, the development of the REST API for displaying the random number generator from the created kernel module in Go is recorded. In it, the cross-compilation of the Go application is shown and the application functionality is explained and shown. See the code for the Go application [here](https://github.com/ekrzina/rand_kernel_mod/tree/main/rest-api-go).

## 1. Cross-compiling the Application

The Go cross-compilation process is done using the Go built-in feature for compiling for different systems. The following line of code creates a Linux file which uses the ARMv7 processor for Linux and names the build file `rngapi` while inside the `rest-api-go/cmd` directory.

```
GOARCH=arm GOARM=7 GOOS=linux go build -o rngapi
```

This will download all the necessary dependencies for the application and create a `rngapi` application for Linux ARM7.

![image](https://github.com/user-attachments/assets/b61e497b-81b5-4dd5-afd0-270e5ba9e907)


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

The application will now serve on the IP address `192.168.1.104:2315/randnumber`. The application successfully reads the kernel module's randomly generated numbers. Each call to the REST API generates a new random number.

![image](https://github.com/user-attachments/assets/547b8ad8-197e-48fb-9f97-d37c0a03c4ea)

Three tests for the REST API application have been created. To run the unit tests in Go, the following line is used in the terminal:

```
go test ./...
```

This will test all the Go unit tests in the Go project. This outputs the following response:

![image](https://github.com/user-attachments/assets/bed68840-d6b4-4225-9b3a-534d70e42d86)

The displayed status `ok` means that all tests have passed.

## 3. Reflection

In this section, a REST API in the Go programming language was developed and cross-compiled to the Raspberry Pi 5 model. The module was compiled with Raspberry Pi's architecture in mind, and the Go application was developed so that it reads from the developed kernel. In the `main` function of the application, an `ApiServe` object was created and has been given the port number it serves on, alongside the path to the exposed file the kernel writes the randomly generated numbers to. The randomly generated number is set to data type `int64` so that there are no memory issues while fetching the number.

GIN was used as a framework for serving the REST API because of its robustness, ease of use and easy extensibility. A single `GET` request was set up for the router which is used to fetch the random number from. The status message `OK` indicates the module is read, and the random number is written to the API in JSON format. Unit tests for serving the application and reading a temporary file were created to test whether the application works as intended. No challenges have been encountered.