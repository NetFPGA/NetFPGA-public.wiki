# NIC Driver Technical Documentation
This documentation on the NetFPGA10G Reference NIC Linux Driver covers the following:

* Basic data flow between userspace applications, the kernel driver, and the NetFPGA10G card.
* Buffer allocation and management in the driver.
* Description of the major data structures in the driver related to NetFPGA10G implementation.

# Dataflow
Packets flow bidirectionally between user applications and the NetFPGA10G card, passing through the driver. The driver by itself however, does not directly interact with either userspace applications or the NetFPGA10G card. Rather, sitting between the driver and the userspace application lies the Linux kernel network stack and all it's magical wonderfulness. Between the driver and the NetFPGA10G card lies your computer's hardware DMA system, which has magical wonderfulness of it's own. Each of these systems has a set of well defined interfaces into which the driver plugs itself into. This documentation is primarily concerned with data flow across these interfaces.

## testing