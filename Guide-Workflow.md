###Overview  
A bottom-up approach is recommended when developing on the Xilinx Zynq SoC-based  ONetSwitch. The figure shows a typical hierarchy of the system.

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)

For any layer or component in this hierarchy, you can either download the pre-built images for quick use, or modify then generate it by yourself in the way described below.  
You need to install Xilinx design tools (e.g. Vivado, SDK), and better work with a Linux environment when developing the high layer softwares.

###Get Prepared
* Prepare the Boot Medium  
_Xilinx Zynq SoC offers different types for system booting, on your demand.  
Here in the GitHub for an ONetSwitch, the SD boot is chosen as default. An FAT partition in the size of 512MB is used for storing the boot and kernel images, while an EXT partition typically larger than 1GB is for the root file system and the applications(e.g. OpenFlow switch software).  
For the detailed how-to, please refer to Xilinx Wiki [Prepare Boot Medium](http://www.wiki.xilinx.com/Prepare+Boot+Medium)._  
* Setup a Serial Console  
_It is a must to use the USB-UART when running an interactive program on the platform or debugging. Here's a helpful link on Xilinx Wiki guiding you to [Setup a Serial Console](http://www.wiki.xilinx.com/Setup+a+Serial+Console)._  
* Install Xilinx Tools  
_Xilinx Vivado and SDK must be installed for ONetSwitch development. [Download](http://www.xilinx.com/support/download.html)  
Notice that, by 2014 Q4, all our projects are developed with Vivado 2013.4.  
When working in a Linux environment, especially for software developers, remember to setup the environment variables for cross compiler and the Vivado/SDK tools._  

```bash
export CROSS_COMPILE=arm-xilinx-linux-gnueabi-
source <path-to-installation>/Vivado/<version>/settings32.sh # OR
source <path-to-installation>/Vivado/<version>/settings64.sh
```

###Use Pre-Built Images  
The pre-built images can be fetched mainly from  
* [common-bin](https://github.com/MeshSr/common-bin)  
_This repo stores the common FSBL, SSBL(u-boot), Linux kernel(uImage) and root file system(rootfs), as well as the SDN/OpenFlow executables. It is easy to find them in the repo according to the folder and file names._  
_The boot loaders are board-dedicated, while the kernel image and the rootfs are applicable to all ONetSwitch boards._  
* ready-to-download  
_This is a sub-folder associated with each project, usually contains the FPGA image(system.bit) and the project-specific devicetree blob(devicetree.dtb)._  
_The boot.bin, which is created by Xilinx SDK, always consists of the common FSBL and u-boot from common-bin above, and the project-specific system.bit._  

An example here to prepare for an OpenFlow software switch (ofs-sw) on ONetSwitch30 using pre-built images.  
You need to collect following items and make copies of them to the FAT partition.  

| File | Repo | Link |
| ---- | ---- | ---- |
| boot.bin | onetswitch30 | [ready-to-download/boot.bin]( https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/boot.bin) |  
| devicetree | onetswitch30 | [ready-to-download/devicetree.dtb]( https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/devicetree.dtb) |  
| kernel | common-bin | [kernel/uImage](https://github.com/MeshSr/common-bin/blob/master/kernel/uImage) |

You need also to extract the compressed rootfs to the EXT partition and then put the application images to somewhere in the extracted folder structure. In this case, some runtime libs are required by the OpenFlow application.

| File | Repo | Link |
| ---- | ---- | ---- |
| rootfs | common-bin | [rootfs/EXT.tar.gz](https://github.com/MeshSr/common-bin/blob/master/rootfs/EXT.tar.gz) |
| sw-lib | common-bin | [lib/*](https://github.com/MeshSr/common-bin/tree/master/lib)|
| sw-app | common-bin | [ofs-sw/*](https://github.com/MeshSr/common-bin/tree/master/ofs-sw) |

Notice that, all the boot.bin are prepared to start the kernel in the EXT partition, using the pre-built u-boot with suffix -ext.elf in its file name. If you want to simply run all in an FAT partition, rootfs as uramdisk and the u-boot with suffix -ram.elf.
The FPGA image should be used in the boot.bin regeneration.

| File | Repo | Link |
| ---- | ---- | ---- |
| system.bit | onetswitch30 | [ready-to-download/res/onetswitch_top.bit](https://github.com/MeshSr/onetswitch30/blob/master/ons30-app51-ref_ofssw/ready-to-download/res/onetswitch_top.bit) |
| fsbl | common-bin | [fsbl/fsbl-ons30.elf](https://github.com/MeshSr/common-bin/blob/master/fsbl/fsbl-ons30.elf) |
| u-boot (FAT) | common-bin | [u-boot/u-boot-ons30-ram.elf](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ram.elf) |
| u-boot (EXT) | common-bin | [u-boot/u-boot-ons30-ext.elf](https://github.com/MeshSr/common-bin/blob/master/u-boot/u-boot-ons30-ext.elf) |
| uramdisk | common-bin | [rootfs/uramdisk.image.gz](https://github.com/MeshSr/common-bin/blob/master/rootfs/uramdisk.image.gz) |  

###Build the System
#####Zynq Hardware Design
The Zynq hardware design generates the system.bit, defining the ARM CPU settings in Zynq PS and the FPGA bitstream in Zynq PL.  
* Create IP cores and hardware design
* Configure the processor
* Add and integrate IP cores
* Generate the bitstream
* Export the hardware design to SDK

The entire process is implemented in Xilinx Vivado tool. See more information in our [Hardware Design Guide](#).  
#####Zynq Software Design
The Zynq software design introduces several steps to build up an entire embedded system, from boot loader to Linux kernel, including
* First stage boot loader, FSBL
* Second stage boot loader, SSBL, using u-boot
* Root file system, rootfs
* Device tree
* Linux kernel  

The process needs Xilinx SDK, and working environment in Linux with cross compiler installed. See more information in our [Software Design Guide](#).  
#####Application Design
_more information's coming soon.._  

###Integrate and Test
#####Prepare the Boot Image
The boot image, boot.bin, is created in Xilinx SDK, by assembling the FSBL, the FPGA image, and the SSBL in sequence.  
1. Select 'Xilinx Tools' from the SDK menu
2. Choose 'Create Zynq Boot Image', a pop-up appears
3. Add _fsbl.elf_, _system.bit_, _u-boot.elf_ sequentially
4. Click 'Create Image' and wait for the generation
5. Rename the output binary to _boot.bin_

#####Use the Project Test Guide
In each of the project user guide, we provide a test sequence as a demo, for you reference.
The sequence often shows the usage of the board or the application we built. Please try them to learn the features and help us to improve.



###Build FSBL  
An FSBL can be generated within the template in SDK, based on the exported hardware description from Vivado system design.  
We have done some patches to the template (for ONS30 and some applications), and added functions to program the clock generator during the boot stage (for ONS30 and ONS45). So it is recommended to make use of the pre-built FSBLs directly instead of regenerating, unless the following PS clock settings doesn't meet your design.  

| PS Clock | Frequency |
| -------- | --------- |
| FCLK0    | 125MHz    |
| FCLK1    | 75MHz     |
| FCLK2    | 200MHz    |
| FCLK3    | unused    |


###Build SSBL (u-boot)  
This step must be done in a Linux environment.  
[Download](https://github.com/MeshSr/u-boot-meshsr) our official u-boot repo, and refer to the Xilinx Wiki [Build U-Boot](http://www.wiki.xilinx.com/Build+U-Boot) for u-boot generation.  
To build u-boot for ONetSwitch execute
```bash
git clone https://github.com/MeshSr/u-boot-meshsr
cd u-boot-meshsr

make zynq_ons20_config # OR
make zynq_ons30_config # OR
make zynq_ons45_config

make ARCH=arm CROSS_COMPILE=arm-xilinx-linux-gnueabi-
```

Notice that the generated file 'u-boot' should be renamed with .elf extension. And pay attention to the usage of _mkimage_.  
```bash
mv u-boot u-boot-<any suffix>.elf
```

The official u-boot for ONetSwitch is derived from [Xilinx u-boot](https://github.com/Xilinx/u-boot-xlnx). For details please refer to the [u-boot](#) wiki.

###Build and Modify Rootfs
Please refer to Xilinx Wiki [Build and Modify a Rootfs](http://www.wiki.xilinx.com/Build+and+Modify+a+Rootfs).  
You can download a pre-built one directly from our repo.  

###Build Device Tree Blob
There are two ways to create .dtb through Xilinx Wiki [Build Device Tree Blob](http://www.wiki.xilinx.com/Build+Device+Tree+Blob).  
Changes has been done on the original tcl-generated .dts when requiring more device/driver supporting. The recommended way is to take ours for reference and the baseline, learn to make changes on our modified .dts, and finally generate the .dtb using the Linux device tree complier.
```bash
<path-to-kernel-src>/script/dtc/dtc -I dts -O dtb -o devicetree.dtb devicetree.dts
```
The modification on the devicetree is closely related to the board hardware and the driver support. Please refer to our [Linux kernel](#) wiki for more information.  

###Build Linux Kernel
This step must be done in a Linux environment.  
[Download](https://github.com/MeshSr/linux-meshsr) our official Linux repo, and refer to the Xilinx Wiki [Build Kernel](http://www.wiki.xilinx.com/Build+Kernel) for kernel generation.  
To build kernel for ONetSwitch execute
```bash
git clone https://github.com/MeshSr/linux-meshsr
cd linux-meshsr

cp -p arch/arm/configs/meshsr_ons_defconfig .config
make uImage UIMAGE_LOADADDR=0x8000 ARCH=arm CROSS_COMPILE=arm-xilinx-linux-gnueabi-
```

The official Linux kernel for ONetSwitch is derived from [Xilinx Linux](https://github.com/Xilinx/linux-xlnx). For details please refer to the [Linux kernel](#) wiki.
