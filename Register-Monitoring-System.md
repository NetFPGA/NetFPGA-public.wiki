The register monitoring system is used to monitor the status of the registers while running the HW tests.
Each of the reference projects will have the corresponding sw register monitoring system inside the <pre>sw/host/register_monitor/</pre> folder.
Once you have the system ready to run the HW tests as mentioned here, you can proceed with the following

Move into the corresponding  
<pre>
[root@nf-test109 ~]# cd $NF_DESIGN_DIR
[root@nf-test109 reference_switch_lite]# cd sw/host/register_monitor/
</pre>

Run the Make file and you will get the executable.
[root@nf-test109 register_monitor]# make

use watch ./{executable_name}  to monitor the system.
<pre>
[root@nf-test109 register_monitor]# watch ./switch_lite_regs
</pre>

The register system for reference_switch_lite project will look like below.

![] (register_monitor.png) 

Below shows two images while we run the HW Tests for reference_switch_lite. The left terminal is one in which the tests are run and on the right terminal we observe the register changes.

 ![] (switch_lite_test1.png)
 ![] (switch_lite_test2.png) 