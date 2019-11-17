# Environment setup
## Install Ubuntu-on-windows 
zGlue SDK can only run on Linux. So if you are a windows user, we suggest you install a Linux subsystem under windows 10.
Follow this tutorial to set up "ubuntu on windows"
https://tutorials.ubuntu.com/tutorial/tutorial-ubuntu-on-windows#0

[Note]
If you are not able to open Microsoft store to download "ubuntu on windows 10", use this link: https://docs.microsoft.com/en-us/windows/wsl/install-manual.
 
[Note] If you have an error during installation, follow this link https://www.thewindowsclub.com/wslregisterdistribution-failed-with-error-0x8007019e-0x8000000d

Open ubuntu on windows

![UbuntuOnWin](https://github.com/zglue/zglue_doc/blob/master/imgs/UbuntuOnWin.PNG)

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

## Setup kconfig-mconf environment
    download kconfig-frontends-4.11.0.1.tar.bz2 from http://ymorin.is-a-geek.org/projects/kconfig-frontends
    $cd /mnt/c/Uers/<user>/Downloads
    $tar -xvf kconfig-frontends-4.11.0.1.tar.bz2
    $cd kconfig-frontends-4.11.0.1
    $sudo apt install flex bison gperf  libncurses-dev ncurses-dev libncurses5-dev libncursesw5-dev
    $./configure
    $make
    $sudo make install
    $sudo ldconfig
    Comment:
       If there is compiling issue, please refer to [MCONFIG Install Issue Fixed](https://github.com/zglue/zglue_doc/wiki/MCONFIG-install-Issue-under-Mac-or-Window)




