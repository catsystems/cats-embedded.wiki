## How to install the configurator

This section will be filled once the configurator is released.

## How to install the Serial Drivers

All CATS flight computers utilize the STM32 Virtual Com Port (VCP) library. This allows the Microcontroller to communicate with your Computer over a CDC Serial implementation. Often the Computer recognizes the board and installs the needed drivers automatically.

### Windows installation
If Windows does not recognize the board by itself, the STM32 VCP driver can be downloaded here: http://www.st.com/web/en/catalog/tools/PF257938

**NOTE:** Once you download and run the installation it has not installed the driver, merely unpacked the choice of drivers. Locate the installation directory and then run the EXE file.

On newer Windows versions (Windows 10 and up) the driver might not run properly. In that case installing the Virtual COM port driver from SiLabs will solve the issue: https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

### Linux installation
Following soon

### MacOSX installation
MacOSX recognizes CDC(-ACM) devices (ie. virtual COM port) without ANY extra driver. Just plug in the device.
You should be able to see two objects under /dev for the single CDC device, for example:

    /dev/cu.usbmodem001
    /dev/tty.usbmodem001

You may use either one.

## How to install the DFU driver
In order to flash new firmware the DFU driver is needed. This can be achieved quite easily by downloading the STM32CubeProgrammer. Bundled in the installer are all the driver you will need.  

1. Get the latest STM32CubeProgrammer from ST: https://www.st.com/en/development-tools/stm32cubeprog.html#get-software
1. Unpack the .zip file
1. Run the setup

## How to flash new firmware to the board

1. Download the latest release from Github
1. Run the STM32CubeProgrammer
1. Put the board in DFU mode, this can be done by pressing the BOOT button on your board WHILE plugging in the USB cable
1. Select USB from the drop down menu
1. Select USB1 in the Port drop down menu
1. Hit Connect
1. Click on the Programming Icon
1. Hit Browse and select the binary file you downloaded
1. Make sure Verify after programming is selected
1. Hit Start Programm..
1. When the programming was successful unplug the board

Pictures and further explanation will follow for boards without a BOOT button.

