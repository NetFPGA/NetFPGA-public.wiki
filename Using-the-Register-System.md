As a user of the register system, one only requires to update the makefile(s) of the project and use the generated C/C++ code files in the user-space application.

## Updating project _makefile_ to generate and collate C/C++ header/code files

To enable the register system, user must ensure that following exists:

1) In the _project/Makefile_ verify that the _exporttosdk_ flag exists under the _all_ target. 

For example in [contrib-projects/flash/Makefile](https://github.com/NetFPGA/NetFPGA-10G-live/blob/master/contrib-projects/flash_oped/Makefile):

```bash
all:
	$(MAKE) -C $(HW) init_bram exporttosdk
	$(MAKE) -C $(SW)
	mkdir -p bitfiles
	cp $(HW)/implementation/download.bit bitfiles/
```

or in the [contrib-projects/openflowswitch/Makefile](https://github.com/NetFPGA/NetFPGA-10G-live/blob/master/contrib-projects/openflow_switch/Makefile):

```bash
all:
	$(MAKE) -C $(HW) exporttosdk
	$(MAKE) -C $(SW)
	mkdir -p bitfiles
	cp $(SW)/result/download.bit bitfiles/
```

The _exporttosdk_ flag is used to inform EDK tool-chain to generate software repositories for a given project.

2) In the _project/hw/Makefile_ add the following (if not already present):

_**exporttosdk**_ target:

```bash
exporttosdk: $(SYSTEM_HW_HANDOFF_DEP)
	appguru -hw $(SDK_EXPORT_DIR)/$(SYSTEM).xml -app empty_application $(PROJECT_SEARCHPATHOPT)../sw/ -od $(SDK_EXPORT_DIR)/../empty_application
	@mkdir -p $(SDK_EXPORT_DIR)/../libs
	libgen -mhs $(MHSFILE) -p $(DEVICE) $(PROJECT_SEARCHPATHOPT) $(PROJECT_SEARCHPATHOPT)../sw/ -lib -od $(SDK_EXPORT_DIR)/../libs $(SDK_EXPORT_DIR)/../empty_application/$(SYSTEM).mss
	@mkdir -p $(SDK_EXPORT_DIR)/../../../host/include/
	@cp -rf $(SDK_EXPORT_DIR)/../libs/microblaze_0/include/* $(SDK_EXPORT_DIR)/../../../host/include/
	@cp -rf $(SDK_EXPORT_DIR)/../libs/microblaze_0/libsrc $(SDK_EXPORT_DIR)/../../../host/include/
	@rm -rf $(SDK_EXPORT_DIR)/../empty_application
	@rm -rf $(SDK_EXPORT_DIR)/../libs
```

_**regsclean**_ target: 

```bash
regsclean:
	rm -rf $(SDK_EXPORT_DIR)/../../../host/include/
```

Make sure that _regsclean_ is listed in the _clean_ target.

```bash
clean: hwclean regsclean simclean
...
```
     
After updating the makefiles, start the build process by running _make_ under the project's top level directory.

## Using C/C++ header/code files in a user-space application

Upon successful build, following code structure will be created under the _project/sw/host/include_ directory:

    |-- include
    |  |-- libsrc
    |  |  |-- emc_v4_00_a
    |  |  |  |-- src
    |  |  |  |  `-- emc_flash_lib.h
    |  |  |  |  `-- emc_flash_lib.c
    |  ...
    |  `-- xparameters.h

This is an example taken from the [Contributed Flash](Contributed-Flash-by-Muhammad-Shahbaz) project. The _xparameters.h_ is the global defines file containing project specific definitions like base addresses and some other core specific parameter definitions. The [emc_v4_00_a](https://github.com/NetFPGA/NetFPGA-10G-live/tree/master/lib/sw/xilinx/drivers/emc_v4_00_a) driver, in the above example, operates with the [axi_emc_v1_01_a](https://github.com/NetFPGA/NetFPGA-10G-live/tree/master/lib/hw/xilinx/pcores/axi_emc_v1_01_a) core. It provides register offset definitions and functions for flash read(s)/write(s) and programming operations. The [nf10_configure](https://github.com/NetFPGA/NetFPGA-10G-live/tree/master/contrib-projects/flash_oped/sw/host/nf10_configure) utility provided with the Contributed Flash project, utilises these header/code files and provides a user-space flash application for configuring and programming on-board flash devices.

## Examples

Following are some functional examples provided with the NetFPGA-10G platform:

1. [Contributed Flash](Contributed-Flash-by-Muhammad-Shahbaz)

2. [Flash Configuration](NetFPGA-10G%20Flash%20Configuration)