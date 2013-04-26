## Name

reference_nic

## Location

projects/reference_nic

## IP Cores

  * NetFPGA-10G Specific cores
    * [nf10_10g_interface](10G%20MAC%20Interface)
    * [nf10_mdio](MDIO-Engine)
    * [DMA](Dma Engine)
    * [nf10_nic_output_port_lookup](NIC%20Output%20Port%20Lookup)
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

  * [Linux Ethernet Driver](NetFPGA-10G%20Reference%20NIC%20Ethernet%20Driver)

## Description

The division of the hardware into modules was hinted at in the previous section. Understanding these modules is essential in making the most of the available designs. The distributed projects in the NFP, including the NIC, all follow the same modular structure. This design is a pipeline where each stage is a separate module. A diagram of the pipeline is shown on the next section.

Packets first enter the device through the **nf10_10g_interface** block, which is an IP that combines Xilinx XAUI and 10G MAC IP cores, in addition to an AXI4-Stream adapter. The are 4 such blocks in the design, one per port. The packets arriving from the external 10G PHY over the XAUI interface are firstly transformed into XGMII signals by Xilinx XAUI core, those are next read in by Xilinx 10G MAC and finally transformed into AXI4-Stream. The TX side follows the exact same path but in the opposite direction.

The nf10_10g_interface blocks RX connects next to the **input arbiter** block. The input arbiter has five input interfaces: four from the nf10_10g_interface blocks and one from a DMA block (to be described later on). Each input to the arbiter connects to an input queue, which is in fact a small fall-through FIFO. 
The simple arbiter rotates between all the input queues in a round robin manner, each time selecting a non-empty queue and writing one full packet from it to the next stage in the data-path.

The first stage in the pipeline consists of several queues which we call the Rx queues. These queues receive packets from IO ports such as the Ethernet ports and the DMA port and provide a unified interface (AXI) to the rest of the system. The current design has 4 1G Ethernet Rx queues and 1 CPU DMA queue over PCIe (OPED RX). Notice that although we only have one physical DMA queue in Verilog, the 4 **virtual** DMA queues are distinguished by SRC_PORT/DST_PORT field in TUSER. See [standard IP interface spec](Standard-IP-Interfaces) for more information. Packets that arrive into CPU DMA virtual Rx Queue X are packets that have been sent by the software out of interface nf10cX.

In the main datapath, the first module a packet passes through is the [Input Arbiter](Input-Arbiter). The input arbiter decides which Rx queue to service next, and pulls the packet from that Rx queue and hands it to the next module in the pipeline: The output port lookup module. The output port lookup module is responsible for deciding which port a packet goes out of. After that decision is made, the packet is then handed to the output queues module which stores the packet in the output queues corresponding to the output port until the Tx queue is ready to accept the packet for transmission. For more information regarding output port lookup, please see here.

The Tx queues are analogous to the Rx queues and they send packets out of the IO ports instead of receiving. Tx queues are also interleaved so that packets sent out of User Data Path port 0 are sent to Ethernet Tx queue 0, and packets sent out of User Data Path port 1 are sent to CPU DMA Tx queue 0, and so on. Packets that are handed to **virtual** DMA Tx queue X pop out of interface nf2cX through OPED TX.

## Block Diagram

![](NetFPGA%2010G%20reference%201G%20NIC.png)

** **

** **

## Testing

The 10G NIC on NetFPGA is similar to other NICs. In the following sections, we will show how to run a iperf test between NetFPGA and another machine.

### Testing Hardware

To run the test, you need two machines, A and B. Let's say Machine A is equipped with NetFPGA and Machine B is equipped with a third-party 10G NIC.

Download the reference_nic bitfile from projects/reference_nic/bitfiles/reference_nic.bit. (Refer to [Production Test Manual](Production%20Test%20Manual) if you don't know how to download the bitfile and/or not setup JTAG cable yet.)

Connect Machine A and Machine B using a 10G cable. Assume we use nf0 (the port nearest to the PCI Express) on Machine A and eth1 on Machine B.

### Build and Install the NetFPGA-10G NIC Driver

Here is a [Quick Start](NIC%20Driver%20Quick%20Start).

### Setup IP address

On Machine A

    sudo ifconfig nf0 192.168.0.1

On Machine B

    sudo ifconfig eth1 192.168.0.2

### Test 1: Ping

On Machine A
    
    [hyzeng@machine_A ~]$ ping 192.168.0.2
    
    PING 192.168.0.2 192.168.0.2) 56(84) bytes of data.
    
    64 bytes from 192.168.0.2: icmp_req=1 ttl=50 time=1.04 ms
    
    64 bytes from 192.168.0.2: icmp_req=2 ttl=50 time=1.04 ms
    
    64 bytes from 192.168.0.2: icmp_req=3 ttl=50 time=1.04 ms
    
    64 bytes from 192.168.0.2: icmp_req=4 ttl=50 time=1.04 ms

### Test 2: iperf

iperf is a utility to measure the performance over an IP link.

First, make sure you have iperf installed on both machines. If not,
    
    sudo yum install iperf 

Setup iperf server on Machine A.
    
    iperf -s

Setup iperf client on Machine B.
    
    [hyzeng@machine_B ~]$ iperf -c 192.168.0.1
    
    ------------------------------------------------------------
    
    Client connecting to localhost, TCP port 5001
    
    TCP window size:  132 KByte (default)
    
    ------------------------------------------------------------
    
    [  3] local 192.168.0.2 port 52787 connected with 192.168.0.1 port 5001
    
    [ ID] Interval       Transfer     Bandwidth
    
    [  3]  0.0-10.0 sec  9.35 GBytes  935 Mbits/sec

** **