## Name

reference_switch_nf1_cml

## Location

projects/reference_switch_nf1_cml

## IP Cores

  * NetFPGA Specific cores
    * [nf1_cml_interface_v1_00_a](NetFPGA-1G-CML-nf1_cml_interface_v1_00_a)
    * [mdio_ctrl_v1_00_a](NetFPGA-1G-CML-mdio_ctrl_v1_00_a)
    * [nf10_axis_gen_check_v1_00_a](AXI4-Stream-Generator-and-Checker)
    * [dma_v1_20_a](NetFPGA-1G-CML-dma_v1_20_a)
    * [nf10_switch_output_port_lookup v1_10_a](Switch%20Output%20Port%20Lookup)
    * [nf10_bram_output_queues](BRAM-Output-Queues-with-registers)
    * [nf10_input_arbiter](Input-arbiter-with-registers)

  * Xilinx IP
    * [MicroBlaze](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_core/microblaze.html)
    * [mdm](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/debug_and_trace/microblaze_debug_module__mdm.html)
    * [axi_uartlite](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/peripheral__uart__spi__iic__gpio__other/axi_uart_lite.html)
    * [axi_timebase_wdt](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/peripheral__uart__spi__iic__gpio__other/axi_watchdog_timer__wdt.html)
    * [axi_intc](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/axi_interrupt_controller.html)
    * [proc_sys_reset](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/processor_system_reset_module.html)
    * [clock_generator](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/clock_generator.html)
    * [axi_interconnect](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/axi_interconnect.html)
    * [lmb_v10](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/memory_interface/local_memory_bus.html)
    * [lmb_bram_if_cntlr](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/memory_interface/lmb_bram_interface_controller.html)
    * [bram_block](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/memory_interface/block_ram__bram__block.html)

## Software

  * [Linux Ethernet Driver](NetFPGA-10G%20Reference%20NIC%20Ethernet%20Driver)

---

## Description


The division of the hardware into modules was hinted in the previous section.
Understanding these modules is essential in making the most of the available
designs. The distributed projects in the NFP, including the Switch, all follow
the same modular structure. This design is a pipeline where each stage is a
separate module. Please, refer to the Reference NIC project for more
information.

The first stage in the pipeline consists of several queues which we call the Rx
queues. These queues receive packets from IO physical ports (i.e., 1G MAC) and
provide a unified interface (AXI) to the rest of the system.

In the main datapath, the first module a packet passes through is the Input
Arbiter. The input arbiter decides which Rx queue to service next, and pulls
the packet from that Rx queue and hands it to the next module in the pipeline:
The output port lookup module. The output port lookup module is responsible for
deciding which port a packet goes out of. Here it is actually implemented the
learning CAM switch logic. The 16-entries CAM table is consulted to make the
frame forwarding decision. It learns MAC addresses from the source address of
Ethernet frames on the ports. After that decision is made, the packet is then
handed to the output queues module which stores the packet in the output queues
corresponding to the output port until the Tx queue is ready to accept the
packet for transmission.

The Tx queues are analogous to the Rx queues and they send packets out of the
IO ports instead of receiving.

###### CAM generation

All the informations could be found [here](https://github.com/NetFPGA/NetFPGA-1G-CML-live/blob/master/lib/hw/std/pcores/nf10_switch_output_port_lookup_v1_10_a/README).

##### Testing

Each projects has some features that are verified by doing [Simulation
tests](NetFPGA%2010G%20Simulations) and [HW tests](HW-Tests). The test
infrastructure is based on the python. You can find the tests inside the
``projects/{project_name}/test`` folder.

##### Testing hardware using two or more machines

To run the test, you need two machines, A and B. Let's say Machine A is
equipped with NetFPGA and Machine B is equipped with a third-party 1G
dual-port NIC.

Download the reference_switch_nf1_cml bitfile from
projects/reference_switch_nf1_cml/bitfiles/reference_switch_nf1_cml.bit. (Refer
to the Reference Manual if you don't know how to download the bitfile and/or
setup the JTAG cable yet)

Connect Machine A and Machine B using two cat-5e or better cables. Assume we
use nf0 (the port nearest to the PCI Express) and nf1 on Machine A and eth1 and
eth2 on Machine B. Generate packets from eth1 with given MAC addresses (let's
say, dest-MAC = x and src-MAC = y). Check that all the NetFPGA physical ports
send back the packet. Then, generate from eth2 packets with dest-MAC = y and
src-MAC = x. You will be able to see that only nf0 will forward back packets.
