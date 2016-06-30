###Intro  
The OpenFlowSwitch(SWFT, Software Flow Table ONLY) reference design provides a set of board-specific projects.  
This design runs cross-compiled OpenFlow 1.3 Software Switch ([CPqD ofsoftswitch13](https://github.com/CPqD/ofsoftswitch13)) simply on [a Linux host with NICs](https://github.com/MeshSr/wiki/wiki/REF-NIC).  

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

* Additional init./config. script.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| script       |[`Download`](https://github.com/MeshSr/onetswitch20/blob/master/ons20-app51-ref_ofssw/ready-to-download/init.sh) |[`Download`](https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/init.sh) |[`Download`](https://github.com/MeshSr/onetswitch45/blob/master/ons45-app51-ref_ofssw/ready-to-download/init.sh) |

###Design Outline  
* System hardware and software  
The original _ofsoftswitch13_ runs as an application on the Linux host - no additional requirements on the system hardware and software.  
Reuse the images from [Reference NIC](https://github.com/MeshSr/wiki/wiki/REF-NIC) project.  

* Application and dependencies
The _ofsoftswitch13_ is an OF1.3 compatible **user-space** software switch implementation. This application and the dependent libraries need to be cross-compiled for ARM architecture.  
Find the instructions to make the cross-compilation [here](https://github.com/MeshSr/wiki/wiki/Topic-OfSoftSwitch13).
  * the libraries need to be taken care of since the multi-level dependency. You can find the pre-built ones [here](https://github.com/MeshSr/common-bin/tree/master/lib).  
  * given the libs,  _ofsoftswitch13_ is easy to be ported to ONetSwitch platform - download the source code [repo](https://github.com/MeshSr/ofs-sw) to build a new one, or use the pre-built one.  

* Initialization script
The _init.sh_ is called by Linux rcS. This is a very important startup script configuring your own OpenFlow switch in certain topo/scenario.  
You can find the _init.sh_ in every ready-to-download folder for belows
  * OpenFlow switches and controller IP settings, dpid(OpenFlow datapath ID) auto generation, MAC address auto generation  
  * configure then start the _ofdatapath_ for _ofsoftswitch13_ data plane implementation, i.e., switching  
  * configure then start the _ofprotocol_ for _ofsoftswitch13_ control plane implementation  
  * optionally send pro-active entries to the flow tables using _dpctl_ for user specific cases  

###Demo  
This is a demo without any controller in the scenario. Here's another page showing [how to run with RYU applications](https://github.com/MeshSr/wiki/wiki/Run-RYU-Buildin-App).  

* Prepare the images in SD/TF card, following the instructions [here](https://github.com/MeshSr/wiki/wiki/Run-RYU-Buildin-App).  
* Setup the topo like below.  

![](https://github.com/MeshSr/wiki/blob/master/images/app-demo/ons-ofs-topo-dpctl.png)  

* Without connecting to any controller, manually send entries to enable the bidirectional communication between the two PCs.  

```  
*** example ***

zynq> <ofsoftswitch-path>/utilities/dpctl tcp:127.0.0.1:6632 flow-mod cmd=add,table=0,prio=1 in_port=1 apply:output=2
zynq> <ofsoftswitch-path>/utilities/dpctl tcp:127.0.0.1:6632 flow-mod cmd=add,table=0,prio=0 in_port=2 apply:output=1

```  

* Ping each other, should get the response.
