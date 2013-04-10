# Flash Configuration

## Location﻿

netfpga-10g/projects/reference_flash

## IP Cores

  * NetFPGA-10G Specific cores
    * [DMA](Dma Engine)
  * Xilinx AXI Peripheral
    * [axi_interconnect](http://www.xilinx.com/support/documentation/ip_documentation/ds768_axi_interconnect.pdf)
    * [axi_emc](http://www.xilinx.com/support/documentation/ip_documentation/axi_emc/v1_01_a/ds762_axi_emc.pdf)
    * [axi_gpio](http://www.xilinx.com/support/documentation/ip_documentation/ds744_axi_gpio.pdf)
  * Microblaze Subsystem
    * [MicroBlaze](http://www.xilinx.com/tools/microblaze.htm)
    * [lmb_v10](http://www.xilinx.com/support/documentation/ip_documentation/lmb_v10.pdf)
    * [lmb_bram_if_cntlr](http://www.xilinx.com/support/documentation/ip_documentation/lmb_bram_if_cntlr.pdf)
    * [bram_block](http://www.xilinx.com/support/documentation/ip_documentation/bram_block.pdf)
    * [proc_sys_reset](http://www.xilinx.com/support/documentation/ip_documentation/proc_sys_reset.pdf)
    * [clock_generator](http://www.xilinx.com/support/documentation/ip_documentation/clock_generator.pdf)

## Description

This project provides a basic framework for automatic configuration of the NetFPGA-10G card's FPGA. The FPGA's two platform flash ICs are used to store configuration bitstreams. The first IC, Flash A, stores a "bootstrap" bitstream. The second IC, Flash B, can be used to store an arbitrary "user" bitstream. The configuration process is managed by the on-board CPLD. At power-up, the CPLD automatically "bootstraps" the FPGA using the bitstream in Flash A. The FPGA can then be configured quickly and easily from Flash B by the user. The figure below illustrates how the components of the project work together.

![](configuration_ovw.png)

The project has three main components:

  1. FPGA bootstrap hardware design
  2. CPLD hardware design
  3. Software Tool (nf10_configure) for user control

The FPGA bootstrap design presents a PCIe interface to the host. It allows new bitstreams to be written into the platform flash ICs over the PCIe interface and allows the FPGA to be re-programmed with the bitstream stored in Flash B. The CPLD design contains access and configuration logic for the platform flash ICs. On power-up, the CPLD automatically reads from Flash A to configure the FPGA. Finally, the nf10_configure software tool allows the user to write bitstreams into the flash ICs and to re-configure the FPGA from Flash B.

The configuration project provides a basic framework which may be useful for incorporation into your NetFPGA-10G development projects. The configuration project currently has several important limitations that you should bear in mind:

  * The FPGA always boots from Flash A on power-up;
  * Booting partial bitstreams is not currently supported, although support may be added in a future release;
  * Unless the user image contains the appropriate configuration logic (GPIO, axi_emc), further reconfiguration via PCIe is no longer possible after the FPGA is programmed from Flash B; the card must either be power-cycled or re-configured using a JTAG programming cable.

Follow the instructions below to setup and use the configuration project. 

**Prepare the NetFPGA-10G Board**

Follow the instructions in the _Server Mode_ section of the [Production Test Manual](Production%20Test%20Manual) to install the board in the host PC. **Before you install the board in the host PC**, set the DIP switch **SW3 **(mode pins) as follows: This enables slave selectmap configuration interface.

    **SW3**: M0, M1, M2 is set to off, on, on 


(Note that this setting differs from that described in the Production Test Manual. **SW3 **determines the source for FPGA configuration data.)

**Build CPLD Bitstream**

  1) If you haven't already, follow the instructions in [Getting Started Guide](Getting%20Started%20Guide) to install the Xilinx ISE Design Suite and check out a copy of the NetFPGA-10G repository from github.

  2) In your local NetFPGA-10G tree, navigate to the CPLD subdirectory of the configuration project and launch Xilinx ISE:  
  
    cd netfpga-10g/projects/flash_configuration/cpld/  
    ise cpld.xise &  

  3) In the design window, double-click "Implement Design" option as shown below:  
![](configuration_ise.png)

The ISE flow produces a JEDEC bitstream called "cpld.jed".

## Build FPGA Bootstrap Design Bitstream

  1) Navigate to the configuration project directory  
  
    cd netfpga-10g/projects/flash_configuration/  
  
  2) Build the FPGA bootstrap design bitstream:  
  
    make  
  
The build process can take up to an hour. The result is the FPGA bitstream stored at "bitfiles/download.bit".

## Configure the FPGA and CPLD 

  1) Connect a JTAG programming cable to the NetFPGA-10G board. (The instructions in the [Production Test Manual](Production%20Test%20Manual) may be helpful if you're new to programming Xilinx FPGAs.)

  2) Program the CPLD with cpld.jed

  3) Program the FPGA with download.bit.

Programming with the JTAG cable is required only once to allow the bootstrap bitstream to be written into Flash A. The FPGA can be programmed over PCIe thereafter.

**Build and install the Configuration utility**

  1) Ensure that the NetFPGA-10G NIC [Driver](NIC%20Driver%20Quick%20Start) and [Register Library](NIC%20Driver%20Register%20Library) are installed.

  2) Ensure that 'include' folder is located under the 'projects/flash_configuration/sw/host' directory. If not, run the project makefile:

    cd netfpga-10g/projects/flash_configuration
    make

  3) Navigate to the directory in which the nf10_configure tool is stored:  
  
    cd netfpga-10g/projects/flash_configuration/sw/host/nf10_configure  
  
  4) Build the software tool:  
  
    make  

At the end of the build process you should find the nf10_confgure executable in the bin/ directory.

# **Create Flash Images**

You will need to create a binary image file from each bitstream you wish to store in the platform flash ICs. FPGA bitstreams are converted into Xilinx Platform Flash-compatible binaries by the ISE PromGen tool, as shown in the flow below:

![](configuration_promgen.png)

We will first create a flash binary from the FPGA bootstrap design. This must be written to Flash A by the nf10_configure tool. We will use the Production Test bitstream as a second, "user" design for Flash B. Any other user design could of course be used.

  1) Use the Xilinx promgen tool to convert the FPGA bootstrap design into a Flash-compatible binary image. Navigate to the configuration project root:  
  
    cd netfpga-10g/projects/flash_configuration/  
  
  2) Convert the FPGA bootstrap design bitstream into a Platform Flash-compatible binary using Xilinx PromGen:   
  
    promgen -c -u 0 bitfiles/download.bit -p bin -w -data_width 8 -s 8192  
  
The output from promgen looks like this:  
  
    Release 13.2 - Promgen O.61xd (lin64)  
    Copyright (c) 1995-2011 Xilinx, Inc.  All rights reserved.  
    0x7d6b40 (8219456) bytes loaded up from 0x0  
    Using user-specified prom size of 8192K  
    Writing file "download.bin".  
    Writing file "download.prm".  
    Writing file "download.cfi".  
  
This creates a binary named download.bin.   

  3) Next we'll create a second binary for Flash B using the Production Test design:  
  
    promgen -c -u 0 ../production_test/bitfiles/prod_test_no_rldram.bit -p bin -w -data_width 8 -s 8192  
  
**Write Flash Images to Flash ICs**

  1) Unplug the JTAG programming cable from the NetFPGA-10G and restart your PC. This causes the PCIe bus to be re-scanned.

  2) Enumerate the devices on the PCIe bus:  
  
    lspci | grep Xilinx  
  
You should see something like:  
  
    03:00.0 RAM memory: Xilinx Corporation Device 4243 (rev 02)  
  
If you don't, the FPGA was not configured correctly with the bootstrap design. Go back to "Configure the FPGA and CPLD" and re-try those steps before proceeding.

  3) Load the NetFPGA-10G NIC driver (if it is not already loaded). If you're unsure whether the driver is currently loaded, do:  
  
    lsmod | grep nf10  
  
You should see a line beginning with nf10_eth_driver. If not, follow the instructions on the [Driver Quick Start](NIC%20Driver%20Quick%20Start) page.

  4) Navigate to the nf10_configure directory and write the FPGA bootstrap design into Flash A:  
  
    cd netfpga-10g/projects/flash_configuration/sw/host/nf10_configure/bin  
    ./nf10_configure -b ../../../../bitfiles/download.bin -f a  
  
The output from nf10_configure should look like this:  
  
    Flash image: download.bin  
    Manufacturer ID: **49**  
    Programming flash '**a**'.   
    [..........................................................................................   
    .................................................................................................   
    .................................................................................................   
    ...................................]  
  
Be aware that programming each Flash IC can take around **30 minutes**. If the process lasts significantly longer than this, it's likely something went wrong. Ensure that nf10_configure reports a flash Manufacturer ID of "49". Ensure that the CPLD and FPGA have been programmed with the correct bitstreams. Ensure also that you are writing to Flash A. The "-f" parameter allows the target Flash IC to be identified on the command line.  
  

  5) Write the second, "user" design into Flash B:  
  
    ./nf10_configure -b ../../../../../production_test/bitfiles/prod_test_no_rldram.bin -f b  
  
or  
  
    ./nf10_configure -b <USER_FLASH_IMAGE>.bin -f b  
  
(Here, <USER_FLASH_IMAGE>.bin should be replaced by the path to your own design.)

  6) Power-cycle your PC. When power is reapplied to the system, the NetFPGA-10G card CPLD reads the bootstrap image from Flash A and configures the FPGA with it.

  7) List the devices on the PCIe bus using lspci. As before, you should see the NetFPGA card listed. If you can observe the NetFPGA-10G card's DONE and INIT LEDs (near the JTAG connector), both should be illuminated. The FPGA has successfully been configured from Flash A.

  8) Load the NetFPGA-10G NIC driver, see step # 3 above.

  9) In a shell, navigate to where the nf10_configure binary is stored and request the CPLD to reconfigure the FPGA from Flash B:  
  
    cd netfpga-10g/projects/flash_configuration/sw/host/nf10_configure/bin  
    ./nf10_configure -i  
  
You should see:  
  
    FPGA re-initialized with flash 'b' image.  
  
**Note**: issuing "nf10_configure -i" has the same effect as pressing the NetFPGA-10G board's PROG pushbutton. Regardless of which way you initiate FPGA configuration from Flash B, you should observe the DONE and INIT LEDs go out for about 1 second and then re-illuminate after the new image is written to the device.

  10) Reboot your PC.

  11) The FPGA should now be configured with the Production Test design. (You can verify this by following the steps outlined in the [Production Test Manual](Production%20Test%20Manual) if desired.)


**Note**: because the Production Test design used here does not include Flash configuration logic, you won't be able to reconfigure the device from Flash a second time. You will need to power-cycle the board or re-program the FPGA manually using a JTAG programming cable. Ideally, user designs for NetFPGA-10G should incorporate the Flash configuration logic provided in the configuration reference design to overcome this limitation.