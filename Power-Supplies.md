The NetFPGA-1G requires a 12V, 5A, or greater power source. Power is supplied via the J17 Molex connector at the 
rear of the PCB, as is often done with high performance PC graphics cards. No power is supplied via the PCIe 
motherboard bus connector. If a PCIe Molex connector is not available, an adapter (Logisys AD201 or equivalent) 
can be used to convert the more common 12V 6-pin connections to the required PCIe Molex.

When not installed on a PC motherboard, the NetFPGA-1G can be used on a desktop with the included support 
posts. Either a stand-alone PC power supply or a power brick (e.g. Digilent SWPS-60W) can be used to provide 
power on the desktop, but a special adapter must be used with the power brick (Fig. 1.). Note that power bricks 
use a keyed connector that is incompatible with the J17 Molex connector. Do not attempt to force a power brick 
connector into J17. If you wish to use a power brick with the NetFPGA-1G on the desktop, construct an adapter like 
that shown in Fig. 1. Note that the connectors are shown from the connection side in the diagram.

Analog Devices voltage regulators provide a number of on-board power and reference voltages that are derived 
from the main 12V supply, as shown in Table 1. Supply power-on and power-off sequencing follows manufacturer 
recommendations. The on-board battery that supports encryption key storage and the real-time clock is charged 
when the PCB is powered on and should not need to be replaced during the lifetime of the board.

VADJ controls the signal levels used between the FMC connector and two FPGA Select I/O banks and can be set to 
1.2 V, 1.8 V, 2.5 V, or 3.3 V as needed. The board is shipped with the VADJ supply turned off. To turn on VADJ, 
jumper JP5 is installed and the FPGA is configured to drive the VADJ_EN pin (AD16) high. The VADJ voltage is 
selected via the FPGA configuration using pins AF19 and AF20 as shown in Table 1.

When jumper JP4 is in place, the USB HID connector provides 5V at up to 0.5 A to external USB devices, including 
keyboards, mice, and thumb drives. An Analog Devices ADM1177 hot swap controller and power monitor is used 
to limit output current and allow safe device attachment and removal while the board is powered up. The PIC can 
also measure USB current and voltage by accessing the on-chip power monitor via the PIC I2C peripheral bus.