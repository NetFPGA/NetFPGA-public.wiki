The [NetFPGA 10G Simulations](https://github.com/NetFPGA/NetFPGA-public/wiki/NetFPGA-10G-Simulations) can verify Tx and Rx data paths simultaneously as well as register writing process. This page shows how run newly added simulations for verifying Tx, Rx, and TX-RX data paths, respectively. This simulations are limited to only Reference Nic project.

Scripts for running the simulations have been added inside the Makefile in ~/NetFPGA-10G-live/projects/referece_nic/hw/. For running simulation, go inside the ~/NetFPGA-10G-live/tools/bin and run the nf_test.py script, only for <tt>sim_tx_dma</tt>, <tt>sim_rx_dma</tt> or <tt>sim_txrx_dma</tt> tests:

<tt>cd ~/NetFPGA-10G-live/tools/bin</tt> <br/>
<tt>./nf_test.py sim --major tx --minor dma --isim --tx --packet_length {size} --packet_no {number}</tt> <br/>
or <br/>
<tt>./nf_test.py sim --major rx --minor dma --isim --rx --packet_length {size} --packet_no {number}</tt> <br/>
or <br/>
<tt>./nf_test.py sim --major txrx --minor dma --isim --txrx --packet_length {size} --packet_no {number}</tt> <br/>

To run the simulation, length and/ or number of packets should be specified. If they are not specified, it will run with default values, <tt>--packet_length = 16</tt> (in a number of byte) and <tt>--packet_no = 2</tt>.

e.g.

Tx simulation,

<tt>./nf_test.py sim --major tx --minor dma --isim --tx --packet_length 20 --packet_no 5</tt> </br>

or 

<tt>./nf_test.py sim --major tx --minor dma --isim --tx --gui --packet_length 20 --packet_no 5</tt> </br>

Rx simulation,
    
<tt>./nf_test.py sim --major rx --minor dma --isim --rx --packet_length 20 --packet_no 5</tt> </br>

or 

<tt>./nf_test.py sim --major rx --minor dma --isim --rx --gui --packet_length 20 --packet_no 5</tt> </br>

TX-RX simulation,

<tt>./nf_test.py sim --major txrx --minor dma --isim --txrx --packet_length 20 --packet_no 5</tt> </br>

or

<tt>./nf_test.py sim --major txrx --minor dma --isim --txrx --gui --packet_length 20 --packet_no 5</tt> </br>

**Before running the simulation, Do not forget to:**
* source the Xilinx tool: <tt>source /{_yourXilinxpath_}/setting64.sh</tt>
* do <tt>make</tt> inside <tt>~/NetFPGA-10G-live/tools/lib</tt> directory
* make sure the bashrc_addon_NetFPGA_10G is updated in your system. Check if all variables are set in the right path. Try to run <tt>echo $NF_ROOT</tt> and <tt>echo $NF_DESIGN_DIR</tt> and check if your directories are correct.
* check if the pyhton files are in the proper modes (executables). If not when you run the simulation tests, it will give you a "permission denied" error (change the permissions with: <tt>chmod +x {_filename_}</tt>).
