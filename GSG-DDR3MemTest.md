###Intro  
This project set is for ONetSwitch30 DDR3 on Zynq PL side only, implementing an example design to show the write/read process.

_Demo runs at **u-boot** level._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|`N/A`|
|ONetSwitch30|[ons30-gsg-5-mddr_test](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-5-mddr_test)|
|ONetSwitch45|`N/A`|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-5-mddr_test/ready-to-download/boot.bin) | `N/A` |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   | `N/A` |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-gsg-5-mddr_test/ready-to-download/res/onetswitch_top.bit) | `N/A` |
| fsbl         | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) | `N/A` |
| u-boot (FAT) | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ram.elf) | `N/A` |
| u-boot (EXT) | `N/A` |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ext.elf) | `N/A` |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |

###Target  
1. Check the calibration-done signal for PL DDR3.  
2. Read/Write the DDR3 using u-boot commands.  

###Design Outline  
1. `VVD` Create a simple ZYNQ7 system with _Processing System 7_ and _Processor System Reset Module_.  
2. `VVD` Add a _Memory Interface Generator_ with the DDR pin assignment specified in the hardware spec.
3. `VVD` Manage the generated DDR3 controller with an AXI GP interface, using _AXI Interconnect_.  
4. `VVD` Button and LED indicators  
  * SW5: Manual reset.
  * DS8: 125MHz clock from the Processing System.
  * DS9: MMCM lock, active high.
  * DS10: calibration-done, active high.
  * DS11: system reset, active low.  

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.
* Check the LEDs, especially DS9 MMCM lock then DS10 the calibration should be done.
* Reset it with button SW5 and then release the reset, the calibration-done would recover.
* Read/Write the DDR3 by typing the md/mw command in the u-boot.

![](https://github.com/MeshSr/wiki/blob/master/images/gsg-demo/ons30-ddr3-rw.png)
