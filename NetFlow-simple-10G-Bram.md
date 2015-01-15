## Name

netflow_simple_10g_bram

## Location

contrib-projects/netflow_simple_10g_bram

## Design Document

See the [design document](http://db.tt/hJv9CleV) for the full documentation.

## IP Cores

  * Project Specific cores
    * netflow_cache
    * netflow_export
  * NetFPGA-10G Specific cores
    * [nf10_10g_interface](10G-MAC-Interface)
    * [nf10_mdio](MDIO-Engine)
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

## Description

This project captures the active flows received on a 10 Gbps Ethernet interface and exports them via other 10 Gbps Ethernet interface using the NetFlow v5 protocol. For more information see the [design document](http://db.tt/hJv9CleV).

## Usage

  1. Build the bitfile. Please read the README under projects/netflow_simple_10g_bram/ for detailed instructions. You can also use the pre-built bitfile supplied with the code to skip this step.
  2. Follow Section 5 of the [design document](http://db.tt/hJv9CleV) for testing the design.

![](netflow_simple_10g_bram_test.png)

## Block Diagram

Please refer to the design document provided above for further details.
