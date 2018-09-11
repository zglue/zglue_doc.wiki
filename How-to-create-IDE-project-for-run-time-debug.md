	Before you setup debug project, please make sure you have follow
	the linux/macOS guide to setup your environment and  example
	code had been built completely.
	The debug project will use emStudio as debug IDE tool,
	J-Link as debug hardware tool.

## Setup Debug Project
	1. open emStudio ： File---->New Project
	2. select "An externally built executable for a Cortex-M processor" 
	   and give your project name .The location is better to select 
	   the root directory of nuttx.
![project setup](https://github.com/zglue/zglue_doc/blob/master/debug_option/zglue_project.png)

	3. "Next" to select the "Target Device" nRF52832_xxAA
	4. "Next"  and "Next" to finish new project creating.

## Config Debug Porject Option
	1. from  "Project---->Edit Options" , then Select "Debugger" option
	   1) modify "Run To" option from  main to __start
	   2) modify "Startup Completion Point" option from main to __start
	   3）modify "Debug Symbols File" to your nuttx elf output
![debugger option](https://github.com/zglue/zglue_doc/blob/master/debug_option/debugger_option.png)

	2. switch to "Loader" option and select nuttx elf file for "Load File"
![Loader option](https://github.com/zglue/zglue_doc/blob/master/debug_option/loader_option.png)

	3. from menu "Debug---->Options---->Search Paths" and fill bellow option
		$(ProjectDir)
		$(ProjectDir)/audio
		$(ProjectDir)/arch/arm/src
		$(ProjectDir)/arch/arm/src/chip
		$(ProjectDir)/binfmt
		$(ProjectDir)/configs
		$(ProjectDir)/configs/nrf52832_dk
		$(ProjectDir)/crypto
		$(ProjectDir)/drivers
		$(ProjectDir)/fs
		$(ProjectDir)/libc
		$(ProjectDir)/libs/libc
		$(ProjectDir)/libs/libnx
		$(ProjectDir)/libs/libxx
		$(ProjectDir)/mm
		$(ProjectDir)/net
		$(ProjectDir)/sched
		$(ProjectDir)/syscall
		$(ProjectDir)/wireless
		$(ProjectDir)/../apps
		$(ProjectDir)/external/mcuboot
		$(ProjectDir)/external/mbedtls
		$(ProjectDir)/external/nimble
		$(ProjectDir)/external/systemview
![search path option](https://github.com/zglue/zglue_doc/blob/master/debug_option/searh_path_option.png)