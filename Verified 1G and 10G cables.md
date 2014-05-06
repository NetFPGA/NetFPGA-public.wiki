This page summarizes the cables and SFP/SFP+ modules and boards that we have tested or are planning to test in conjunction with the NetFPGA-10G board.

# Cables:

**Type**
**Physical Flavor **
**Manufacturer, Length and Part Number**
**Status**

## 10G (SFP+)
### Direct Attach
* HP ProCurve 10GbE SFP+ 1m Direct Attach, Model J9281B : PASSED
* GORE SFP+ Eyeopener+ copper cable, 24 AWG, SFF-8431, 10 meter : PASSED
* GORE copper cable, 32 AWG, SFF-8431, 1 meter : PASSED
* Amphenol 10GbE SFP+ Direct Attach Copper Cable, 0.5m : PASSED
* GEVISTA SFP-10GB-LR10-C : Under Verification

### 10GBASE-SR
* Finisar FTLX8571D3BCL, 850nm + cable 10m Short Wave Optical Fibre Cable, LC LC, 850nm Multi-Mode 50/125, OM3 : PASSED
* Huawei 3Com WTD RTXM228-551 850nm 10GBASE-SR : PASSED
* Finisar FTLX8571D3BCL, 850nm + cable 2m Short Wave Optical Fibre Cable, LC LC, 850nm Multi-Mode 50/125, OM3 : PASSED
* Myricom SR loopback device 10G-SR-LOOPBACK : PASSED

### 10GBASE-LR
* [Advantage Optics SFP-10GB-LR](http://www.advantageoptics.com/SFP-10G-LR.html), 1310nm + 2m cable: PASSED

## 1G (SFP)
### 1000BASE-T
* Finisar, FCLF-8521-3 active copper SFP (with 1000BASE-X auto-negotiation enabled) : PASSED. We suggest try out SFP modules with 1000BASE-X auto-negotiation feature since we cannot disable it on AEL2005 side. See http://www.finisar.com/sites/default/files/pdf/appnotes/Girr0AAN-2036%20FCxx-852x-3%20FAQrevD1.pdf
* 3COM 3CSFP93-4500 - working on 10G board

### 1000BASE-X
* Delta LCP-1250B4QSRBTE - working on 10G board
* Finisar FTLF1319P1BTL - working on 10G board
* Avago AFCT-5710APZ - working on 10G board
* Ericsson (Delta) RDH 102 45/1 - working on 10G board
* Tellabs TR-0011 (MM) - working on 10G board

# Third-party boards:

We have tested NetFPGA-10G card with the following Third-Party device.

**Type**
**Manufacturer and Part Number**

## 10G
* Myricom 10G-PCIE2-8B2-2S NIC Dual Port NIC, available [[here|http://stordis.com/catalogue/product/s=myricom-10gpcie28b22s]].
* [[Intel® 82599|http://ark.intel.com/products/series/32609]]
* Solarflare SFN5162F Dual Port 10GbE SFP+ Server Adapter ([[product line|http://www.solarflare.com/10GbE-Performant-Server-Adapters]], [[PDF|http://www.solarflare.com/10GbE-Performant-Server-Adapters]])