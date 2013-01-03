## Name

arp_reply

## Location

contrib-projects/arp_reply

## IP Cores

  * NetFPGA-10G Specific cores
    * [nf10_10g_interface](10G%20MAC%20Interface)
    * [nf10_mdio](MDIO-Engine)
    * [dma](Dma-engine)
    * [nf10_nic_output_port_lookup](NIC%20Output%20Port%20Lookup)
    * [nf10_bram_output_queues](BRAM-Output-Queues)
    * [nf10_input_arbiter](Input-Arbiter)
    * [nf10_arp_reply](ARP-Reply)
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

  * [Driver and User Apps](NIC-driver)

## Description

This is a testing project for the arp_reply module. This project added the arp_reply module into the NIC data path. It can reply ARP requests according to the IP-MAC address pairs set in the configuration registers.

## Block Diagram

![arp_reply](http://priv.hiphotos.baidu.com/album/s%3D1600%3Bq%3D90/sign=d4fe2d27a786c9170c03563ff90d4bbe/21a4462309f79052d9168ee10cf3d7ca7acbd5e0.jpg?psign=df1bfbe728381f302b3bf199a92883696e061d950b7bd833)

## Testing

In the following sections, we will show how to test the ARP reply module on the NetFPGA.

### Testing Hardware

To run the test, you need two machines, A and B. Let's say Machine A is equipped with NetFPGA and Machine B is equipped with a third-party 10G NIC.

Download the arp_reply bitfile from contrib-projects/arp_reply/bitfiles/arp_reply.bit. (Refer to [Production Test Manual](Production%20Test%20Manual) if you don't know how to download the bitfile and/or not setup JTAG cable yet.)

Connect Machine A and Machine B using a 10G cable. Assume we use nf0 (the port nearest to the PCI Express) on Machine A and eth1 on Machine B.

### Build and Install the NIC Driver

Make the driver in the sw/host/driver directory and insert it as a module.

    cd sw/host/driver
    make
    sudo insmod nf10.ko
    dmesg

If everything went smoothly dmesg will output that nf10 device is ready.

### Setup IP address

On Machine A

    sudo ifconfig nf0 192.168.1.1

On Machine B

    sudo ifconfig eth1 192.168.1.2

### Test 1: Reading the configuration registers

The base address of the ARP reply module in this project is 0x78a00000.

On Machine A, under folder arp_reply/sw/host/apps
    
    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00000

    AXI reg 0x78a00000=0x6401a8c0

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00001

    AXI reg 0x78a00001=0x33445566

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00002

    AXI reg 0x78a00002=0x1122

The above says the default first IP-MAC address pair is 192.168.1.100 --- 66:55:44:33:22:11.

Still on machine A, under folder arp_reply/sw/host/apps

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00010

    AXI reg 0x78a00010=0x6501a8c0

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00011

    AXI reg 0x78a00011=0x44556677

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00012

    AXI reg 0x78a00012=0x2233

The above says the default second IP-MAC address pair is 192.168.1.101 --- 77:66:55:44:33:22.

### Test 2: Setting the configuration registers

On machine A, under folder arp_reply/sw/host/apps

    [gengyl08@hunan apps]$ sudo ./wraxi 0x78a00010 0x0a01a8c0

    [gengyl08@hunan apps]$ sudo ./wraxi 0x78a00011 0x12345678

    [gengyl08@hunan apps]$ sudo ./wraxi 0x78a00012 0x3210

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00010

    AXI reg 0x78a00010=0xa01a8c0

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00011

    AXI reg 0x78a00011=0x12345678

    [gengyl08@hunan apps]$ sudo ./rdaxi 0x78a00012

    AXI reg 0x78a00012=0x3210

The above sets the second IP-MAC address pair to 192.168.1.10 --- 87:65:43:21:10:32 and tests it.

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