###Intro  
This project set shows the basic interconnection among the PHYs and the MACs, verifies the Zynq PL Ethernet ports as a most important feature on an ONetSwitch.  
Get the Gigabit Ethernet interfaces on the board verified.  

_Demo runs at **u-boot** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-gsg-2-4x_loopmac](https://github.com/MeshSr/onetswitch20/tree/master/ons20-gsg-2-4x_loopmac)|
|ONetSwitch30|[ons30-gsg-3-4x_loopmac](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-3-4x_loopmac)|
|ONetSwitch45|[ons45-gsg-3-4x_loopmac](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-3-4x_loopmac)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-gsg-2-4x_loopmac/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/boot.bin) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-gsg-2-4x_loopmac/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/res/onetswitch_top.bit) |
| fsbl         |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons20.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons45.elf) |
| u-boot (FAT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons20-ram.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ram.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons45-ram.elf) |
| u-boot (EXT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons20-ext.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ext.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons45-ext.elf) |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |

* Additional init./config. script.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| script       | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/res/vsc8574-setup.tcl) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/res/bcm5464_delay_mode.tcl) |

###Target  
1. Use Xilinx _AXI Ethernet_ IP for network applications, as the MACs (and internal PHYs in SGMII mode).
2. Connect the MACs (and the internal PHY) to the external PHYs, which are managed by the MDIO.  
3. Setup and test the loops at the AXI-Stream interface of _AXI Ethernet_ IP.  
4. Verify the Gigabit Ethernet interfaces on the board.

###Block Diagram  
![](https://github.com/MeshSr/wiki/blob/master/images/gsg-demo/ons-macloop-blockdiag.png)  

###Design Outline  
1. `VVD` Create a simple ZYNQ7 system with _Processing System 7_ and _Processor System Reset Module_.  
2. `VVD` Add 1x _AXI Ethernet with 'Shared Logic'_, which instantiates the quad PLL, the MMCM, and the IDELAYCTRL. Add another 3x _AXI Ethernet without 'Shared Logic'_.  
3. `VVD` Manage all the generated _AXI Ethernet_ with an AXI GP interface, using _AXI Interconnect_.  
4. `VVD` Connect 2 pairs of internal AXI-Stream Ctrl/Data loop, i.e., #0-#1 and #2-#3.

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.
* Topo setup:
  * RJ45 #0: Traffic generator/source from PC.
  * RJ45 #1-2: Loop.
  * RJ45 #3: Traffic monitor/sink to PC.
* Configure the registers inside PHY devices for initialization.  
  * (For ONS30) [vsc8574-setup.tcl](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-3-4x_loopmac/ready-to-download/res/vsc8574-setup.tcl) should be used.  
  * (For ONS45) [bcm5464_delay_mode.tcl](https://github.com/MeshSr/onetswitch45/blob/master/ons45-gsg-3-4x_loopmac/ready-to-download/res/bcm5464_delay_mode.tcl) should be used to adjust the delay mode.  
* Check the statistic counters - all zeros.  
![](https://github.com/MeshSr/wiki/blob/master/images/gsg-demo/ons-macloop-cnt-before.png)  
* Send certain number of packets from the generator and capture them on the monitor.  
* Check the statistic counters - the Rx/Tx counters from all the MACs and the generator/monitor should be the same.  
![](https://github.com/MeshSr/wiki/blob/master/images/gsg-demo/ons-macloop-cnt-after.png)  
