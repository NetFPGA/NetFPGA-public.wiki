This section will mainly focus on the system requirements, setting-up and running hardware tests for reference projects.

Section 1 - System Requirements
===================================

**Hardware requirements**

* You should have a fully functional NetFPGA-10G machine. Please refer to the [Getting started guide](https://github.com/NetFPGA/NetFPGA-public/wiki/Getting-Started-Guide) and [production test manual] (https://github.com/NetFPGA/NetFPGA-public/wiki/Production%20Test%20Manual) for more help. 
* Please enable the NetFPGA board for [programming through PCIe](https://github.com/NetFPGA/NetFPGA-public/wiki/PCIE-Programming), this will save a lot of time and makes things easy while running HW tests for different reference projects.

The following are the components required for doing the HW tests:

1. NetFPGA-10G card
2. 10G NIC card
3. SFP+ transceivers
4. fiber optical cables (loopback and crossover)

![](fiber_transceivers.jpg)

While doing the HW Tests users have to be very careful in getting the connections right. Else the test won't pass and will report an error. Following guidelines are suggested but many more can be included.

1. Ensure that the SFP+ transceviers are properly connected to the SFP+ cage of the NetFPGA board.
2. Check if the fiber connections are intact. Take proper precautions and handle the fiber with care, as any damage to them can result in failed tests.

**Software requirements**

1. Make sure you clone the latest version of the NetFPGA package.
Please ensure that you have the necessary packages installed.
The current HW testing infrastructure is Python based.
<pre>
git clone https://github.com/NetFPGA/NetFPGA-10G-live.git
</pre>
**Note**: Update your bashrc with the bashrc_addon_NetFPGA provided in your clone.

2. Do a make cores.
<pre>
[root@nf-test109 ~]# cd $NF_ROOT 
[root@nf-test109 NetFPGA-10G-live]# make cores 
</pre>

3. Do a Make on the HW Test library that creates a shared library which is used by the python infrastructure to access the registers.
<pre>
[root@nf-test109 NetFPGA-10G-live]# make hwtestlib
</pre>
You can remove the files by doing <tt>make hwtestlibclean</tt> 

4. Build the driver for the NetFPGA 10G board.
<pre>
[root@nf-test109 ~]# cd $NF_ROOT 
[root@nf-test109 NetFPGA-10G-live]# cd projects/reference_nic/sw/host/driver/
[root@nf-test109 driver]# make
</pre>

5. Do a <tt>make</tt> on the project of your interest.You can do a <tt>make regs</tt> after the <tt>make</tt> on the project if it has register infrastructure for the output port lookup (reference_switch, reference_switch_lite, reference_router).
<pre>
[root@nf-test109 driver]# cd $NF_DESIGN_DIR 
[root@nf-test109 reference_switch_lite]# make
[root@nf-test109 reference_switch_lite]# cd hw
[root@nf-test109 hw]# make regs
</pre>
You can remove the files by doing <tt>make regsclean</tt>.
If you want the run the HW tests with the preexisting bitfile provided in the base repo.
<pre>
[root@nf-test109 driver]# cd $NF_DESIGN_DIR 
[root@nf-test109 reference_switch_lite]# make regs
</pre>
When you do make regs, the Xilinx tool libgen, generates xparameters.h which gives a register map of the design (contains the base address and the offset).
This xparameters.h is fed as input to the python file xparameters2regdefines.py, that generates reg_defines.h file which has the complete address map (baseaddress+offfset for each register). This reg_defines.h is used by the register monitoring sw system. 
This reg_defines.h is parsed by the python_parser.py to create reg_defines_{project_name}.py, which is a project specific python library containing the register map. So that the HW tests can reference the register by name instead of hard-coding address values.

6. Program the FPGA with the desired bit file by running <tt>impact_run.sh</tt> script. The following assumes that you are running impact in batch mode.Check if your tool chain is capable of running impact in batch mode, do the following by running <pre>impact -batch</pre>. If it doesn't support you can try programming via GUI mode or do a re-installation of the Xilinx as suggested in the reference operating system section. The script impact_run.sh will remove the driver if already loaded, program the FPGA, does a PCI rescan and inserts the nf10 driver again.
<pre>
[root@nf-test109 driver]# cd $NF_ROOT 
[root@nf-test109 NetFPGA-10G-live]# cd tools/scripts/
[root@nf-test109 scripts]# ./impact_run.sh ../../projects/reference_switch_lite/bitfiles/reference_switch_lite.bit 
</pre>

* This section assumes that you are using impact in GUI mode.
Program the FPGA with the desired bitfile by running impact.
<pre>
source /your/xilinx/path/for/settings64.sh
impact
</pre>
PCI rescanning for loading the configuration. More details [here](https://github.com/NetFPGA/NetFPGA-public/wiki/Restore-PCIE-Configuration)
<pre>
cd NetFPGA-10G-live/tools/scripts
./pci_rescan_run.sh
</pre> 

7. Check if the bit file is loaded
<pre>
[root@nf-test109 scripts]# lspci –d *:4244 –vxx
</pre>
If you don't see the device, you need to reprogram the FPGA.

8. If the driver is not already loaded. Then you need to follow the following steps
<pre>
[root@nf-test109 scripts]# cd $NF_DESIGN_DIR
[root@nf-test109 reference_nic]# cd sw/host/driver
[root@nf-test109 driver]# make
</pre> 

9. Run <tt>dmesg</tt> to confirm if the driver is properly loaded. If properly loaded, you should see nf10 device ready. 
 
Section 2 - Test directory file structure
==========================================

1. All the tests for the project should be inside the specific project folder. For example all the tests inside the reference_switch_lite project can be seen by going inside the test folder.

<pre> cd NetFPGA-10G-live/projects/reference_switch_lite/test </pre>

The following shows the tree structure of the test folder.
<pre>
 test
    ├── both_learning_sw
    │   └── run.py
    ├── both_simple_broadcast
    │   └── run.py
    ├── connections
    │   └── conn
    └── global
        └── setup
</pre>

2.<tt>connections</tt> is the connections folder, where connections file for the project can be placed.
A connection file specifies how the network interfaces are physically connected. The connection file is formatted with one connection per line, where the connection is specified by <tt>nfX:ethY</tt>, denoting that the interface <tt>nfX</tt> should be physically connected to <tt>ethY</tt>.<tt>nfX</tt> are the interfaces of NetFPGA and <tt>ethY</tt> are the interfaces of 10G NIC. For example for internal loopback, for all the <tt>nfX</tt> interfaces are connected to each other, the corresponding <tt>conn</tt> file will have the following configuration.

<pre>
nf0:nf0
nf1:nf1
nf2:nf2
nf3:nf3
</pre>

![](hw_loopback.jpg)

For tests in reference_switch, reference_switch_lite and reference_router, <tt>nfX</tt> are connnected to <tt>ethX</tt> interfaces, the corresponding <tt>conn</tt> file will have the following configuration.

<pre>
nf0:eth2
nf1:eth3
nf2:
nf3:
</pre>

![](hw_crossover.jpg)

**Note**: nf0 is the interface of NetFPGA-10G card closest to the PCIe and nf3 is the farthest from the PCIe. Similarly, eth2 is the interface of 10G-NIC card closest to the PCIe and eth3 is the farthest. Please ensure that you change this according to your system configuration. 

3.<tt>global</tt> is the folder which contains the <tt>setup</tt> script. The script is used to configure the IP address for the interfaces while running the hardware tests. The IP's are hard-coded in this file.
But the user has to remain concious that they will have to change the file if their interfaces are different(having a different <tt>X</tt> in <tt>ethX</tt>) or if they want to configure different IP address for the interfaces.

4.All the tests for the project have a specific naming convention. Test directories should be named <tt>both_&lt;major&gt;_&lt;minor&gt;</tt> if they can be run in both simulation and hardware,
<tt>hw_&lt;major&gt;_&lt;minor&gt;</tt> if they can be run only on hardware and <tt>sim_&lt;major&gt;_&lt;minor&gt;</tt> if they can be run only as simulation. Neither major or minor can have underscores in their name, nor can they be left blank. Inside each specific test folder, there is a <tt>run.py</tt>.

5.<tt>run.py</tt> is the executable scripts which runs the test. The  <tt>run.py</tt> calls other functions in the <tt>NFTest</tt> library. It is important to know what arguments needs to be passed to the  <tt>run.py</tt> along with the tests, so that the system can perform the tests as simulation only, hardware only or both.

Section 3- Running the tests
=============================

1.Make sure the bashrc_addon_NetFPGA_10G is updated in your system. 

2.Check if the variables like <tt>NF_ROOT,NF_DESIGN_DIR </tt> are set in the right path. Try to do an <tt>echo $NF_ROOT </tt>, <tt> echo $NF_DESIGN_DIR </tt> refer to the place you want

3.Running the test

The top level file <tt>nf_test.py</tt> file can be found inside <tt>NetFPGA-10G-live/tools/bin</tt>.

Tests are run using the <tt>nf_test.py</tt> command followed by the arguments indicating if it is a HW or sim test and what is the specific test that we would like to run. So when running the test, test mode should be specified (<tt>sim</tt> or <tt>hw</tt>). Other parameters include

* -- major &lt;string&gt;
* -- minor &lt;string&gt;

For instance : <tt>./nf_test.py hw --major loopback --minor maxsize</tt> .
For a complete list of arguments type <tt>nf_test.py --help</tt>

You can also use the [register monitoring system](https://github.com/NetFPGA/NetFPGA-public/wiki/Register-Monitoring-System) to view the contents of the register and how it is affected by running a specific test.

The HW tests have been updated to include the regread_expect functionality. 

1. We have nf10_lib.c which has the following functions regread, regwrite and regread_expect. This can be found inside <tt>NetFPGA-10G-live/tools/lib</tt> . There is a Makefile which creates a shared library (<tt>nf10_lib.so</tt>) of nf10_lib.c and import them using ctypes in python
Following are the use case for the functions in python inside the <tt>run.py</tt>

For asserting the reset_counter to 1 for clearing the registers
<pre>     
nf10_lib.regwrite(RESET_CNTRS(), 0x1)
</pre>

For asseting the reset_counter to 0 for enable the counters to increment
<pre>
nf10_lib.regwrite(RESET_CNTRS(), 0x0)
</pre>

For regread_expect value of 0 in lut_hit and 10 in lut_miss registers
<pre>
rres1= nf10_lib.regread_expect(SWITCH_OP_LUT_NUM_HITS_REG(), 0x0)
rres2=nf10_lib.regread_expect(SWITCH_OP_LUT_NUM_MISSES_REG(), 0xa)
</pre>

2.In the current implementation if the HW Test fails, we can track down if the errors were due to: 
  - packet loss and barriers related errors
  - reg read errors

Section 4- POINTS TO REMEMBER 
=============================
1.Set the design environment variables in bashrc (look at the bashrc_addon in the NetFPGA package for details). By default variables assume that the NetFPGA package is installed in root.
Following are the default contents of the bashrc
<pre>
export NF_ROOT=${HOME}/NetFPGA-10G-live
export NF_DESIGN_DIR=${NF_ROOT}/projects/reference_nic
export NF_WORK_DIR=/tmp/${USER}
export PYTHONPATH=${NF_ROOT}/lib/python:${NF_DESIGN_DIR}/lib/Python:
export LD_LIBRARY_PATH=${NF_ROOT}/lib/java/NetFPGAFrontEnd/bin:${LD_LIBRARY_PATH}
</pre>

2.Ensure the bitfile is loaded properly.

3.Modify the <tt>conn</tt> file based on your system interfaces.

4.Modify <tt>setup</tt> file is available to configure the right IP for your interfaces. Following are the default IP address and the interface names. In my work station there are two RJ-45 interfaces (eth0 and eth1), followed by the interfaces for 10G NICs (eth2 and eth3) that is the reason for the following interface names.
If you have different interface names, instead of changing the interface names for all projects, you can edit the interface names in /etc/udev/rules.d/70-persistent-net.rules. Please refer to Fedora documentation for more details.

<pre>
"eth2","192.168.100.1"
"eth3","192.168.101.1"
"nf0","192.168.200.1"
"nf1","192.168.201.1"
"nf2","192.168.202.1"
"nf3","192.168.203.1"
</pre>

5.Make sure you do a <tt>make hwtestlib</tt> on the <tt>NetFPGA-10G-live/</tt> so that the shared library (<tt>nf10_lib.so</tt>) is created. This important for running HW tests.

6.Ensure that the nf10 driver is loaded. For the NetFPGA, the generic driver can be found inside the reference_nic project (inside <tt>reference_nic/sw/host/driver</tt>). Do a <tt>make</tt> and you should be able to see the <tt>nf10.ko</tt>. Insert the driver by running the following command

<pre>
cd /go/to/the/driver/path
insmod nf10.ko
</pre> 

7.Check if your hardware connections are intact.

8.Check if the setup and the run.py files are in the proper modes (executables). If not when you run the HW tests, it will give you a "permission denied" error and the "interface not UP" errors. 