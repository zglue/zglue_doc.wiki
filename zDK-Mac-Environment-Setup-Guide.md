# setup development tools
	$brew install git

# setup cross-compiler tools
	download Mac version gcc cross compiler from https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads
	$tar -xvf gcc-arm-none-eabi-7-2018-q2-update-mac.tar.bz2 -C /opt/local
	$cd  /opt/local/
	$ln -s gcc-arm-none-eabi-7-2018-q2-update  gcc-arm-none-eabi
	$echo "$PATH:/opt/local/gcc-arm-none-eabi/bin"  >> ~/.bash_profile 
download nRF5x-Command-Line-Tools-Linux64  from https://www.nordicsemi.com/eng/Products/nRF52840
$sudo tar -xvf nRF5x-Command-Line-Tools_9_7_3_Linux-x86_64.tar  -C /opt
$echo "export PATH=$PATH:/opt/mergehex:/opt/nrfjprog" >> ~/.bashrc

# setup debug environment (J-Link , Embedded Studio)
	download emStudio of macOS version from https://www.segger.com/downloads/embedded-studio/
	download J-Link of macOS version from: https://www.segger.com/downloads/jlink/