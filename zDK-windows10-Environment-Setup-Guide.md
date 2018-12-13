1.	Install gnu windows version
a)	Bash on Windows10
b)	Enable bash
c)	Install ubuntu
 
2.	In console, setup development tool
$sudo apt-get update
$sudo apt update
$sudo apt install gcc vim-gnome git
You may see a lot of error messages if you don’t update your apt-get and apt.

3.	Setup cross-compilation tools
$sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
$sudo apt-get update
$sudo apt-get install gcc-arm-embedded
$arm-none-eabi-gcc --version
make sure the arm-none-eabi-gcc version  >= 7.2

4.	Setup debug environment (J-link, Embedded Studio)
a)	download windows version J-Link driver from https://www.segger.com/downloads/jlink
install with default settings
b)	download windows version Segger Embedded Studio from https://www.segger.com/downloads/embedded-studio
install with default settings
c)	download windows version SystemView from https://www.segger.com/products/development-tools/systemview/
install with default settings
d)	download nRF5x-Command-Line-Tools-Linux64  from https://www.nordicsemi.com/software-and-tools/development-tools/nrf5-command-line-tools
in download tab, select win46
 
After you installing visual c++, a restart button will popup, DON’T RESTART
After nRF command line tool is installed, restart.
e)	

5.	Setup python environment (for secure-boot signature only)
In cmd window, enter bash first:
C:\Users\zglue>bash
zglue@DESKTOP-8CGAG4O:/mnt/c/Users/zglue$
$sudo apt-get install libssl-dev
$sudo apt install srecord
$sudo apt install python-pip  python3-pip
$sudo pip install cryptography intelhex
Comment:
  If you see issue ,while doing ./sign_img.h, with following errors, please pip3 uninstall cryptography 
pip3 install cryptography
	AttributeError: '_RSAPrivateKey' object has no attribute 'sign'

6.	Setup kconfig-mconf environment
download kconfig-frontends-4.11.0.1.tar.bz2 from http://ymorin.is-a-geek.org/projects/kconfig-frontends
$cd /mnt/c/Uers/<user>/Downloads
$tar -xvf kconfig-frontends-4.11.0.1.tar.bz2
$cd kconfig-frontends-4.11.0.1
$sudo apt install flex bison gperf  libncurses-dev ncurses-dev libncurses5-dev libncursesw5-dev
$./configure
$make
$sudo make install
$sudo ldconfig
