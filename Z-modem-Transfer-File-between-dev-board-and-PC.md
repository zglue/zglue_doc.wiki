# Environment Setup
	1. download Tera Term From https://osdn.net/projects/ttssh2/
	2. nRF52840 DEV board
	3. connect second uart to PC by usb-dongle(it should be have cts & rts pin)
	   pin11-rxd to usb-serial txd ; pin12-txd to usb-serial rxd;
	   pin24-cts to usb-serial rts ; pin25-rts to usb-serial cts
	4. build zmodem target of nRF52840 and flash target into nRF52840 dev board

# File Transfer between dev board and PC
	1. reset board and enter nsh console
	2. nsh>mount  #  make sure the tmpfs had been mounted 
		nsh> mount
		  /internal type vfat
		  /mx25r type vfat
		  /proc type procfs
		  /tmp type tmpfs
	3. nsh>rz -d /dev/ttyS1
	4. open tera term and settup with below parameter
![tera_term_setting](https://github.com/zglue/zglue_doc/blob/master/zmodem_option/tera_term_setting.png)

	5. send file by zmodem from File ->Transfer-->ZMODEM-->Send...
![binary mode](https://github.com/zglue/zglue_doc/blob/master/zmodem_option/tera_term_zmodem_send.png)

	6. Finally , check if  the size of file is right under nsh
		nsh> ls -l /tmp
		/tmp:
		 -rwxrwxrwx    2234 guide.txt
	7. if fail, please try to disconnect uart firstly , 
	   then reboot dev board and repeat step 1~6