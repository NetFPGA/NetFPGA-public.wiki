Welcome to the getting started guide! This guide is for new users. It covers:

  1. System Requirements.
  2. Downloading the code repository.
  3. Installation.
  4. Testing your board.
  5. What to do next!

Let's get started...

## Section 1 - System Requirements

To use the NetFPGA-10G code base, your system needs to meet the following
requirements.

  1. **Operating System** - In principle, any operating system that can run [Xilinx ISE Design Suite](http://www.xilinx.com/products/design-tools/ise-design-suite/) should work for composing and synthesizing the IP in the code base. However, please note that the NetFPGA team develops strictly on Linux. While hardware composition and synthesis can be done on any platform which runs the Xilinx tools, software components of the NetFPGA-10G platform have been and will continue to be developed initially for Linux. The reference Linux distribution for NetFPGA-10G development is **Fedora 14 (x86_64)**. The [Reference Operating System](/w/page/46061470/Reference%20Operating%20System) page provides instructions on setting up a Fedora 14 (x86_64) development system.
  2. **Xilinx Tools** - To do any development you will need the following Xilinx software: ISE, EDK, and iSim. Please note that the NetFPGA team strives to always use the latest version of the tools, and we strongly advise all other developers to do the same. At the time of writing, that version is **Xilinx ISE Design Suite v13.2**. 
  3. **Xilinx IP core licences** - In order to build bitstreams, you must have a [valid license for Xilinx 10G MAC](/w/page/Licensing).
  4. **Network Cables** - The NetFPGA-10G network interfaces support both 1G and 10G standard. Here is a list of [Verified 1G and 10G cables](/w/page/Verified-1G-and-10G-cables)
  5. **Other Stuff** - A Xilinx Programming Cable such as [this one](http://www.xilinx.com/products/devkits/HW-USB-II-G.htm) is required to program the board at least once. Later on the configuration over PCIe feature of the Skellig release can be used to program the FPGA. At this time, an [RS232 **Null Modem**](http://en.wikipedia.org/wiki/Null_modem) cable is also needed in some of the projects to interact with the MicroBlaze embedded processor for register read/write.

##

Section 2 - Registering for the Beta Program

The code base is available as a git repository hosted on
[GitHub](https://github.com/NetFPGA-10G); the community wiki is hosted here in
[pbworks](/pbworks-XXXX-community). To access the release, please first fill
out this registration form with your **GitHub username **and** pbworks
username**. The rest of the information helps us learn a little bit about you,
and keep in touch with you about NetFPGA updates and news.

  
![](/plugin_helper.php?plugin=external&name=x&code=%3Ciframe+src%3D%22https%3A
%2F%2Fdocs.google.com%2Fspreadsheet%2Fembeddedform%3Fformkey%3DdFFaSTY0clNmZTZ
YSUgzVTJNM3cxOEE6MA%22+width%3D%22760%22+height%3D%221028%22+frameborder%3D%22
0%22+marginheight%3D%220%22+marginwidth%3D%220%22%3ELoading...%3C%2Fiframe%3E)

**Notice**: Please **sign up at [Github.com](https://github.com/login) **and** pbworks first** before submitting your username in the following form. We will **NOT** create a user account for you.

Any registration without a valid Github account will be ignored automatically
without further notice due to the limitation of Google Forms.

After we've added your GitHub username to the access list or the pbworks
username to the community wiki:

## Section 2a - Downloading the Code Base (Beta Users)

The Beta code release is available to the Beta community as a tgz from
[here](/w/page/51812109/NetFPGA%2010G%20Beta%20Code%20Release) - github
repository details will follow shortly. If you are a Beta programme member but
can not access the Community Wiki, please complete the registration form
again.

Once you have downloaded the tgz, unpack this file into your preferred
directory using the following command:

tar -xzf netfpga-10g-release_X.Y.0.tar.gz

This will create a directory netfpga containing the current release.

## Section 2b - Downloading the Code Base (Developers)

The current developers code base is available as a git repository hosted on
[GitHub](https://github.com/NetFPGA-10G)

After you have gained access to the repository, change into the desired
directory and execute the following command:

git clone git@github.com:NetFPGA-10G/NetFPGA-10G-live.git

For more information about git and github in general, please consult [github
help](http://help.github.com/).

## Section 3 - Installation

When you have the code in place, you will need to run a one-time installation
script:

  1. Make sure you have Xilinx ISE installed and **$XILINX**, **$XILINX_EDK** environment variables are set correctly.
  2. Make sure the 10G MAC is correctly licensed. You may run "xlicmgr status -c ten_gig_eth_mac". Only "**Full**" or "**Hardware Evaluation**" will allow you to build the bitfile.
  3. Go to the top-level NetFPGA-10G directory
  4. Run "make cores"

The above command will do the following:

  1. Copy necessary files from your Xilinx ISE installation
  2. Generate necessary IP cores (such as 10G Ethernet MAC and XAUI) and put them in the hardware library
  3. Patch some of the copied files so that the copied IP can be synthesized on the NetFPGA-10G board's Virtex-5 FPGA device.

## Section 4 - Testing Your Board

Before using your NetFPGA-10G board, you need to make sure it is working
correctly. To do this, you will need to run both the [Production
Test](/w/page/45026818/Production%20Test%20Manual) and the separate [RLDRAM
Test](/w/page/45807486/RLDRAM%20Test%20Manual). If these tests indicate any
hardware problems with your board, please return it to [HiTech
Global](http://www.hitechglobal.com/) (HTG) immediately.

## Section 5 - What to do Next!

If both the Production Test and the separate RLDRAM test have passed, then you
have a working board and you are ready to rock. What should you do now? Here
are some suggestions:

If you're not familiar with [Xilinx
EDK](http://www.xilinx.com/tools/platform.htm), you might want to check out
the [EDK Tutorials](/w/page/EDK-Tutorials) page.

For an explanation of the organization and use of the code base, please see
the [Code Base Organization and Use](/w/page/Code-Base-Organization-and-Use)
section.

For information on individual projects, please see the
[Projects](/w/page/Projects) section.

For information on individual IP cores in the library, please see the [IP
Library](/w/page/IP-Library) section.

For information on the interface standards for NetFPGA-10G IP, please see the
[Standard IP Interfaces](/w/page/Standard-IP-Interfaces) section.

For detailed information on the NetFPGA-10G board, please see the [NetFPGA-10G
Board](/w/page/NetFPGA-10G+Board) section.

And for all other information on the platform, please browse the [NetFPGA-10G
Platform Documentation](/w/page/NetFPGA-10G+Platform+Documentation).

