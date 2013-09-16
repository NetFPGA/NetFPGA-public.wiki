## Name

reference_router

## Location

projects/reference_router

## IP Cores

  * NetFPGA-10G Specific cores
    * [nf10_10g_interface](10G%20MAC%20Interface)
    * [nf10_mdio](MDIO-Engine)
    * [DMA](Dma Engine)
    * [nf10_router_output_port_lookup _(v1.10a)_](Router%20Output%20Port%20Lookup)
    * [nf10_bram_output_queues](BRAM-Output-Queues)
    * [nf10_input_arbiter](Input-Arbiter)
  * Xilinx AXI Peripheral
    * [axi_interconnect](http://www.xilinx.com/support/documentation/ip_documentation/ds768_axi_interconnect.pdf)
    * [axi_uartlite](http://www.xilinx.com/support/documentation/ip_documentation/axi_uartlite_ds741.pdf)
    * [axi_timebase_wdt](http://www.xilinx.com/support/documentation/ip_documentation/axi_timebase_wdt_ds763.pdf)
  * Microblaze Subsystem
    * [MicroBlaze](http://www.xilinx.com/tools/microblaze.htm)
    * [lmb_v10](http://www.xilinx.com/support/documentation/ip_documentation/lmb_v10.pdf)
    * [lmb_bram_if_cntlr](http://www.xilinx.com/support/documentation/ip_documentation/lmb_bram_if_cntlr.pdf)
    * [bram_block](http://www.xilinx.com/support/documentation/ip_documentation/bram_block.pdf)
    * [proc_sys_reset](http://www.xilinx.com/support/documentation/ip_documentation/proc_sys_reset.pdf)
    * [clock_generator](http://www.xilinx.com/support/documentation/ip_documentation/clock_generator.pdf)
  * Other
    * [diff_input_buf](http://www.xilinx.com/support/answers/19539.htm)

## Software
== Java GUI ==

The Java GUI allows the user to change entries in the Routing Table and ARP cache as well as the router's MAC and IP addresses. It also provides updates on counter values and graphs of throughput and much more. The GUI has a part that is written in C that provides the interface between the Java binaries and the driver. This native library is compiled from the nf2util.c file that contains the readReg and writeReg utilities used in the previous section. The library connects to the GUI using the Java Native Access (jna) library.

To build the GUI, first make sure that you have Sun's Java Development Kit (version &gt;=1.6.0) installed and make sure the java, javac, and jar binaries are in your path (otherwise, you can edit the Makefile under refernce_router/sw/host/gui to reflect the actual locations). Then cd into NetFPGA-10G-live/projects/reference_router/sw/host/gui and type make clean. Then type make. You should get output similar to below:
<pre>
make[1]: Entering directory `/home/jnaous/NF2/lib/C/common'
gcc -fpic -c nf2util.c
gcc -shared nf2util.o -o libnf2.so
make[1]: Leaving directory `/home/jnaous/NF2/lib/C/common'
Building java...
Done
Writing router gui manifest...
Building router jar...
Writing script to start router gui...
Writing event capturing router gui manifest...
Building event capturing router jar...
Writing script to start event capturing router gui...</pre>

To run the GUI for the router, cd into NetFPGA-10G-live/projects/reference_router/sw/host/gui and type ./router.sh. The GUI should pop-up. The GUI constantly polls the data it reads from the hardware. To make updates faster, you can change the update rate under the File menu at the top left.

The Quickstart Panel provides a summary of things that can be done with the hardware. There is also a tab for viewing statistics and a tab for details. 

== Command Line Interpreter ==

A standalone small CLI that allows you to change routing table entries, ARP cache entries, and other settings is also provided in case the user doesn't want to run SCONE. The CLI is under NetFPGA-10G-live/projects/reference_router/sw/host/cli. To build it, type make in that directory. You should see output similar to the following:
<pre>
gcc -g    -c -o cli.o cli.c
gcc -g    -c -o ../common/util.o ../common/util.c
gcc -lncurses  cli.o ../common/nf2util.o ../common/util.o ../common/reg_defines.h   -o cli
gcc -g    -c -o regdump.o regdump.c
gcc -lncurses  regdump.o ../common/nf2util.o ../common/reg_defines.h   -o regdump
gcc -g    -c -o show_stats.o show_stats.c
gcc -lncurses  show_stats.o ../common/nf2util.o ../common/util.o ../common/reg_defines.h   -o show_stats</pre>

For help on using the CLI, start it by typing ./cli and then type help in the CLI.

We invite you to extend this CLI and any of our software tools and contribute them back so we can expand our library and make it easier for anybody to use NetFPGA.

## Description

### HW side
The division of the hardware into modules was hinted in the previous section. Understanding these modules is essential in making the most of the available designs. The distributed projects in the NFP, including the Router, all follow the same modular structure. This design is a pipeline where each stage is a separate module. Please, refer to the Reference NIC project for more information.

The first stage in the pipeline consists of several queues which we call the Rx queues. These queues receive packets from IO physical ports (i.e., 10GMAC) and provide a unified interface (AXI) to the rest of the system.

In the main datapath, the first module a packet passes through is the Input Arbiter. The input arbiter decides which Rx queue to service next, and pulls the packet from that Rx queue and hands it to the next module in the pipeline: The output port lookup module. The output port lookup module is responsible for deciding which port a packet goes out of. Here it is actually implemented the router forwarding logic. The 32-entries TCAM where the LPM table is stored is consulted to find the next-hop-ip value. Such a value is then used in the 32-entried CAM (ARP table) to find the right destination MAC address. After that decision is made, the packet is then handed to the output queues module which stores the packet in the output queues corresponding to the output port until the Tx queue is ready to accept the packet for transmission.

The Tx queues are analogous to the Rx queues and they send packets out of the IO ports instead of receiving.

_Note: Actually, the reference router is not able to support the fully 40G line rate in the worst case scenario._

## How to: 

### CAM generation
All the information could be found [here](https://github.com/NetFPGA/NetFPGA-10G-live/blob/master/lib/hw/std/pcores/nf10_router_output_port_lookup_v1_00_a/README).