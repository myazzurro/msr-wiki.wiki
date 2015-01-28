###Intro  
This project set sets up a PCIe Root Complex inside the Zynq PL, communicating with an external Wireless NIC as a demo, to show the example PCIe enumeration and the link.  

_Demo runs as a **standalone programme** instead of u-boot._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|`N/A`|
|ONetSwitch30|[ons30-gsg-4-pcie_rc_test](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-4-pcie_rc_test)|
|ONetSwitch45|[ons45-gsg-4-pcie_rc_test](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-4-pcie_rc_test)|

###Pre-Built Images  
Notice that images for GSG projects are using FAT boot ONLY.  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     | `N/A` |[`Download`](#) |[`Download`](#) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   | `N/A` |[`Download`](#) |[`Download`](#) |
| fsbl         | `N/A` |[`Download`](#) |[`Download`](#) |
| u-boot (FAT) | `N/A` | `N/A` | `N/A` |
| u-boot (EXT) | `N/A` | `N/A` | `N/A` |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |
| misc         | `N/A` |[`Download`](#) |[`Download`](#) |

###Target  
1.

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1.  

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***


```  
