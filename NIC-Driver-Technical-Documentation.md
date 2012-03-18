# NIC Driver Technical Documentation
This documentation on the NetFPGA10G Reference NIC Linux Driver covers the following:

* Basic data flow between userspace applications, the kernel driver, and the NetFPGA10G card.
* Buffer allocation and management in the driver.
* Description of the major data structures in the driver related to NetFPGA10G implementation.

# Dataflow
Packets flow bidirectionally between user applications and the NetFPGA10G card, passing through the driver. The driver by itself however, does not directly interact with either userspace applications or the NetFPGA10G card. Rather, sitting between the driver and the userspace application lies the Linux kernel network stack and all it's magical wonderfulness. Between the driver and the NetFPGA10G card lies your computer's hardware DMA system, which has magical wonderfulness of it's own. Each of these systems has a set of well defined interfaces into which the driver plugs itself into. This documentation is primarily concerned with data flow across these interfaces.

## Driver and Networking Stack
### Packets from the Network Stack to the Driver
The interface between the driver and the networking stack is very straightforward. For packets coming into the driver from the kernel, the kernel calls this function in the driver:

static nf10_ndo_start_xmit(struct sk_buff *skb, struct net_device *netdev)

The packet is contained in struct sk_buff. This function, upon receiving a packet from the kernel, will, in brief, store the packet in a ring buffer and initiate a DMA transfer. In the section "Driver and DMA" we'll talk about the DMA transfer. The section on buffering talks about, well, the buffering.

### Packets from the Driver to the Network Stack
For packets going from the driver into the kernel, the process is slightly more complex. When the driver discovers packets to be received (this is done by polling), the driver will schedule a NAPI polling event using the kernel's napi_schedule() function (this occurs in the driver's function rx_poll_timer_cb()). The kernel will then eventually call the following function in the driver:

static int nf10_napi_struct_poll(struct napi_struct *napi, int budget)

to suck out all the packets that it can from the DMA receive buffer in the driver.

## Driver and DMA