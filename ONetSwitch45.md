###Overview  
ONetSwitch45 is an All Programmable open networking innovation platform.  
ONetSwitch45 is based on the Xilinx Zynq-7000 SoC, adopts the Gigabit ports and the 10G ports, and can extend wireless or storage. Both its software and hardware can realize custom programming. Its reference designs are abundant and flexible, can be used to various researches on the evolution of network prototypes, and the development of customized network products. Especially, the features of the miniaturization and low power are adapted to the multi-node network tests and deployments.  

###Features  
* General
  * Main Silicon _XC7Z045-2FFG676_
  * Power Supply _DC 12V_
  * Primary Config. _SD card_
  * Auxiliary Config. _QSPI flash/JTAG_
* Processing System
  * Processor _Dual ARM Cortex-A9@800MHz_
  * Cache _(L1)32KB Inst. + 32KB Data per core; (L2)512KB; (OCM)256KB_
  * DRAM _DDR3 1GBytes_
  * Flash _Quad SPI flash 256Mb_
  * DMA _8 channel (4 for Programmable Logic)_
  * Ethernet _1x GE RJ45_
  * Peripherals _USB / USB-UART / USB JTAG / SD card_
* Programmable Logic
  * FPGA Logic _350K LCs, Kintex-7, ~5.2M ASIC gates_
  * Host I/F _AMBA AXI4 interconnect, max 100Gbps between PS-PL_
  * SRAM _QDRII+ 72Mb, 57.6Gbps@400MHz_
  * Ethernet _4x GE RJ45, 4x 10GE SFP+_
  * Peripherals _FMC HPC, including 3x 10Gbps XCVRs_
  * User IO _user LEDs/push buttons/DIP switch_
  * Extension _mini PCIe for wireless NIC or SSD_

###Block Diagram  

![](https://github.com/MeshSr/wiki/blob/master/images/ons45-hw-block.png)  

###Board Layout  

![](https://github.com/MeshSr/wiki/blob/master/images/ons45-hw-layout-1.png)  

![](https://github.com/MeshSr/wiki/blob/master/images/ons45-hw-layout-2.png)  

###Specification
For details of the board hardware, please download the [ONetSwitch45 Hardware User Guide](https://github.com/MeshSr/wiki/blob/master/doc/msr-ons45-hwug.pdf).
