The NetFPGA-1G includes a Micron MT41K512M8 512 MB DDR3 SDRAM which employs an 800 MHz byte-wide 
data bus capable of operating at a data rate of 1600 MT/s. Project development with the SDRAM involves using 
the Xilinx Memory Interface Generator (MIG) in either the XPS design tool or the Vivado Design Suite. The MIG is 
an interface generation wizard for selecting part types and configuring FPGA Select I/O resources for the memory 
hardware interface. The interface is automatically configured by the MIG for use with the AXI4 system bus and 
provides options for 2:1 or 4:1 memory-to-bus clock ratios. The NetFPGA-1G uses a VCCAUX-IO of 2.0V to support 
high performance DDR3 frequency settings. Please see the Xilinx 7 Series FPGAs Memory Interface Solutions User 
Guide (UG586) and the Micron 4Gb:x4,x8,x16 DDR3L SDRAM data sheet for more details.