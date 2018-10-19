## **Please install brew firstly by yourself. **
## **Please make sure your account has administrator privilege.**

# setup development tools
	$brew install git

# setup cross-compiler tools
	download Mac version gcc cross compiler from 
	https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads
	$sudo mkdir -p /opt/local
	$sudo tar -xvf gcc-arm-none-eabi-7-2018-q2-update-mac.tar.bz2 -C /opt/local
	$cd  /opt/local/
	$sudo ln -s gcc-arm-none-eabi-7-2018-q2-update  gcc-arm-none-eabi
	$echo "export PATH=$PATH:/opt/local/gcc-arm-none-eabi/bin"  >> ~/.bash_profile
	$source ~/.bash_profile
	$arm-none-eabi-gcc --version
	make sure the arm-none-eabi-gcc version is >= 7.2

# setup debug environment (J-Link , Embedded Studio)
	download emStudio of macOS version from below link and install it
	https://www.segger.com/downloads/embedded-studio/
	download J-Link of macOS version from below link and install it
	https://www.segger.com/downloads/jlink/
	download SystemView of macOS version from below link and install it 
	https://www.segger.com/products/development-tools/systemview/
	
	download nRF5x-Command-Line-Tools-OSX from below link
	[Nordic Command Line Tool for OSX](https://www.nordicsemi.com/eng/Products/nRF52840)
	$sudo tar -xvf  nRF-Command-Line-Tools_9_8_0_OSX.tar  -C /opt/
	#Comment: maybe the nRF5x-Command-Line-Tools-OSX version had been updated, follow the latest.
	$echo "export PATH=$PATH:/opt/mergehex:/opt/nrfjprog" >> ~/.bash_profile
	$source ~/.bash_profile

# setup kconfig-mconf environment
	download kconfig-frontends-4.11.0.1.tar.bz2 from http://ymorin.is-a-geek.org/projects/kconfig-frontends
	$tar -xvf kconfig-frontends-4.11.0.1.tar.bz2
	$cd kconfig-frontends-4.11.0.1
	$brew install flex bison gperf
	$./configure
	$make
	$sudo make install
	Comment:
	  if there is compiling error , please modify the line 12 of file libs/parser/hconf.gperf  from
	    static const struct kconf_id *kconf_id_lookup(register const char *str, register GPERF_LEN_TYPE len);
	  to
	    static const struct kconf_id *kconf_id_lookup(register const char *str, register size_t len);