## Name

DMA

## Version

v1.00a

## Type

pcore (HW)

## Location

netfpga-10g/lib/hw/contrib/pcores/dma_v1_00_a

## Interface Types

PCIe, AXI4-Stream, AXI

## Busses

M_AXIS:  Master AXI4-Stream (RX) bus, 64bit

S_AXIS:  Slave AXI4-Stream (TX) bus, 64bit

M_AXI:   Master AXI4-LITE bus, 32bit address, 32 bit data

S_AXI:   Slave AXI4-LITE bus, 32 bit address, 32 bit data

## Parameters

C_BASEADDR: Base address for the S_AXI interface

C_HIGHADDR: High address for the S_AXI interface

## Register map

There are 8 AXI registers (32 bit) implemented for test purposes. One can write any data into them and then read it out later. They do not affect the operation of the DMA in any way. These registers are located at: C_BASEADDR...C_BASEADDR+7

## Description

DMA 

## External references

1. AXI Spec: [http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.set.amba/index.html](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.set.amba/index.html)

2. Xilinx PCIe: [pcie_blk_plus_ug341.pdf](http://www.xilinx.com/support/documentation/ip_documentation/pcie_blk_plus/v1_15/pcie_blk_plus_ug341.pdf)

3. Xilinx AXI4-LITE master: [ds836_axi_master_lite.pdf](http://www.xilinx.com/support/documentation/ip_documentation/axi_master_lite/v2_00_a/ds836_axi_master_lite.pdf)
