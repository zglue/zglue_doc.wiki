# zGlue cross-platform development environment
    Running zGlue toolchain SDK is basically let windows mimic Ubuntu.  Currently it only runs on 
    windows 10 > certain version.  To run it on earlier windows version, you will need to run 
    cygwin instead.  Support can be available upon requests with detailed system information.

# Install windows developer environment
## 1. Enable Developer Mode on Windows10
    setting -> update & security -> for developers. Select the developer mode
![](https://github.com/zglue/zglue_doc/blob/master/imgs/Settings%20Update%20%26%20Security%20highlited.PNG)
![](https://github.com/zglue/zglue_doc/blob/master/imgs/Update%20%26%20Security%2C%20For%20Developers%20highlighted.PNG)
![](https://github.com/zglue/zglue_doc/blob/master/imgs/Developer%20Mode%2C%20button%20highlighted.PNG)
## 2. Enable bash
    In setting, search for windows features
    Select "Windows subsystem for linux" 
![](https://github.com/zglue/zglue_doc/blob/master/imgs/Settings%2C%20search%20for%20windows%20features.PNG)
    or from Setting ---> Programs ---> Program and Features
![](https://github.com/zglue/zglue_doc/blob/master/imgs/program_on_off_window_feature.png)
![](https://github.com/zglue/zglue_doc/blob/master/imgs/Turn%20on%20feature%2C%20WSL%20highlighted.PNG)
![](https://github.com/zglue/zglue_doc/blob/master/imgs/linux_subsystem_on_window.png)
## 3. Install ubuntu
    run "cmd" windows from Window quick start menu or "Win + R"  quick key
    in console, type bash and enter
    When prompted, enter y 
![Run Bash on Windows](https://github.com/zglue/zglue_doc/blob/master/imgs/Run%20Bash.PNG)
![Configure Ubuntu](https://github.com/zglue/zglue_doc/blob/master/imgs/Configured%20Ubuntu.PNG)

### In console, setup development tool
    $sudo apt-get update
    $sudo apt update
    $sudo apt install gcc vim-gnome git
    You may see a lot of error messages if you don’t update your apt-get and apt.

### Setup cross-compilation tools
    $sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
    $sudo apt-get update
    $sudo apt-get install gcc-arm-embedded
    $arm-none-eabi-gcc --version
    make sure the arm-none-eabi-gcc version  >= 7.2

## 4. Setup debug environment (J-link, Embedded Studio)
    download windows version J-Link driver from https://www.segger.com/downloads/jlink
        install with default settings
    download windows version Segger Embedded Studio from https://www.segger.com/downloads/embedded-studio
        install with default settings
    download windows version SystemView from https://www.segger.com/products/development-tools/systemview/
        install with default settings
    download nRF5x-Command-Line-Tools-Linux64  from https://www.nordicsemi.com/software-and-tools/development-tools/nrf5-command-line-tools
        in download tab, select win64
        <Insert Image>
        This software is dependent on visual studio 2017(please install firstly), a restart button will popup, DON’T RESTART
        After nRF command line tool is installed, restart.

## 5. Setup python environment (for secure-boot signature only)
    In cmd window, enter bash first:
    C:\Users\zglue>bash
    zglue@DESKTOP-8CGAG4O:/mnt/c/Users/zglue$
    zglue@DESKTOP-8CGAG4O:/mnt/c/Users/zglue$  sudo apt-get install libssl-dev
    zglue@DESKTOP-8CGAG4O:/mnt/c/Users/zglue$  sudo apt install srecord
    zglue@DESKTOP-8CGAG4O:/mnt/c/Users/zglue$  sudo apt install python-pip  python3-pip
    zglue@DESKTOP-8CGAG4O:/mnt/c/Users/zglue$  sudo pip install cryptography intelhex
    Comment:
        If you see issue ,while doing ./sign_img.h, with following errors, please pip3 uninstall cryptography 
pip3 install cryptography
        AttributeError: '_RSAPrivateKey' object has no attribute 'sign'

## 6. Setup kconfig-mconf environment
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
