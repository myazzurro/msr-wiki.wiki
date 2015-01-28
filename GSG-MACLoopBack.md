###Intro  
This project set shows the basic interconnection among the PHYs and the MACs, verifies the Zynq PL Ethernet ports as a most important feature on an ONetSwitch.

_Demo runs in **u-boot**._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-gsg-2-4x_loopmac](https://github.com/MeshSr/onetswitch20/tree/master/ons20-gsg-2-4x_loopmac)|
|ONetSwitch30|[ons30-gsg-3-4x_loopmac](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-3-4x_loopmac)|
|ONetSwitch45|[ons45-gsg-3-4x_loopmac](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-3-4x_loopmac)|

###Pre-Built Images  
Notice that images for GSG projects are using FAT boot ONLY.  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| fsbl         |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (FAT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |

###Target  
1. Use Xilinx AXI Ethernet IP for network applications, as the MACs (and internal PHYs in SGMII mode).
2. Connect the MACs (and the internal PHY) to the external PHYs, which are managed by the MDIO.  
3. Setup and test the loops at the AXI-Stream interface of AXI Ethernet IP.

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1.  

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***


```  
