## Name

nf10_10g_interface

## Version

v1.00a

## Type

pcore (HW)

## Location

netfpga-10g/lib/hw/std/pcores/nf10_10g_interface_v1_00_a/

## Interface Types

XAUI, AXI4-Stream

## Busses

M_AXIS:  Master AXI4-Stream (RX) bus, 64bit

S_AXIS:  Slave AXI4-Stream (TX) bus, 64bit

M_AXIS_ERR:  Master AXI4-Stream (ERR) bus, 0bit, [handshake only](/w/page
/Standard-IP-Interfaces)

## Parameters

C_XAUI_REVERSE: Must be 1 for Port 0, 1, 2; 0 for Port 3. Please consult the
schematic for more information

C_XAUI_CONFIGURATION: XAUI configuration vector. See [Xilinx XAUI core
documentation](http://www.xilinx.com/products/ipcenter/XAUI.htm) for more
information.

C_XGMAC_CONFIGURATION: 10G Ethernet MAC configuration vector. See [Xilinx 10G
Ethernet MAC core documentation](http://www.xilinx.com/products/ipcenter/DO-
DI-10GEMAC.htm) for more information.

C_M_AXIS_DATA_WIDTH: Data width of the master AXI4-Stream (RX) bus. Must be 64

C_S_AXIS_DATA_WIDTH: Data width of the slave AXI4-Stream (TX) bus. Must be 64

## Register map

No registers are implemented for v1.00a.

## Description

This pcore is a combination of Xilinx
[XAUI](http://www.xilinx.com/products/ipcenter/XAUI.htm) and [10G
MAC](http://www.xilinx.com/products/ipcenter/DO-DI-10GEMAC.htm) IP cores, in
addition to an AXI4-Stream adapter. Incoming XAUI signals from AEL2005 are
firstly transformed into XGMII signals by Xilinx XAUI core. The XGMII signals
are read in by Xilinx 10G MAC and finally transformed into AXI4-Stream. The TX
side follows the exact same path but in the opposite direction.

There is one additional AXI4-Stream bus for transmitting bad_frame signal
provided by Xilinx 10G MAC. For more information about NetFPGA Standard IP
Interfaces, please see [here](/w/page/Standard-IP-Interfaces).

## **Licenses**

To build a bistream with this core included, the end-user must obtain a
license for the Xilinx 10G MAC. Universities can usually obtain a free license
through the Xilinx University Program. Please follow the procedure as
described in [Licensing](/w/page/Licensing).

## External references

1. AXI Spec: [http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.set.
amba/index.html](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.s
et.amba/index.html)

2. Xilinx XAUI: [http://www.xilinx.com/products/ipcenter/XAUI.htm](http://www.
xilinx.com/products/ipcenter/XAUI.htm)

3. Xilinx 10G MAC: [http://www.xilinx.com/products/ipcenter/DO-DI-
10GEMAC.htm](http://www.xilinx.com/products/ipcenter/DO-DI-10GEMAC.htm)

