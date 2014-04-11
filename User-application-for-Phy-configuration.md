In the current NetFPGA project, AEL2005 is programmed by the Microblaze through the MDIO. The actual AEL2005 datasheet is available from NetLogic (now broadcom) under an NDA. The original AEL2005 code for NetFPGA-10G was taken from an open-source driver- we use the same programming sequence to setup the AEL2005.

We are now providing a user application that can configure the phy chips without the need for microblaze. This implies that while building designs that are resource constrained, the microblaze can be removed and the phy configuration can be performed by the user application described in the below section.

## Project specific files:

The user application files can be found inside
projects/reference_nic/sw/host/apps/

Describe shortly what these files do.

## How to use the files:

After we program the NetFPGA with a project bitfile and load the driver, the driver can detect if the the phy chips have already been configured. 

Show the image dump

Based on that decision, we can decide if the phy chips need to be configured.   

show the dump of how to configure the phy