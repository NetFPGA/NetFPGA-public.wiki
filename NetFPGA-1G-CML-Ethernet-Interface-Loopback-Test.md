## Name

loopback_test_nf1_cml

## Location

projects/loopback_test_nf1_cml

## IP Cores

  * NetFPGA Specific cores
    * [nf1_cml_interface_v1_00_a](NetFPGA-1G-CML-nf1_cml_interface_v1_00_a)
    * [mdio_ctrl_v1_00_a](NetFPGA-1G-CML-mdio_ctrl_v1_00_a)
    * [nf10_axis_gen_check_v1_00_a](AXI4-Stream-Generator-and-Checker)
    * [dma_v1_20_a](NetFPGA-1G-CML-dma_v1_20_a)
  * Xilinx IP
    * [MicroBlaze](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_core/microblaze.html)
    * [mdm](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/debug_and_trace/microblaze_debug_module__mdm.html)
    * [axi_uartlite](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/peripheral__uart__spi__iic__gpio__other/axi_uart_lite.html)
    * [axi_timebase_wdt](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/peripheral__uart__spi__iic__gpio__other/axi_watchdog_timer__wdt.html)
    * [proc_sys_reset](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/processor_system_reset_module.html)
    * [clock_generator](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/clock_generator.html)
    * [axi_interconnect](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/processor_interface/axi_interconnect.html)
    * [lmb_v10](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/memory_interface/local_memory_bus.html)
    * [lmb_bram_if_cntlr](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/memory_interface/lmb_bram_interface_controller.html)
    * [bram_block](http://www.xilinx.com/support/index.html/content/xilinx/en/supportNav/ip_documentation/embedded_processing/memory_interface/block_ram__bram__block.html)

---

## Description

This example project shows the usage of the 1G Ethernet interfaces on NetFPGA-1G-CML board. Outside the FPGA, the interfaces are paired up using CAT-5e/CAT-6 Ethernet cables. Inside the FPGA, two packet generator/checkers are connected to two out of the four 1G interfaces while the remaining two interfaces are looped back together. MicroBlaze subsystem will poll the statistics out of the packet generator/checkers and output them through the UART interface.

## Usage

  1. Build the bitfile. Please read the README under projects/loopback_test_nf1_cml/ for detailed instructions. This process will take up to an hour. However, you may skip this step if you have a pre-built bitfile available.
  2. Connect Port 0 to Port 1, and Port 2 and Port 3 on the NetFPGA-10G board using CAT-5e/CAT-6 Ethernet cables.
  3. Connect the supplied PmodUSBUART to the top row of PMOD port JB. Connect the PmodUSBUART using the supplied USB cable to the PC. Open a terminal (PuTTY on Windows or minicom/gtkterm on Linux) and listen to your serial port.
  4. Download the bitfile to the FPGA and follow the instructions on the terminal (see the screenshot below).

![](loopback_test_screenshot.png)

## Block Diagram

![](loopback_test_1g.png)  