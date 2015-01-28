###Intro  
This project set is for ONetSwitch45 QDRII+ only, implementing a migrated QDRII+ example design from Kintex-7 MIG2.0.

_Demo runs in **u-boot**._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|`N/A`|
|ONetSwitch30|`N/A`|
|ONetSwitch45|[ons45-gsg-5-mqdr_test](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-5-mqdr_test)|

###Pre-Built Images  
Notice that images for GSG projects are using FAT boot ONLY.  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     | `N/A` | `N/A` |[`Download`](#) |
| devicetree   | `N/A` | `N/A` | `N/A` |
| kernel       | `N/A` | `N/A` | `N/A` |
| rootfs (FAT) | `N/A` | `N/A` | `N/A` |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   | `N/A` | `N/A` |[`Download`](#) |
| fsbl         | `N/A` | `N/A` |[`Download`](#) |
| u-boot (FAT) | `N/A` | `N/A` |[`Download`](#) |
| u-boot (EXT) | `N/A` | `N/A` |[`Download`](#) |
| rootfs (EXT) | `N/A` | `N/A` | `N/A` |

###Design Target  
1. Check the calibration-done signal for QDRII+.  
2. Check the error status of the example traffic generator for QDRII+ write/read.  

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1.  

###Demo  
* Prepare the images in SD/TF card, or download the pre-built ones.

```  
*** example ***


```  
