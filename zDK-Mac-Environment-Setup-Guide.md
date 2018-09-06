Please install brew firstly by yourself. 
# setup development tools
	$brew install git

# setup cross-compiler tools
	download Mac version gcc cross compiler from https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads
	$tar -xvf gcc-arm-none-eabi-7-2018-q2-update-mac.tar.bz2 -C /opt/local
	$cd  /opt/local/
	$ln -s gcc-arm-none-eabi-7-2018-q2-update  gcc-arm-none-eabi
	$echo "$PATH:/opt/local/gcc-arm-none-eabi/bin"  >> ~/.bash_profile 
	$arm-none-eabi-gcc --version
	make sure the arm-none-eabi-gcc version is >= 7.2

# setup debug environment (J-Link , Embedded Studio)
	download emStudio of macOS version from https://www.segger.com/downloads/embedded-studio/
	download J-Link of macOS version from: https://www.segger.com/downloads/jlink/
	download SystemView of macOS version https://www.segger.com/products/development-tools/systemview/

	download nRF5x-Command-Line-Tools-OSX  from https://www.nordicsemi.com/eng/Products/nRF52840
	$sudo tar -xvf  nRF5x-Command-Line-Tools_9_7_3_OSX.tar  -C /opt/
	$echo "export PATH=$PATH:/opt/mergehex:/opt/nrfjprog" >> ~/.bash_profile


# setup kconfig-mconf environment (not needed by normal customer? -Hao)
	download kconfig-frontends-4.11.0.1.tar.bz2 from http://ymorin.is-a-geek.org/projects/kconfig-frontends
	$tar -xvf kconfig-frontends-4.11.0.1.tar.bz2
	$cd kconfig-frontends-4.11.0.1
	$brew install flex bison gperf
	$./configure
	$make
	$make install