## **Please install brew firstly by yourself.**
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
_https://www.segger.com/downloads/embedded-studio/_

	download J-Link of macOS version from below link and install it
_https://www.segger.com/downloads/jlink/_

	download SystemView of macOS version from below link and install it 
_https://www.segger.com/products/development-tools/systemview/_
	
	download nRF5x-Command-Line-Tools-OSX from below link
_https://www.nordicsemi.com/Software-and-Tools/Development-Tools/nRF5-Command-Line-Tools_

	$sudo tar -xvf  nRF-Command-Line-Tools_9_8_0_OSX.tar  -C /opt/
	#Comment: maybe the nRF5x-Command-Line-Tools-OSX version had been updated, follow the latest.
	$echo "export PATH=$PATH:/opt/mergehex:/opt/nrfjprog" >> ~/.bash_profile
	$source ~/.bash_profile

# setup kconfig-mconf environment
	download kconfig-frontends-4.11.0.1.tar.bz2 from below link
_http://ymorin.is-a-geek.org/projects/kconfig-frontends_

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


# Alternative way to run everything in bash without opening up web browser. This is intended for a clean setup. (copy following command to a .sh file and source it, this wiki cannot load attachments).  You may need to enter your mac admin password for a couple of times during installation.
	brew install git

	brew install wget
	wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/7-2018q2/gcc-arm-none-eabi-7-2018-q2-update-mac.tar.bz2
	sudo mkdir -p /opt/local
	sudo tar -xvf gcc-arm-none-eabi-7-2018-q2-update-mac.tar.bz2 -C /opt/local
	cd  /opt/local/
	sudo ln -s gcc-arm-none-eabi-7-2018-q2-update  gcc-arm-none-eabi
	echo "export PATH=$PATH:/opt/local/gcc-arm-none-eabi/bin"  >> ~/.bash_profile
	source ~/.bash_profile
	arm-none-eabi-gcc --version

	cd -
	wget https://www.segger.com/downloads/embedded-studio/EmbeddedStudio_ARM_Mac
	mv EmbeddedStudio_ARM_Mac EmbeddedStudio_ARM_Mac.dmg
        sudo hdiutil mount EmbeddedStudio_ARM_Mac.dmg
        sudo installer -package "/Volumes/SEGGER Embedded Studio for ARM 4.10 Install/Install SEGGER Embedded Studio for ARM 4.10.pkg" -target /
        sudo hdiutil unmount /Volumes/SEGGER\ Embedded\ Studio\ for\ ARM\ 4.10\ Install/
	
	wget --post-data="accept_license_agreement=accepted&submit=Download+software" https://www.segger.com/downloads/jlink/JLink_MacOSX.pkg
	sudo installer -package JLink_MacOSX.pkg -target /

	wget https://www.segger.com/downloads/free-utilities/systemview_mac_pkg
	mv systemview_mac_pkg systemview_mac.pkg
	sudo installer -package systemview_mac.pkg -target /

	wget https://www.nordicsemi.com/eng/nordic/download_resource/58855/22/51025804/99977
	mv 99977 nRF-Command-Line-Tools_9_8_0_OSX.tar
	sudo tar -xvf  nRF-Command-Line-Tools_9_8_0_OSX.tar  -C /opt/
	echo "export PATH=$PATH:/opt/mergehex:/opt/nrfjprog" >> ~/.bash_profile
	source ~/.bash_profile

	wget http://ymorin.is-a-geek.org/download/kconfig-frontends/kconfig-frontends-4.11.0.1.tar.bz2
	tar -xvf kconfig-frontends-4.11.0.1.tar.bz2
	cd kconfig-frontends-4.11.0.1
	brew install flex bison gperf
	./configure
	sed -i -e 's/GPERF_LEN_TYPE/size_t/g' libs/parser/hconf.gperf
	make
	sudo make install