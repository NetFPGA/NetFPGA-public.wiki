## Name

loopback_test

## Location

projects/loopback_test

## IP Cores

  * NetFPGA-10G Specific cores
    * [nf10_10g_interface](/w/page/10G-MAC-Interface)
    * [nf10_mdio](/w/page/MDIO-Engine)
    * [nf10_axis_gen_check](/w/page/AXI4-Stream+Generator+and+Checker)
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

This example project shows the usage of the 10G Ethernet interface on NetFPGA-
10G board. Outside the FPGA, the interfaces are paired up using either Direct
Attach cable or 10GBASE-R optical fiber. Inside the FPGA, Two packet
generator/checkers are connected to two out of the four 10G interfaces while
the rest two are looped back together. MicroBlaze subsystem will poll the
statistics out of the packet generator/checkers and output them through the
UART interface.

## Usage

  1. Build the bitfile. Please read the README under projects/loopback_test/ for detailed instructions. This process will take up to an hour. However, you may skip this step if you have a pre-built bitfile available.
  2. Connect Port 0 to Port 1, and Port 2 and Port 3 on the NetFPGA-10G board using either Direct Attach cable or 10GBASE-R optical fiber.
  3. Connect UART to the serial port (RS232) on your PC. Open a terminal (PuTTY on Windows or minicom/gtkterm on Linux) and listen to your serial port.
  4. Download the bitfile to the FPGA and follow the instructions on the terminal (see the screenshot below).

![](loopback_test_screenshot.png)

## Block Diagram

**![](loopback_test.png)  
**

