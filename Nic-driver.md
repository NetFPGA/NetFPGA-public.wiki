This NIC driver accompanies the [contributed NIC project](Contributed-NIC-by-Mario-Flajslik).

The driver is located in _netfpga-10g/contrib-projects/nic/sw/host/driver_ and it consists of four separate c files (and header files that go along):

## nf10driver.c
Top level file for the nic driver. Contains functions that are called when module is loaded/unloaded to initialize/remove PCIe device, as well as allocate/free necessary NIC data structures.

## nf10fops.c
This code creates the /dev/nf10 file that can be used to read/write AXI registers through ioctl calls which are also implemented in this file. Because the fifo that keeps AXI registers reads/writes in hardware is 64 entries deep, and there is no back pressure from that fifo to the PCIe core (this was necessary so DMA requests never get blocked behind AXI requests), the driver implements ad-hoc flow control. There is a special hardware register that indicates the status of the AXI fifo (empty/almost full/full). This register is read by the driver every time there is a potential for overflow of the AXI fifo. Because AXI reads require a response the buffer will always be empty after a read reply comes back. The overflow problem is only with AXI writes, however the driver takes care of it and completely hides it from end users who can use ioctl calls to read/write AXI registers. 

## nf10iface.c
This file implements functions that create and present Ethernet interfaces nf0-nf3 to linux. Minimum functionality is implemented here, as interrupt handler and transmit functions are only a wrapper around device specific implementations in nf10priv.c.

## nf10priv.c
