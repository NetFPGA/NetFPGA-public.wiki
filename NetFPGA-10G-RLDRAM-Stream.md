RLDRAM Stream contrib_projects.

This page is under construction.

![](rldram_stream_contrib_project.jpg)

After cloning NetFPGA10G-live, follow below steps to set up environments for RLDRAM projects.

1. Download [Xilinx RLDRAM memory controller](https://secure.xilinx.com/webreg/register.do?group=clickthrough&cid=55686&cancellink=http%3A%2F%2Fwww.xilinx.com%2Fsupport%2Fdocumentation%2Findex.htm&eFrom=clicklicense_accept@xilinx.com&eSubject=Xilinx+Confidentiality+Agreement&eTo=clicklicense_accept@xilinx.com&emailFile=/scripts/clickLicense_Email.txt&group=clickthrough&htmlfile=/scripts/clickLicense.htm&license=RefDesLicense) to ./contrib-projects/rldram_stream/hw/pcores/nf10_rldram_stream_v1_00_a/hdl/verilog/.

2. Extract the downloaded file at the same directory.

3. Create a directory xilinx, copy all verilog files in ./XAPP852/verilog/ to xilinx directory.

4. Do a Make outside the xilinx directory, to patch the files for our design requirements.