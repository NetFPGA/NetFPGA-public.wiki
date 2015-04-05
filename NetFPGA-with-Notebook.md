I tested the NetFPGA-1G-CML board with my laptop via a PCMCIA-to-PCIe adapter if it's running. I use the PE4L-EC060A converter from Bplus company. My test is succesful on very short time. You will consume very short time than setting up NetFPGA within a desktop computer. The materials you need are listed below:

* SPB087 (ExpressCard 34 to 54 bracket): [SPB087](http://www.hwtools.net/Accessory/SPB087.html)
* PE4L-EC060A: [PE4L-EC060A](http://www.hwtools.net/Adapter/PE4L%20V2.1.html)

My host laptop model is HP-ProBook-6450b and I have to use a 34-to-54 PCMCIA bracket passive device. On the PE4L-EC060A board there are PCB notes layer how to configure the jumpers and switches. My switch configuration and fixed running with NetFPGA-1G-CML board configurations are SW1 PERST# Delay position:1-Disabled and SW2 PCIe card position: 2-3 (x2,4,8,16). (Because NetFPGA-1G-CML board PCIe interface is PCIe x4)  No extra power supply needed. It's very easy. And the jpegs are below too. If you need further assistance regarding this publication you can send an e-mail to kursat.gol@oeee.web.tr or go to [www.oeee.web.tr](http://oeee.web.tr/2015/04/01/netfpga-with-laptop/) my blog.

Have develop your own open platform network with your mobile host PC and mobile NetFPGA !!!

![PCMCIA-to-PCIe](http://oeee.web.tr/wp-content/uploads/P1030425.jpg)
![lspci](http://oeee.web.tr/wp-content/uploads/r_lspci.png)

Note: I thank you to my wife [Aysegul Kiraba Gol](https://tr.linkedin.com/pub/ayşegül-kiraba-göl/2/b1a/b01/en) one more again for her trust and belief to my ambition.