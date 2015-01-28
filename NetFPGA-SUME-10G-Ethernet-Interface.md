## Name

nf_sume_10g_interface

## Version

v1.00

## Type

lib:hw:cores

## Location

lib/hw/cores/nf_sume_10g_interface

## Interface Types

AXI-Lite (Slave): xilinx.com:interface:aximm_rtl:1.0

AXI-Stream (Master/Slave): xilinx.com:interface:axis_rtl:1.0

## Buses

## Parameters

## Block Diagram

## Register Map

| Index | Offset | Name | R/W | Description |
|-------|--------|------|-----|-------------|
|   0   | 0x0000 | counter_reset | R/W | Reset Counters |
|   1   | 0x0004 | bad_frames_counter | RO | Rx Bad Frame Counter |
|   2   | 0x0008 | good_frames_counter | RO | Rx Good Frame Counter |
|   3   | 0x000C | bytes_from_mac | RO | Total Bytes received from MAC (including bad frames) |
|   4   | 0x0010 | rx_enqueued_pkts | RO | Rx Bad Frame Counter |
|   5   | 0x0014 | rx_enqueued_bytes | RO | Rx Bad Frame Counter |
|   6   | 0x0018 | rx_dequeued_pkts | RO | Rx Bad Frame Counter |
|   7   | 0x001C | rx_dequeued_bytes | RO | Rx Bad Frame Counter |
|   8   | 0x0020 | tx_enqueued_pkts | RO | Rx Bad Frame Counter |
|   9   | 0x0024 | tx_enqueued_bytes | RO | Rx Bad Frame Counter |
|   10  | 0x0028 | tx_dequeued_pkts | RO | Rx Bad Frame Counter |
|   11  | 0x002C | tx_dequeued_bytes | RO | Rx Bad Frame Counter |
|   12  | 0x0030 | rx_pkts_in_queue | RO | Rx Bad Frame Counter |
|   13  | 0x0034 | rx_bytes_in_queue | RO | Rx Bad Frame Counter |
|   14  | 0x0038 | tx_pkts_in_queue | RO | Rx Bad Frame Counter |
|   15  | 0x003C | tx_bytes_in_queue | RO | Rx Bad Frame Counter |
|   16  | 0x0040 | rx_pkts_dropped | RO | Rx Bad Frame Counter |
|   17  | 0x0044 | rx_bytes_dropped | RO | Rx Bad Frame Counter |
|   18  | 0x0048 | version | RO | Rx Bad Frame Counter |
|   19  | 0x004C | reserved | RO | Rx Bad Frame Counter |
|   20  | 0x0050 | mac_configuration_vector[32:0] | RO | Rx Bad Frame Counter |
|   21  | 0x0054 | mac_configuration_vector[32:0] | RO | Rx Bad Frame Counter |
|   22  | 0x0058 | mac_configuration_vector[32:0] | RO | Rx Bad Frame Counter |
|   23  | 0x0050 | mac_configuration_vector[32:0] | RO | Rx Bad Frame Counter |
|   24  | 0x0054 | mac_configuration_vector[32:0] | RO | Rx Bad Frame Counter |
|   25  | 0x0058 | mac_configuration_vector[32:0] | RO | Rx Bad Frame Counter |


## Description

## Sub-Core Reference

## Licenses

## External References