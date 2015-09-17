###Intro  
The OpenFlowSwitch(SWFT, Software Flow Table ONLY) reference design provides a set of board-specific projects.  
This design runs cross-compiled OpenFlow vSwitch ([CPqD ofsoftswitch13](#)) simply on [a Linux host with NICs](#).  

_Demo runs at **Linux** level._  

###Features  
| Feature | Description |
| ------- | ----------- |
| Network STD.    | IEEE 802.3, IEEE 802.3u, IEEE 802.3ab |
| Physical Layer  | 1. 1000/100/10Mbps Copper RJ45|
|                 | 2. support Auto MDIX, support Auto Neg. |
| DataLink Layer  | 1. RGMII(ONS45 ONS20)/SGMII(ONS30) |
|                 | 2. support Promiscuous Mode (default promiscuous) |
|                 | 3. support MDIO management to all PHYs |
| Switch Method   | Store-and-Forward |
| Switch Rate     | ~200Mbps(by CPU single core@800MHz) |
| OpenFlow        | v1.3 |
| Flow Table      | Multiple, pipelined, default 64 |
| Meter Table     | Supported |
| Match Fields    | All OF1.3 fields |

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-app51-ref_ofssw](https://github.com/MeshSr/onetswitch20/tree/master/ons20-app51-ref_ofssw)|
|ONetSwitch30|[ons30-app51-ref_ofssw](https://github.com/MeshSr/onetswitch30/tree/master/ons30-app51-ref_ofssw)|
|ONetSwitch45|[ons45-app51-ref_ofssw](https://github.com/MeshSr/onetswitch45/tree/master/ons45-app51-ref_ofssw)|

###Pre-Built Images  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-app51-ref_ofssw/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/boot.bin) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-app51-ref_ofssw/ready-to-download/boot.bin) |
| devicetree   |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-app51-ref_ofssw/ready-to-download/devicetree.dtb) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/devicetree.dtb) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-app51-ref_ofssw/ready-to-download/devicetree.dtb) |
| kernel       |[`Download`](https://github.com/MeshSr/common-bin/blob/master/kernel/uImage) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/kernel/uImage) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/kernel/uImage) |
| rootfs (EXT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/rootfs/rootfs_ext4.tar.gz) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/rootfs/rootfs_ext4.tar.gz) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/rootfs/rootfs_ext4.tar.gz) |
| sw-lib       |[`Download`](https://github.com/MeshSr/common-bin/tree/master/lib) |[`Download`](https://github.com/MeshSr/common-bin/tree/master/lib) |[`Download`](https://github.com/MeshSr/common-bin/tree/master/lib) |
| sw-app       |[`Download`](https://github.com/MeshSr/common-bin/tree/master/ofs-sw) |[`Download`](https://github.com/MeshSr/common-bin/tree/master/ofs-sw) |[`Download`](https://github.com/MeshSr/common-bin/tree/master/ofs-sw) |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-app51-ref_ofssw/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/res/onetswitch_top.bit) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-app51-ref_ofssw/ready-to-download/res/onetswitch_top.bit) |
| dt source    |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-app51-ref_ofssw/ready-to-download/res/devicetree.dts) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/res/devicetree.dts) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-app51-ref_ofssw/ready-to-download/res/devicetree.dts) |
| fsbl         |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons20.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons45.elf) |
| u-boot (FAT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons20-ram.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ram.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons45-ram.elf) |
| u-boot (EXT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons20-ext.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ext.elf) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons45-ext.elf) |
| rootfs (FAT) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/rootfs/uramdisk.image.gz) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/rootfs/uramdisk.image.gz) |[`Download`](https://github.com/MeshSr/common-bin/blob/master/rootfs/uramdisk.image.gz) |

###Target  
1.

###Block Diagram  

![](https://github.com/MeshSr/wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1.

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***

```  
