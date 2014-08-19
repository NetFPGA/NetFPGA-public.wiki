A 1-Gbit Micron BPI (Byte Peripheral Interface) flash memory in a 128 MB x16 configuration is provided to support 
high-speed FPGA configuration after board reset. High-speed single-step configuration enables enumeration via 
the PCIe interface within 100 mS, as required by the PCI specification. In BPI configuration mode, the FPGA acts as 
the bus master, driving the flash address and control signals to transfer previously stored bitstream data into the 
configuration SRAM.

The BPI flash has enough capacity to store multiple device configurations. This facilitates multi-stage configuration 
boot as well as applications that utilize dynamic reconfiguration. Configuration bitstreams are not the only data 
which can be stored in the BPI flash. After configuration is complete, the BPI programming pins may be used as 
normal Select I/O within the design. As a result, non-volatile data of any type can also be stored to and retrieved 
from the BPI after device configuration is complete. More information regarding BPI based device configuration is 
available in the Xilinx 7 Series FPGAs Configuration User Guide (UG470) and application note XAPP587 BPI Fast 
Configuration and iMPACT Flash Programming with 7 Series FPGAs. Please also refer to the Micron P30-65nm Flash 
Memory data sheet for more specifics regarding device operation.