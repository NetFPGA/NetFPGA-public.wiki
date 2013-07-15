NetFPGA-10G leverages Xilinx's large AXI-based IP core library and builds all NetFPGA-10G native IP as AXI-compliant pcores. See [here](http://www.xilinx.com/ipcenter/axi4.htm) for more information on the AXI standard.

IP cores with a "nf10_" prefix were developed by the NetFPGA team, while those without this prefix were taken or derived from Xilinx IP. Many of these "non-nf10" pcores were modified from Xilinx IP so as to be synthesizable for Virtex-5 devices, since they were originally designed to be Virtex-6 specific. We do not have documentation here for those types of pcores, but rather defer to Xilinx for such information. For more details on how we were able to port these pcores to Virtex-5, please see the document "[Port an AXI IP to Virtex-5 device](Port-an-AXI-IP-to-Virtex-5-device)".

  * [10G MAC Interface](10G-MAC-Interface)
  * [1G MAC Interface](1G-MAC-Interface)
  * [AXI4-Stream Packet Generator/Checker](AXI4-Stream-Generator-and-Checker)
  * [MDIO Engine](MDIO-Engine)
  * [Input Arbiter](Input-Arbiter)
  * [BRAM Ouput Queues](BRAM-Output-Queues)
  * [NIC Output Port Lookup](NIC%20Output%20Port%20Lookup)
  * [OPED](OPED)
  * [AXI4-Stream Width Converter](AXI4-Stream-Width-Converter)
  * [SRAM FIFO](SRAM-FIFO)
  * [Switch Output Port Lookup](Switch-Output-Port-Lookup) _new!_

Here is some information that may be useful for IP development

  * [How to Create a Custom AXI IP](How-to-Create-a-Custom-AXI-IP)
  * [Port an AXI IP to Virtex-5 device](Port-an-AXI-IP-to-Virtex-5-device)

  
## Contributions

  * [AXI4-Stream and Packet Bus Bridge](AXI4-Stream-and-Packet-Bus-Bridge)
  * [AXI4-Lite and Register Bus Bridge](AXI4-Lite-and-Register-Bus-Bridge)
  * [NetFPGA-1G NIC Port](NetFPGA-1G-NIC-Port)
  * [NetFPGA-1G Switch Port](NetFPGA-1G-Switch-Port)
  * [NetFPGA-1G Port Template](NetFPGA-1G-Port-Template)
  * [DMA Engine](Dma-engine)
  * [Simple Switch](Simple-Switch) _new!_
  * [ARP Reply] (ARP-Reply) _new!_
  * [Encap] (Encap) _new!_
  * [Decap] (Decap) _new!_
  * [Register IO](Register-IO) _new!_
  * [Memcached Client](Memcached-Client) _new!_