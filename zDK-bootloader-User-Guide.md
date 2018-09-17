[toc]

# Summary
	zDK bootloader is based on mcuboot & mbedtls library. Now the feature included:
	1. booting an application from internal flash;
	2. support RSA , ECDSA signature;
	3. image upgrade between Master Image with Second Image;
	4. The Second Image can be located in internal flash or external SPI or QSPI flash.
	5. 
	Limited:
	1. When the second image is located in external spi memory , please make sure the
	   sector size is equal to internal flash erase sector size.
	Comment:
	1. the CONFIG_MCUBOOT_APP_IMAGE_OFFSET of bootloader config should be equal with 
	   CONFIG_FLASH_ORIGIN of app_nsh config;
	2. the CONFIG_MCUBOOT_APP_IMAGE_MAX_SIZE of bootloader config should be equal with
	   CONFIG_FLASH_LENGTH of app_nsh config;
	3. the MCUBOOT_SECOND_IMAGE_INTERNAL or MCUBOOT_SECOND_IMAGE_QSPI will select the
	   second image location;

## Image Build
	1. build bootloader
	  $ cd configs/nrf52840_dk
	  $ make distclean ; make boot
	  Finally, it will generate  nuttx , nuttx.hex , nuttx.bin , please save nuttx.hex as bootloader.hex
	  $ nrfjprog -e ; nrfjprog --program nuttx.hex

	2. build application
	  $ cd configs/nrf52840_dk
	  $ make app_nsh
	  Then you can use sign_img.sh script to sign application image

## Image Signature
	1. ./sign_img.sh  # default it  will read nuttx.bin and generate nuttx.sign.hex , nuttx.sign.bin
	   default: the IMG_START of offset from flash and IMG_LEN of total image length is reading from
	   .config (CONFIG_FLASH_ORIGIN , CONFIG_FLASH_LENGTH)
	   $nrfjprog  --program nuttx.sign.hex

	2. sign the second image , if the second image is located in flash 0x00060000
	   IMG_START=0x60000 ./sign_img.sh
	   $nrfjprog  --program nuttx.sign.hex

	3. sign the second image which is located in external qspi flash
	   IMG_START=0x12000000 ./sign_img.sh
	   This is because the QSPI XIP base address is 0x12000000 for NRF52840
	   $ nrfjprog --program nuttx.sign.hex  --qspichiperase

	Usage: 1. export IMG_VERSION=x.x.x+xxx
	          version is major.minus.rev+build
	          option: export IMG_START=xxxxx
	                  this is the location of image in flash
			        export IMG_LEN=xxxx
				this is the total length of signed image
	       2. ./sign_img.sh [ private_key.pem ]

