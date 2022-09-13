## How to flash new firmware to the board

1. Get the latest firmware code here: https://github.com/catsystems/cats-embedded/releases
1. Connect the board with the configurator and go to the cli tab
1. Put the board in DFU mode, by sending the command `bl`
1. The board should automatically disconnect and start the bootloader
1. Run the STM32Cube Programmer
1. Select USB from the drop down menu
1. Select USB1 in the Port drop down menu
1. Hit Connect
1. Click on the small `+` symbol next to Device Memory
1. Select the hex file
1. Hit Start Download
1. Disconnect and unplug the board

Pictures and further explanation will follow.