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

![NetFPGA-SUME out-of-box Board Image](https://rawgithub.com/Digilent/NetFPGA-SUME-wiki/master/images/NetFPGA-SUME-OutofBox.svg)

## Section IV: NetFPGA-SUME First Power Up

After you plug in the PCI-E 2x3/2x4-pin power connector into the 2x4-pin PCI Express Auxiliary Power receptacle (header J14), and turn on the power switch (SW1), you should see Power LED (LD10) and DONE LED (LD4) turn on immediately, as shown in the picture below.

The NetFPGA-SUME board is pre-configured with a "Production Test" Project. You can connect the USB-JTAG port on NetFPGA-SUME board to your PC with the micro-USB cable, and communicate with the board through hyper-terminal by opening the corresponding serial port with a baud rate of 115200, 8 data bits, 1 stop bit, no parity checking, and no flow control. In the following image, minicom is used as the hyper-terminal program in Linux to open the serial port /dev/ttyUSB1. Note that the "production test" here is used for manufacturer to verify the functionality of the board with some external test fixtures. So, you may not able to run the project but with the Power LED, DONE LED and UART terminal on, you have already verified the functionality of power circuit, FPGA configuration circuit and programming interface. At the time of the writing of this documentation, the NetFPGA group is still working on a production test project for users to fully verify their boards with minimum amount of external test fixtures. We will update as soon as we finalize the production test project. The new production test project will be available at the NetFPGA-SUME-live repository.

<img src="https://rawgithub.com/Digilent/NetFPGA-SUME-wiki/master/images/NetFPGA-SUME_Terminal_OOB.PNG" alt="NetFPGA-SUME out-of-box Terminal Screen Shot" style="width:200px">

## Section V: Known issues and Trouble Shoot

Currently, there is no known issues. We are looking forward to your feedback after you get the board. And we will populate this list as issues are reported along the way.