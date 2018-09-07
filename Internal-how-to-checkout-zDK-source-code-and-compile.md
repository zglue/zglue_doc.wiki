	Contact with CI team to create your Gerrit & Jenkins account
	Verify your account by gerrit link
	http://101.132.142.37:14586/#/q/status:open

## Setup your public key
	$ssh-keygen
	This will generate your private&public key under ~/.ssh/id_rsa 
	 ~/.ssh/id_rsa.pub (linux and macOS)
	$cat ~/.ssh/id_rsa.pub
	from gerrit account "Settings---->SSH Public Keys" to add your public key content

## Clone nuttx and apps source code
	1. find nuttx project from Gerrit menu  "Projects---->List ----> nuttx" and enter
	2. click "Clone with commit-msg hook" button, and copy the showing message \
	   and excute the clone command in terminal
	$git clone ssh://**zglue**@101.132.142.37:30149/nuttx && scp -p -P 30149  \
	 **zglue**@101.132.142.37:hooks/commit-msg nuttx/.git/hooks/
	the "**zglue**" is example , you should use your real account
	3. same way as step 1&2 to clone nuttx_apps
	$mv nuttx_apps   apps

## Build example code
	we are working on zdk branch , so switching to zdk branch firstly
	$cd nuttx ; git checkout zdk
	$cd apps ; git checkout zdk
	$cd nuttx/configs/nrf52832_dk
	$make distclean
	$make nsh
	Comment:
	  The default config is for Linux , if you build from MAC or Window PC,
	  please make sure you had select the right Build Host Platform from
	  menuconfig (Build Setup ---> Build Host Platform)
	Finally, it will generate nuttx , nuttx.hex, nuttx.bin under 
	nuttx directory nuttx is the elf format output file, nuttx.bin is 
	the binary output, nuttx.hex is intel hex format binary output. 
	You can flash nuttx.bin or nuttx.hex into develop board.

## Flash binary into develop board
	$nrfjprog -e
	This command will earase all nrf52xxx internal flash
	$nrfjprog --program nuttx.hex
	This command will program binary into nrf52xxx internal flash
	$nrfjprog -r
	This command will reset develop board , it you connect uart, 
	there is output debug info.
