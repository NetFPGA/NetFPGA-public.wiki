# NetFPGA-1G-CML Frequently Asked Questions

### Part 1 - Operating Systems and Xilinx Tools

**Q:  Are there any particular OS and Xilinx packages I should have installed before I get started?**

A: Yes.  We have adopted Fedora 20 (x86_64) and Xilinx ISE Design Suite 14.6. Also, see the [Getting Started Guide](NetFPGA-1G-CML-Getting-Started-Guide) for a list of other packages that should be installed.


**Q: What about Xilinx licenses?**

A: The XC7K325T FPGA is not one of the freely available Webpack supported devices. In order to build the NetFPGA-1G-CML projects, you'll need a license for Xilinx ISE/EDK.

If you are affiliated with a university, check with your system administrators to see if they already have a Xilinx university licensing agreement in place. If they do not, you may wish to request that they contact the Xilinx University Program for more details.

If you are not affiliated with a university, you can obtain a 30-day ISE/EDK design suite evaluation license from [Xilinx](http://www.xilinx.com/ise_eval/) that includes everything you need to re-generate the bitstreams. The least expensive permanent solution is to purchase a node locked ISE/EDK design suite from [Avnet](http://avnetexpress.avnet.com/store/em/EMController?langId=-1&storeId=500201&catalogId=500201&term=xilinx%2Bedk&x=0&y=0&searchType=&advAction=&N=0&Ne=100000&action=products).

It is also possible to port the reference designs to Xilinx's more advanced Vivado Design Suite, and depending on your objectives, that may provide the best long term solution.

An optional more fully featured Ethernet MAC can be selected in the nf1_cml_interface. By default, an open source 1G only MAC is selected and will not require any additional licenses. However, for 10/100/1000 operation, the Xilinx Tri-Mode Ethernet MAC (TEMAC) IP was utilized. This optional feature set requires a Xilinx license to enable functionality. More information about the TEMAC and licensing options can be found [from Xilinx](http://www.xilinx.com/products/intellectual-property/temac.html#overview).


**Q: Are there any other things I should do before I begin?**

A: A good first step is to familiarize yourself with the board by going through the [NetFPGA-1G-CML Reference Manual](NetFPGA-1G-CML-Reference-Manual). When you're ready to begin checkout the [Getting Started Guide](NetFPGA-1G-CML-Getting-Started-Guide).

### Part 2 - NetFPGA-1G-CML Codebase

**Q:  Have all previous NetFPGA-1G projects been ported to the NetFPGA-1G-CML Project?**

A: The following NetFPGA-10G projects have been ported to NetFPGA-1G-CML:
loopback_test, reference_nic, reference_switch_lite, reference_switch, and
reference_router.

**Q: Were the NetFPGA-1G-CML projects derived directly from the original NetFPGA-1G projects?**

A: No.  The NetFPGA-1G-CML projects were derived from the more recent
NetFPGA-10G projects.  The original NetFPGA-1G projects were organized
differently and were developed using Fedora-13 and Xilinx 10.1.  The
NetFPGA-1G-CML projects have been developed using Fedora-20 and Xilinx ISE/EDK
14.6, as mentioned in [Part 1 - Operating Systems and Xilinx Tools](#part-1---operating-systems-and-xilinx-tools).

**Q:  Does the 7-series FPGA support the CAM generator used on the Virtex-5?**

A: Yes, it does now. The CAM generator, as provided by Xilinx, doesn't support the Kintex7 device on the NetFPGA-1G-CML. However, we have provided patches for it that will allow it to work with the Kintex7. Please see the README file in the reference_switch_nf1_cml and reference_router_nf1_cml projects.  

### Part 3 - NetFPGA-1G-CML Hardware

**Q: Does the NetFPGA-1G-CML have to be installed into a host's PCIe socket for development?**

A: No.  The NetFPGA-1G-CML can be used in either a stand-alone mode or
installed into a host PCIe slot.  The stand-alone mode requires power from an
ATA power connector and cables for the JTAG connection and UART connection via
the PMOD connector. See photos below.  
  
![NetFPGA 1G CML PCIe Slot Mode](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-CML-Standalone2_sm.jpg?raw=true)  
**Figure 1 - NetFPGA 1G CML Standalone Mode**  

![NetFPGA 1G CML Standalone Mode](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-CML-PCIe-Slot_sm.jpg?raw=true)  
**Figure 2 - NetFPGA 1G CML PCIe Mode**  

**Q: Does the PCIe mode require a specific PCIe driver?**

A: Yes.  The specific Linux driver to access the card while in PCIe mode is
located at `NetFPGA-1G-CML/projects/reference_nic_nf1_cml/sw/host/driver`.  Run the
Makefile while in that directory `make`.  The Makefile will create the nf10.ko
file. The nf10.ko can be installed by running the following command `sudo
insmod nf10.ko`.

Note: The NetFPGA card must be loaded with correct bit stream to operate in
PCIe mode.  The computer will need to be restarted after loading the bitstream.
After restarting the computer, run the command `lspci` and the Xilinx card
should be visible with VendorID 0x10ee and ProductID 0x4244.  

**Q: How should the UART be configured for testing the NetFPGA 1G CML board?**  

A: CML has adopted Minicom for serial communication with the NetFPGA-1G-CML
board.  The UART is accessed using a PmodUSBUART and is seen in the pictures
connected to the PMOD connector.  
 
**Q: How is the board tested using the loopback test?**  

A:  The loopback test is located in the projects directory, loopback_test_nf1_cml.

* The pcores must first be created by running `make` in the netfpga root directory,
  `NetFPGA-1G-CML-live`.
* Change directories to /NetFPGA-1G-CML-live/projects/loopback_test_nf1_cml and
  run `make`.
* Connect the JTAG programming cable to JTAG header and PmodUARTUSB module with
  USB cable to the PMOD connector.  
* Connect one Ethernet cable between ETH1 and ETH2 and another between ETH3 and
  ETH4. 
* After the `make` has successfully completed, run `make download`.
     * This will download bitfile located in
       /projects/loopback_test_nf1_cml/bitfiles into the FPGA.
* Upon completion the Minicom terminal should display the test configuration
  menu as shown in Figure 3.  
* Figure 4 shows the board setup for loopback testing.

![Minicom Screen](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/minicom_screen_mod.png?raw=true)  
**Figure 3 - Minicom Screen loopback-test-nf1-cml**  

![NetFPGA 1G CML Loopback Test](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-CML-1G-Loopback_comp.jpg?raw=true)  
**Figure 4 - NetFPGA 1G CML Loopback Test**  
  
**Q: How do I correct the following error?**   
    _ERROR:EDK - BlackBox Netlist file nf1_cml_interface_v1_00_a/netlist/trimac_lite.ngc not found_ 

A: Go to the NetFPGA-1G-CML-live directory and run the following command 'make
cml_cores'.

**Q: Is there a fix for reference_switch_lite_nf1_cml and reference_switch_nf1_cml Python hardware tests failing on the first run?**  

A: Yes, The issue is associated with a service called 'avahi' present on Fedora
and Ubuntu which sends out MDNS packets. The service is not required and can be
disabled by performing the following for the specific OS:    
  
    Fedora:  [perform] sudo systemctl disable avahi-daemon.service  then rebooting  
    Ubuntu:  [follow instructions] http://askubuntu.com/questions/286035/how-do-i-turn-off-avahi-daemon-on-boot  

**Q: Does connecting to a design via XMD using the supplied USB cable require a special plug-in for connecting to a Microblaze debug module?**    

A: Yes, type the following command at the XMD prompt:
    XMD% connect mb mdm -cable type xilinx_plugin modulename digilent_plugin   

**Q: Running "make cores" from the repository root directory generates a series of errors.  How can I fix this?**

A: The "make cores" rule has been changed to "make cml_cores" for the
NetFPGA-1G-CML.  

**Q: How can I fix an error while running "make" in a project directory indicating the MPD file cannot be found?**  
    ERROR:EDK - IPNAME: nf1_cml_interface, INSTANCE: nf1_cml_interface_0 - cannot find MPD for the pcore  

A: Go to the <project_name>/lib folder and perform an 'ls -l'.  The contrib and
std folders should be symbolic links, as shown below:  

    lrwxrwxrwx 1 name name   23 Apr 23 10:03 contrib -> ../../../lib/hw/contrib   
    lrwxrwxrwx 1 name name   19 Apr 23 10:03 std -> ../../../lib/hw/std  
  
Extracting the code on a Windows system causes the symbolic links to convert to
regular files.  This will result in EDK not finding the MPD for the pcores.
Convert these folders to symbolic pointing to /lib/hw/<folder> as shown above.  

**Q: How do I select the MAC used in the nf1_cml_interface and are there license requirements and limitations?**  

A:  The MAC is selected by setting the C_MAC_SEL parameter under the
nf1_cml_interface instantiation in system.mhs file.  A Xilinx license is
required to build either the TRIMAC_LITE or TRIMAC MAC.  The UCSD MAC is the
default and only works at 1G speeds (not 10 or 100).  

C_MAC_SEL = 0 : Xilinx tri-mode Ethernet MAC with external registers (TRIMAC_LITE)
C_MAC_SEL = 1 : Xilinx tri-mode Ethernet MAC with internal registers (TRIMAC)
C_MAC_SEL = 2 : UCSD Ethernet MAC (default)