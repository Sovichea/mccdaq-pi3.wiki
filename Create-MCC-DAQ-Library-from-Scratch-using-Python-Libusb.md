# Create MCC DAQ Library from Scratch using Python Libusb
## Introduction
Our first attempt is to reverse engineer how the library was written in C, and find its dependencies to create a new library using Python instead. As a result, we found out that the library is based on 2 important configurations:
1. Libusb library, which is a cross-platform library for HID devices
2. HIDAPI library, which helps to facilitate the Libusb library 
Since, Libusb library is already available in Python, we assume that we can replicate the process written entirely from scratch in Python.
## Initialization of the DAQ board
According the C library for MCC, in order to initialize the board we have to find out first the Vendor ID and Product ID of the board we're using. In our case, we can use Linux command:

`~$ lsusb`
 
to get the list of all available USB devices. As a result, the specific values for our device MCC-1208FS is `VendorID = 0x09DB` and `ProductID = 0x0082`. 

According to C library, the next step after connecting to the device using the above VID and PID, we have to claim 4 interfaces 0-3, and set the HID configuration to 1. Once it is done, we will be able to communicate with our DAQ board.

## Blinking LED Test
