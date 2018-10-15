Please install brew firstly by yourself. 
# setup development tools
	$brew install git

# setup cross-compiler tools
	download Mac version gcc cross compiler from https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads
	$sudo mkdir -p /opt/local
	$sudo tar -xvf gcc-arm-none-eabi-7-2018-q2-update-mac.tar.bz2 -C /opt/local
	$cd  /opt/local/
	$sudo ln -s gcc-arm-none-eabi-7-2018-q2-update  gcc-arm-none-eabi
	$echo "export PATH=$PATH:/opt/local/gcc-arm-none-eabi/bin"  >> ~/.bash_profile
	$source ~/.bash_profile
	$arm-none-eabi-gcc --version
	make sure the arm-none-eabi-gcc version is >= 7.2

# setup debug environment (J-Link , Embedded Studio)
	download emStudio of macOS version from https://www.segger.com/downloads/embedded-studio/
	install embedded Studio
	download J-Link of macOS version from: https://www.segger.com/downloads/jlink/
	install J-Link software
	download SystemView of macOS version https://www.segger.com/products/development-tools/systemview/
	install SystemView software

	download nRF5x-Command-Line-Tools-OSX  from https://www.nordicsemi.com/eng/Products/nRF52840
	$sudo tar -xvf  nRF5x-Command-Line-Tools_9_7_3_OSX.tar  -C /opt/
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