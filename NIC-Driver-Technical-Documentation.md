# NIC Driver Technical Documentation
This documentation on the NetFPGA-10G Reference NIC Linux Driver covers the following:

* Foreword: Documentation Scope and Audience
* Driver and Device Initialization
* Packet Buffers, Structure and Management
* Life of a Packet, Receiving and Transmitting
* Locks in the Driver
* Reading and Writing Registers

# Foreword: Documentation Scope and Audience
The purpose of this documentation is to provide a technical overview of the most important components of the driver, primarily focusing on aspects particular to its implementation for NetFPGA-10G. While general kernel interfaces and common data structures have not been of primary concern in the scope of this document, references have been made where possible for the unfamiliar reader. The ideal audience for this documentation, therefore, would have some degree of experience with writing Linux network drivers, although such experience is not required to understand the majority of the contents.

# Driver and Device Initialization
This section discusses initialization and is divided into two parts: driver initialization and device initialization. Driver initialization focuses on initialization of driver structures and callbacks, while device initialization focuses on setting up the NetFPGA-10G device.

## Driver Initialization
Upon driver loading, the kernel will call the following function:

```
/* Initialization. */
static int __init nf10_eth_driver_init(void)
```

It's primarily in this function that all of the initialization is done for the driver, and here we'll walk through the basic steps.

The first thing we do is allocate `NUM_NETDEVS` network device structures (struct net_device) and set their MAC addresses. These are called `nf10_netdevs[0 - NUM_NETDEVS-1]`. For a single NetFPGA-10G device `NUM_NETDEVS` is 4, although for a box with many NetFPGA-10G cards this number can changed to suite the total number of interfaces present.

```
    /* Allocate the network interfaces. */
    for(i = 0; i < NUM_NETDEVS; i++) {
        nf10_netdevs[i] = alloc_netdev(0, "nf%d", nf10_netdev_init);
    }

    mac_addr_len = nf10_netdevs[0]->addr_len;
    char mac_addr[mac_addr_len+1];

    /* Set network interface MAC addresses. */
    for(i = 0; i < NUM_NETDEVS; i++) {
        memset(mac_addr, 0, mac_addr_len+1);
        snprintf(&mac_addr[1], mac_addr_len, "NF%d", i);
        memcpy(nf10_netdevs[i]->dev_addr, mac_addr, mac_addr_len);
    }
```

The result is that after initialization and bringing up the interfaces, the MAC addresses will look something like:

```
nf0  Link encap:Ethernet  HWaddr 00:4E:46:30:00:00 
nf1  Link encap:Ethernet  HWaddr 00:4E:46:31:00:00 
nf2  Link encap:Ethernet  HWaddr 00:4E:46:32:00:00 
nf3  Link encap:Ethernet  HWaddr 00:4E:46:33:00:00 
```

Note that we allocate the net_devices with `nf10_netdev_init` as the initialization function. The kernel will call this function to setup the net_devices method pointers and various properties. See below:

```
void nf10_netdev_init(struct net_device *netdev)
{
    ether_setup(netdev);
    netdev->netdev_ops  = &nf10_netdev_ops;
    netdev->watchdog_timeo = 5 * HZ;
}
```

Where `nf10_netdev_ops` contains the following functions at the time of writing:

```
static const struct net_device_ops nf10_netdev_ops = {
    .ndo_open               = nf10_ndo_open,
    .ndo_stop               = nf10_ndo_stop,
    .ndo_start_xmit         = nf10_ndo_start_xmit,
    .ndo_tx_timeout         = nf10_ndo_tx_timeout,
    .ndo_get_stats          = nf10_ndo_get_stats,
    .ndo_set_mac_address    = nf10_ndo_set_mac_address,
};
```

Following on, the driver will add a NAPI polling mechanism to the 0th network device:

```
    /* Add NAPI structure to the device. */
    /* Since we have NUM_NETDEVS net_devices, we just use the 1st one for implementing polling. */
    netif_napi_add(nf10_netdevs[0], &nf10_napi_struct, nf10_napi_struct_poll, RX_POLL_WEIGHT);
```

NAPI stands for "New API" and is a mechanism used for interrupt mitigation and efficient packet throttling when receiving packets on high speed networking devices (see here: [NAPI](http://www.linuxfoundation.org/collaborate/workgroups/networking/napi)). In summary NAPI helps to suppress floods of interrupts on 10G devices (a single 10G interface could potentially receive ~20Mpps of traffic) as well as provide a mechanism for the kernel's networking stack to apply back pressure at the driver level when it gets overloaded (it's more efficient for the system to drop packets earlier in the stages of processing if it already knows it can't handle them, otherwise it's wasting effort). Given the NetFPGA-10G's potential for receiving 40G of traffic at once, NAPI was therefore chosen as the high performance packet receiving mechanism in the driver. Please note, however, that since interrupts at the time of writing have yet to be implemented in the hardware, a polling mechanism is used in its place until interrupts are available. How this all works is beyond the discussion of initialization so a detailed explanation is not provided here. To learn about how NAPI has been implemented and used in the driver, however, please see the section on receiving packets.

After calling the above function, the callback `nf10_napi_struct_poll` is registered to the `nf10_napi_struct` structure (struct napi_struct), and the `nf10_napi_struct` structure is registered to the 0th net_device structure in the driver. The relationship between the `nf10_napi_struct` and the net_device to which it's registered is actually arbitrary. The important thing to know is that when the driver's polling mechanism discovers packets ready to be received, the driver will schedule a NAPI polling event using the `nf10_napi_struct` structure like this:

```
napi_schedule(&nf10_napi_struct);
```

Which will result in the kernel scheduling a call to:

```
/* Slurp up packets. */
static int nf10_napi_struct_poll(struct napi_struct *napi, int budget)
```

Which will then receive at most `budget` number of packets (it is through `budget` and scheduling calls to `nf10_napi_struct_poll()` that the kernel controls back pressure). Again, please see the section on receiving packets for more details.

After having allocated the net_devices, set their MAC addresses, and setup NAPI on `nf10_netdevs[0]`, the driver registers the devices with the kernel like so:

```
    /* Register the network interfaces. */
    for(i = 0; i < NUM_NETDEVS; i++) {
        register_netdev(nf10_netdevs[i]);
    }
```

The next step in initialization is registering a Generic Netlink Family and associated operations:

```
    /* Register our Generic Netlink family. */
    genl_register_family(&nf10_genl_family);

    /* Register operations with our Generic Netlink family. */
    for(i = 0; i < ARRAY_SIZE(genl_all_ops); i++) {
        genl_register_ops(&nf10_genl_family, genl_all_ops[i]);
    }
```

Put simply, Generic Netlink is an interface that allows userspace applications to communicate with kernel modules including drivers using messages (for detailed documentation please see [here](http://www.linuxfoundation.org/collaborate/workgroups/networking/genericnetlinkhowto)). In the NetFPGA-10G driver Generic Netlink was originally used for developing an easily extendable userspace debugging tool allowing a developer to test and probe the driver via a command line application called driver_ctrl. Later on register reading and writing functionality was added across Generic Netlink, and a dynamic library was developed (called nf10_reg_lib) providing access to these functions for applications. In the driver the GENL register reading and writing functions are called `genl_ops_reg_rd` and `genl_ops_reg_wr`, and are included in the `genl_all_ops[]` array:

```
static struct genl_ops *genl_all_ops[] = {
    .
    .
    &genl_ops_reg_rd,
    &genl_ops_reg_wr,
    .
    .
};
```

For a detailed discussion on how this works, please see the section on Reading and Writing Registers.

Continuing on, the driver creates a file in /proc/driver called "nf10_eth_driver" for the use of debugging:

```
    create_proc_read_entry("driver/nf10_eth_driver", 0, NULL, read_proc, NULL);
```

When this file is read, `read_proc()` is called and fills a buffer with information to output to the user, handy for debugging. The `read_proc()` function looks like this:

```
/* Called to fill @buf when user reads our file in /proc. */
int read_proc(char *buf, char **start, off_t offset, int count, int *eof, void *data)
```

Next we enable NAPI (required by NAPI):

```
    /* Enable NAPI. */
    napi_enable(&nf10_napi_struct);
```

And finally register the driver:

```
    /* Register the pci_driver.
     * Note: This will succeed even without a card installed in the system. */
    pci_register_driver(&nf10_pci_driver);
```

The `nf10_pci_driver` structure actually represents the driver itself, and in the driver is setup like this:

```
static struct pci_driver nf10_pci_driver = {
    .name       = "nf10_eth_driver: pci_driver",
    .id_table   = id_table,
    .probe      = probe,
    .remove     = remove,
};
```

When this structure is registered via `pci_register_driver()`, the kernel will search for the NetFPGA-10G card in the system. It searches based on what's inside the `id_table` field of the `nf10_pci_driver`. In the NetFPGA-10G driver, `id_table` looks like this:

```
/* These are the IDs of the PCI devices that this Ethernet driver supports. */
static struct pci_device_id id_table[] = {
    { PCI_DEVICE(PCI_VENDOR_ID_NF10, PCI_DEVICE_ID_NF10_REF_NIC), }, /* NetFPGA-10G Reference NIC. */
    { 0, }
};
```

It is a composition of the NetFPGA-10G card's PCI Vendor ID and PCI Device ID (which are set in the PCIe core in the FPGA). During boot the computer scans the PCIe bus for cards and registers their information with the system. Later on when this device driver is loaded and `pci_register_driver()` is called, the computer checks `nf10_pci_driver.id_table` against the list of cards and if a match is found, will call `nf10_pci_driver.probe()`. It is in the `probe()` function that device initialization begins, and is documented in the following section.

## Device Initialization
Device initialization occurs in the function `probe()`:

```
static int probe(struct pci_dev *pdev, const struct pci_device_id *id)
```

`probe()` is called if when `pci_register_driver()` is called, the device with which our driver is associated is found in the system, and is responsible for initializing that device.

The very first thing that is done is to turn on the `HW_FOUND` bit in the `hw_state` variable:

```
   /* The hardware has been found. */
    hw_state |= HW_FOUND;
```

The `hw_state` variable is used in the driver to keep track of the state of the hardware. At the time of writing hw_state has two state bits:

```
/* Hardware state flags. */
#define HW_FOUND        0x00000001
#define HW_INIT         0x00000002
```

Where `HW_FOUND` indicates presence of hardware, and `HW_INIT` indicates successful initialization of hardware.

The next step is to enable the PCI device and enable DMA functionality:

```
    /* Enable the device. pci_enable_device() will do the following (ref. PCI/pci.txt kernel doc):
     *     - wake up the device if it was in suspended state
     *     - allocate I/O and memory regions of the device (if BIOS did not)
     *     - allocate an IRQ (if BIOS did not) */
    pci_enable_device(pdev);

    /* Enable DMA functionality for the device.
     * pci_set_master() does this by (ref. PCI/pci.txt kernel doc) setting the bus master bit
     * in the PCI_COMMAND register. pci_clear_master() will disable DMA by clearing the bit.
     * This function also sets the latency timer value if necessary. */
    pci_set_master(pdev);
```

These functions are non-NetFPGA specific, but rather apply to all PCI devices. For further documentation on their use and function please see PCI/pci.txt in the kernel documentation (here's a [link](http://www.mjmwired.net/kernel/Documentation/PCI/pci.txt). See section 3.1). 

Continuing on,

```
    /* Mark BAR0 MMIO region as reserved by this driver. */
    pci_request_region(pdev, BAR_0, driver_name);

    /* Remap BAR0 MMIO region into our address space. */
    bar0_base_va = pci_ioremap_bar(pdev, BAR_0);
```

The first line `pci_request_region()` simply stakes a claim on BAR_0 for our driver so that only it can access that region (see [section 3.2](http://www.mjmwired.net/kernel/Documentation/PCI/pci.txt)). If anyone else is accessing the region it will throw an error. The second line `pci_ioremap_bar()` maps the BAR_0 memory region into a space that the driver can use. We will get to what this space looks like later on.

To prepare for allocating RX and TX DMA regions, the driver first sets the DMA mask (see [Documentation/DMA-API.txt](http://www.mjmwired.net/kernel/Documentation/DMA-API.txt) Part Ic).

```
    err = dma_set_mask(&pdev->dev, DMA_BIT_MASK(32));
    err = dma_set_coherent_mask(&pdev->dev, DMA_BIT_MASK(32));
```

In brief, the first function `dma_set_mask()` just tells the kernel our device can only access the lower 32-bit addressable region of memory, so when we get around to allocating DMA regions, they need to be taken from that space. The second function `dma_set_coherent_mask()` tells the kernel that we want that future DMA memory to be coherent with the processor cache. 

Now the driver can allocate DMA accessible regions, and it does so using the function `dma_alloc_coherent()`. It allocates one DMA region for storing RX packets from the device, and one DMA region for storing TX packets from the kernel. 

```
    for(dma_cpu_bufs = DMA_CPU_BUFS; dma_cpu_bufs >= MIN_DMA_CPU_BUFS; dma_cpu_bufs /= 2) {
        dma_region_size = ((DMA_BUF_SIZE + OCDP_METADATA_SIZE + sizeof(uint32_t)) * dma_cpu_bufs);

        /* Allocate TX DMA region. */
        tx_dma_reg_va = dma_alloc_coherent(&pdev->dev, dma_region_size, &tx_dma_reg_pa, GFP_KERNEL | __GFP_NOWARN);
        if(tx_dma_reg_va == NULL)
            /* Try smaller allocation. */
            continue;

        /* Allocate RX DMA region. */
        rx_dma_reg_va = dma_alloc_coherent(&pdev->dev, dma_region_size, &rx_dma_reg_pa, GFP_KERNEL | __GFP_NOWARN);
        if(rx_dma_reg_va == NULL) {
            dma_free_coherent(&pdev->dev, dma_region_size, tx_dma_reg_va, tx_dma_reg_pa);
            /* Try smaller allocation. */
            continue;
        }

        /* Both memory regions have been allocated successfully. */
        break;
    }
```

`DMA_CPU_BUFS` is the ideal number of buffers to allocate, and `MIN_DMA_CPU_BUFS` is the minimum number that the driver can reasonable work with. At the time of writing `DMA_CPU_BUFS` is equal to 32,768 and `MIN_DMA_CPU_BUFS` is equal to 1. `DMA_BUF_SIZE` is determined by the DMA engine in the FPGA, and at the time of writing is 2048 (Bytes). Since `DMA_CPU_BUFS`*`DMA_BUF_SIZE` is roughly equal to 64MB of space and since this is quite a large contiguous space to ask for, the call to `dma_alloc_coherent()` is not guaranteed to succeed. Therefore the code runs in a loop trying smaller and smaller sizes, reducing by a half the requested size in `dma_region_size` each time allocation fails. Upon success the variables `tx_dma_reg_va`, `tx_dma_reg_pa`, `rx_dma_reg_va`, and `rx_dma_reg_pa` contain the regions' virtual and physical addresses, respectively.

Now that the `probe()` function has the DMA regions setup, it can begin to configure the NetFPGA-10G through its BAR0 MMIO region. Before going further in the code, it is first necessary to understand the structure of this region. 

The BAR0 MMIO region is a 16MB region setup by the PCIe core in the FPGA. It is divided into 16x 1MB regions. The first 1MB block is special, called the "administration" region. The next 15 blocks are for each "worker" in the DMA engine. 

```
    occp        = (OccpSpace *)bar0_base_va;
```

![](opencpi_infrastructur1e.png)




# Dataflow
Packets flow bidirectionally between user applications and the NetFPGA10G card, passing through the driver. 

![](nicdrivertechdoc_dataflow.jpg)

The driver by itself however, does not directly interact with either userspace applications or the NetFPGA10G card. Rather, sitting between the driver and the userspace application lies the Linux kernel network stack and all it's magical wonderfulness. Between the driver and the NetFPGA10G card lies your computer's hardware DMA system, which has magical wonderfulness of it's own. Each of these systems has a set of well defined interfaces into which the driver plugs itself into. This documentation is primarily concerned with data flow across these interfaces.

## Driver and Networking Stack
### Packets from the Network Stack to the Driver
The interface between the driver and the networking stack is very straightforward. For packets coming into the driver from the kernel, the kernel calls this function in the driver:

static nf10_ndo_start_xmit(struct sk_buff *skb, struct net_device *netdev)

The packet is contained in struct sk_buff. This function, upon receiving a packet from the kernel, will, in brief, store the packet in a ring buffer and initiate a DMA transfer. In the section "Driver and DMA" we'll talk about the DMA transfer. The section on buffering talks about, well, the buffering.

### Packets from the Driver to the Network Stack
For packets going from the driver into the kernel, the process is slightly more complex. When the driver discovers packets to be received (this is done by polling), the driver will schedule a NAPI polling event using the kernel's napi_schedule() function. The function that is called continuously to poll for packets is called "rx_poll_timer_cb()", and it is in this function that the napi_schedule() is made, if packets are discovered in the receive buffer. After thusly telling the kernel you'd like NAPI to kick in, when the kernel finds some time to do so it will call the following function in the driver:

static int nf10_napi_struct_poll(struct napi_struct *napi, int budget)

to suck out all the packets that it can from the DMA receive buffer in the driver. It will wrap up packets in the usual sk_buff kernel data structure and send it on up the kernel networking stack using the netif_receive_skb(skb_buff) function. Here "budget" specifies the maximum amount it can suck up at any given time. If the budget is exceeded then we simply tell the kernel we'd like to re-schedule ourselves by returning the number of packets received (as opposed to 0). Please see kernel documentation for further information on the exact usage of NAPI scheduling and polling. See the buffering section of this documentation for more information on buffers and buffer management in the driver.

## Driver and DMA
### Packets from the Driver to the Hardware
The function:

static nf10_ndo_start_xmit(struct sk_buff *skb, struct net_device *netdev)

as mentioned in the section "Driver and Networking Stack", in a single stroke will receive a packet from the kernel, buffer it in the DMA receive buffer, and schedule a DMA transaction in the hardware. These steps are roughly as follows:

1. Copy data section of sk_buff and copy it into the data section of the DMA transmission buffer.
2. Fill in the length and opcode fields of the metadata for that data section.
3. Set the flag for that data section to full.
4. Ring the doorbell in the hardware to tell it there's a packet waiting to be received (this is done by writing to a memory mapped IO address, made convenient by the pointer tx_dma_stream.doorbell).

For further details on the structure of the receive and transmit buffers (steps 1-3 above) see the section on buffering.

On step 4, this doorbell is a particular register in the memory mapped "BAR0" region of the DMA core on the NetFPGA's FPGA. The driver function "probe()" contains the code for setting up these registers, and can be referenced for how to setup access to those registers from the driver and their structure. Please reference OpenCPI documentation for the latest and complete documentation of their structure, however some documentation is provided in the section of this documentation for basic data structures.

### Packets from the Hardware to the Driver

The hardware does all the great work for us of putting packets automagically into the receive DMA buffer, including all the metadata. The driver knows precisely how to do this because during initialization in the "probe()" function, we setup registers in the driver that tell the driver the exact address of the receive DMA buffer in host memory. Presently, however, because there is no interrupt mechanism, polling is performed to discover that packets have been put into this receive buffer. To read up on what happens with the polling, please see the section on "Driver and Networking Stack".

# Buffers
This section covers information on the DMA buffers. Primarily allocation, structure, and management.

## Allocation
Allocation of buffers occurs in the function "probe()", by calling the kernel buffer allocation function "dma_alloc_coherent()", starting with the largest desired amount of space. If buffer allocation fails because the space requested is too large, it will ask for smaller and smaller space until it succeeds. The largest possible space with which this function succeeds is what it used as the DMA space in host memory to store packets. This process is done separately for RX and for TX. Later on in the "probe()" function, the address of these buffers are reported to the DMA core in the NetFPGA's FPGA, so that it knows where to send packets to and receive packets from.

## Structure
The following sums up the structure of a single DMA buffer in the driver:

1. dma_cpu_bufs * DMA_BUF_SIZE bytes of data for packets
2. dma_cpu_bufs * OCDP_METADATA_SIZE bytes of data for metadata
3. dma_cpu_bufs * sizeof(uint32_t) bytes of data for flags

Where DMA_BUF_SIZE is, at the time of writing, 2KB, OCDP_METADATA_SIZE is sizeof(OcdpMetadata), and dma_cpu_bufs is the number of buffers we were able to grab as described in the section on allocation (we start by trying for DMA_CPU_BUFS, and going smaller until success... see "probe()").

To simplify access to the different sections of the RX and TX DMA regions, we use the data structures tx_dma_stream and rx_dma_stream, described more in the section on data structures.

## Management
The DMA regions are managed as any other ringer-like buffers are managed. That is, packets are written into the DMA region next to each other one at a time and wrap around in a ring when you hit the end. The flags section helps us to keep track of when the ring is full. That is to say, if we want to say for example write another packet into the ring but the next buffer in the ring has its flag set to full, then we know we need to wait. Check out this (simplified) section of code (taken from nf10_ndo_start_xmit) that handles receiving a packet from the kernel and putting it into the TX DMA region (or stream as we sometimes refer to it):

    /* Check if the buffer is full. */
    if(tx_dma_stream.flags[tx_dma_stream.buf_index] == 0) {
        return NETDEV_TX_OK;
    }

    /* Copy message into buffer. */
    memcpy((void*)&tx_dma_stream.buffers[tx_dma_stream.buf_index * DMA_BUF_SIZE], data, len);

    /* Fill out metadata. */
    /* Length. */
    tx_dma_stream.metadata[tx_dma_stream.buf_index].length = len;
    /* OpCode. */
    tx_dma_stream.metadata[tx_dma_stream.buf_index].opCode = opcode;

    /* Set the buffer flag to full. */
    tx_dma_stream.flags[tx_dma_stream.buf_index] = 0;

    /* Tell hardware we filled a buffer. */
    *tx_dma_stream.doorbell = 1;

    /* Update the buffer index. */
    if(++tx_dma_stream.buf_index == dma_cpu_bufs)
        tx_dma_stream.buf_index = 0;

Here's some simplified code taken from the nf10_napi_struct_poll function for receiving packets out of the DMA RX region:

    while(rx_dma_stream.flags[buf_index] == 1) {
        skb = dev_alloc_skb(rx_dma_stream.metadata[buf_index].length);

        memcpy( skb_put(skb, rx_dma_stream.metadata[buf_index].length),
                (void*)&rx_dma_stream.buffers[buf_index * DMA_BUF_SIZE],
                rx_dma_stream.metadata[buf_index].length);

        netif_receive_skb(skb);

        /* Mark the buffer as empty. */
        rx_dma_stream.flags[buf_index] = 0;

        /* Tell the hardware we emptied the buffer. */
        *rx_dma_stream.doorbell = 1;

        /* Update the buffer index. */
        if(++rx_dma_stream.buf_index == dma_cpu_bufs)
            rx_dma_stream.buf_index = 0;

        buf_index = rx_dma_stream.buf_index;
    }

# Data Structures
In this section we'll do an overview of some basic data structures in the driver.

## DMA Streams
DMA streams are structures used to keep track of pointers and things for the TX ring buffer and the RX ring buffer. When we put all the members together it's called a "stream". This is a DMA stream structure:

    /* Bundle of variables to keep track of a unidirectional DMA stream. */
    struct dma_stream {
        uint8_t             *buffers;
        OcdpMetadata        *metadata;
        volatile uint32_t   *flags;
        volatile uint32_t   *doorbell;
        uint32_t            buf_index;
    };

The driver has two of these, one is for TX, and the other is for RX. The "buffers" member points to the place where the packets are actually stored. This memory is simply an array of a size that's dependent on how much space we were able to allocate for packets in the host's memory. The next member is "metadata", a pointer to the metadata for each packet. This is also an array, and at the time of writing this array sits below the buffers array. The "flags" member points to the area of memory that the host and NetFPGA-10G card set indicating that buffers are full or empty. At the time of writing this sits beneath the metadata. The "doorbell" member is different than the above mentioned, and points to IO mapped memory, a particular address in BAR0 for the card that is the place for letting the card know a buffer has been filled or emptied. Finally, the "but_index" pointer is for keeping track of the head of the ring.

## OCCP 
BAR0 of the NetFPGA-10G card is a 16MB space, in which resides the following data structure called "OccpSpace". See below:

    typedef struct {
        OccpAdminRegisters admin;
        uint8_t pad[OCCP_ADMIN_SIZE - sizeof(OccpAdminRegisters)];
        OccpWorker worker[OCCP_MAX_WORKERS];
        uint8_t config[OCCP_MAX_WORKERS][OCCP_WORKER_CONFIG_SIZE];
    } OccpSpace;

This 16MB space is divided into 16 1MB spaces. The first 1MB space is divided further into 16 64KB spaces. The first 16KB space is for admin registers (structure "OccpAdminRegisters"). See below:

    typedef struct {
        const uint32_t
            magic1,
            magic2,
            revision,
            birthday,
            config,
            pciDevice,
            attention;
        uint32_t
            ppsCount,
            scratch20,
            scratch24;
        const uint32_t
            counter,
            status;
        uint32_t
            msiHigh,
            msiLow,
            msiData;
        const uint32_t
            mbz;
    } OccpAdminRegisters;

These are special registers that apply to OpenCPI as a whole. Due to their irrelevance to NetFPGA-10G projects and the fact that they are thoroughly documented elsewhere in OpenCPI documentation, we do not go into detail here on these.

Continuing on down the line, the next 15 16KB spaces are for each of the workers (structure OccpWorker), workers 1-15 specifically. See below:

    typedef struct {
        OccpWorkerRegisters control;
        uint8_t pad[OCCP_WORKER_CONTROL_SIZE - sizeof(OccpWorkerRegisters)];
    } OccpWorker;

Within each OccpWorker is a structure for the control registers. These control registers are standardized, meaning that every worker in an OpenCPI project (which all NetFPGA-10G projects are) implements these control registers. See below:

    typedef struct {
        const uint32_t
            initialize,
            start,
            stop,
            release,
            test,
            beforeQuery,
            afterConfigure,
            reserved7,
            status;
        uint32_t
            control;
        const uint32_t
            lastConfig;
        uint32_t
            clearError,
            pageWindow,
            reserved[3];
    } OccpWorkerRegisters;

We won't go into much detail here as their function is fully documented in OpenCPI. Basically when setting up workers, the first step is to read the initialization register, then setup the workers in their "config" space (those 15x 1MB spaces that come next in BAR0 that are worker-defined, worker-specific 1MB spaces for workers 1-15), then read the "start" register to get everything going.

One special thing to note here, however, is the "pageWindow" register for each worker. It stores the upper n-bits of address (time of writing, n=22, and 10 lower bits (since 1MB pages)) when writing to a worker. This was necessary because each worker only has a 1MB configuration space (that is, 1 MB of free registers that it can use for whatever purpose it wants). NetFPGA-10G as a whole project exists as an OpenCPI worker in a mesh of workers that handle things like DMA and so forth. Because more than 1MB of registers was needed, the page register was created. 

Please reference "genl_cmd_reg_wr" for an example of how to use this mechanism. Here's a code snippet:


    /* Calculate page and offset. */
    reg_addr        = *(uint32_t*)nla_data(na_addr);
    reg_addr_page   = reg_addr / OCCP_WORKER_CONFIG_SIZE;
    reg_addr_offset = reg_addr % OCCP_WORKER_CONFIG_SIZE;
