###FSBL  

#####Changes in Vivado2013.4  

Main changes made based on the FSBL template in Vivado2013.4, by Sep 2015.

| Board    | Changes   |
| -------- | --------- |
| ONS20    | No Change |
| ONS30    | 1. Modified diskio.c from xilffs to support TF card. |
|          | 2. Added AD9516-3 configuration method to ps7_init. |
| ONS45    | 1. Added AD9516-3 configuration method to ps7_init. |

###SSBL U-Boot

#####Changes in Vivado2013.4  

Main changes made based on the u-boot tagged 'xilinx-v2013.4' for Vivado2013.4, by Sep 2015.  
* Added configuration files to support all MeshSr's ONetSwitch.  
* Modified the mode for SPI flash from SPI_MODE_3 to SPI_MODE_1.  
* Modified some u-boot config parameters in zynq_common.h.  
