Welcome to the NetFPGA-SUME getting started guide!

This guide is for new users. It covers:

* System Requirements.
* Downloading the code repository.
* Installation.
* Testing your board.
* What to do next!

Let's get started...

## Section I: System Requirement

### Operating Systems

In principle, any operating system that can run Xilinx Vivado Design Suite should work for composing and synthesizing the IP in the code base. However, please note that the NetFPGA team develops strictly on Linux. While hardware composition and synthesis can be done on any platform which runs the Xilinx tools, software components of the NetFPGA-SUME platform have been and will continue to be developed initially for Linux. The Linux Operating System that NetFPGA team has been using to develop the software packages include CentOS 6.5 (x86_64), Fedora 19/20 (x86_64). Special care is needed for installing the driver on Linux Operating Systems. The Reference Operating System page (coming soon) will provide you instructions about how to set up the development system.

### Xilinx Tools

To do any development you will need the Xilinx Vivado Design Suite. Please note that the NetFPGA team strives to always use the latest version of the tools, and we strongly advise all other developers to do the same. At the time of writing, the version is Xilinx Vivado Design Suite 2014.4.

### Xilinx IP Core License

In order to build bitstreams, you must have a valid license for Xilinx 10G MAC.

### Network Cables

THe NetFPGA-SUME board have four SFP+ connectors for 10Gb Ethernet. The IP core supports 10GBASE-SR/LR transceivers. The transceiver we used in development is AVAGO AFBR-709SMZ with Multimode OM3 10Gb Fibre. 

### Host Motherboard

The NetFPGA-SUME board works both standalone and in hosts. If you intend to use the NetFPGA-SUME board in a host, you need to make sure that the motherboard supports PCI Express Gen3 X8 configuration. It is recommended that have up-to-date firmware on your motherboard. For some motherboard, you may need to set the PCI Express configuration to Gen3 in BIOS configuration manually.

### Other Stuff

You need a micro-USB cable to access the JTAG chain or serial port of the reference design. You can also use a Xilinx Platform Programming cable to access the JTAG chain on board.

## Section II: Register for the Beta Program

Prior to accessing code, we need you to register [here](http://netfpga.org/2014/#SUME_reg_form). We do this to understand who is using NetFPGA-SUME, so please give as complete answers as you can. The better usage we can show, the more support we can motivate sponsors to provide.

Feel free to explore the wiki, it is publicly readable.

Continue on from here once you registered.

### Download the Code Base

The code base for NetFPGA-SUME board is available as a git repository hosted on GitHub.

After you have gained access to the repository, change into your desired directory and execute the following command:

    git clone git@github.com:NetFPGA/NetFPGA-SUME-live.git

For more information about git and GitHub in general, please consult GitHub help.

## Section III: NetFPGA-SUME Board Kit Content

In the NetFPGA-SUME package, it contains a micro-USB cable, a NetFPGA-SUME board and 4 unique MAC address stickers for four 10Gb Ethernet Ports. The following is an image of the NetFPGA-SUME board out of the box.

![NetFPGA-SUME out-of-box Board Image](https://raw.githubusercontent.com/Digilent/NetFPGA-SUME-wiki/master/images/NetFPGA-SUME-OutofBox.svg)

## Section IV: NetFPGA-SUME First Power Up

## Section V: NetFPGA-SUME Built-in Self Test

## Section VI: Known issues and Trouble Shoot

