# 1. Environment setup
## Install Ubuntu-on-windows 
zGlue SDK can only run on Linux. So if you are a windows user, we suggest you install a Linux subsystem under windows 10.
Follow this tutorial to set up "ubuntu on windows"
https://tutorials.ubuntu.com/tutorial/tutorial-ubuntu-on-windows#0

## In console, setup development tool
    $sudo apt-get update
    $sudo apt update
    $sudo apt install gcc vim-gnome git
    You may see a lot of error messages if you don’t update your apt-get and apt.

## Setup cross-compilation tools
    $sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
    $sudo apt-get update
    $sudo apt-get install gcc-arm-embedded
    $arm-none-eabi-gcc --version
    make sure the arm-none-eabi-gcc version  >= 7.2

## Setup debug environment 
### Download windows version J-Link driver
Go to the website https://www.segger.com/downloads/jlink#J-LinkSoftwareAndDocumentationPackBeta and search the keyword "J-Link Software and Documentation pack for Windows". Download it and install with default settings
### Download nRF5x-Command-Line-Tools for windows.
https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Command-Line-Tools/Download#infotabs

# 2. Download zGlue SDK. The downloaded file will be zgluesdk.tar.gz.

![](https://user-images.githubusercontent.com/28273803/69004187-deede900-08c3-11ea-81a0-6e2d8b0da4a0.PNG)

