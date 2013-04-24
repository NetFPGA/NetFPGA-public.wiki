## Name

ported_nic_oped_1g

## Location

contrib-projects/ported_nic_oped_1g

## IP Cores

  * NetFPGA-10G Specific cores
    * [nf10_1g_interface](1G%20MAC%20Interface)
    * [nf10_mdio](MDIO-Engine)
    * [OPED](OPED)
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
  * Contribution
    * [nf10_axis_pbs_bridge](AXI4-Stream-and-Packet-Bus-%28nf1g%29-Bridge)
    * [nf10_axilite_rbs_bridge](AXI4-Lite-and-Register-Bus-%28nf1g%29-Bridge)
    * [nf1g_nic_port](NetFPGA-1G-NIC-Port)
  * Other
    * [diff_input_buf](http://www.xilinx.com/support/answers/19539.htm)

## Software

  * [Linux Ethernet Driver](/NetFPGA-10G%20Reference%20NIC%20Ethernet%20Driver)

## Description

For information on the NetFPGA-1G NIC module and how to port it on the new 10G platform, visit [1G Reference Pipeline](http://netfpga.org/foswiki/bin/view/NetFPGA/OneGig/ReferenceNICWalkthrough#Reference_Pipeline) and [NetFPGA-1G Ported Switch 10G](NetFPGA-1G-Ported-Switch-10G) respectively. 

## Block Diagram

![](netfpga-1g%20nic%20port.png)

** **

** **

## Testing

The ported 1G NIC on NetFPGA is similar to other NICs. In the following sections, we will show how to run a iperf test between NetFPGA and another machine.

### Testing Hardware

To run the test, you need two machines, A and B. Let's say Machine A is equipped with NetFPGA and Machine B is equipped with a third-party 1G NIC.

Download the proted_nic_1g bitfile from contrib-projects/ported_nic_1g/bitfiles/ported_nic_1g.bit. (Refer to [Production Test Manual](Production%20Test%20Manual) if you don't know how to download the bitfile and/or not setup JTAG cable yet.)

Connect Machine A and Machine B using a 1G cable (you will need a[ SFP-CAT5 converter](Verified%201G%20and%2010G%20cables) if you use regular CAT5/6 copper cable). Assume we use nf0 (the port nearest to the PCI Express) on Machine A and eth1 on Machine B.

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