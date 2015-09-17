###Overview  
ONetSwitch20 is an All Programmable open networking innovation platform.  
ONetSwitch20 adopts the Xilinx Zynq-7000 as the All Programmable CPU, and the Avnet/Digilent Zedboard as the motherboard. And it utilizes the MeshSr FMC4GE daughter card to extend four Gigabit Ethernet interfaces. Meanwhile, ONetSwitch20 strengthens reference designs of network interfaces and network applications, and customizes the common platform for mother card to a network system node with powerful performance on network process.  

###Features  
* General
  * Main Silicon _XC7Z020-1CLG484_
  * Power Supply _DC 12V_
  * Primary Config. _SD card_
  * Auxiliary Config. _QSPI flash/JTAG_
* Processing System
  * Processor _Dual ARM Cortex-A9@800MHz_
  * Cache _(L1)32KB Inst. + 32KB Data per core; (L2)512KB; (OCM)256KB_
  * DRAM _DDR3 512MBytes_
  * Flash _Quad SPI flash 256Mb_
  * DMA _8 channel (4 for Programmable Logic)_
  * Ethernet _1x GE RJ45_
  * Peripherals _USB OTG / USB-UART / USB JTAG / SD card_
* Programmable Logic
  * FPGA Logic _85K LCs, Artix-7, ~1.3M ASIC gates_
  * Host I/F _AMBA AXI4 interconnect, max 100Gbps between PS-PL_
  * Ethernet _4x GE RJ45 (FMC LPC extension)_
  * Peripherals _I2S ADC / HDMI / VGA / OLED_
  * User IO _user LEDs/push buttons/DIP switch_

###Block Diagram  

![](https://github.com/MeshSr/wiki/blob/master/images/ons20-hw-block-1.png)  

![](https://github.com/MeshSr/wiki/blob/master/images/ons20-hw-block-2.png)  

###Specification
For details of the board hardware, please download the [ONetSwitch20 Hardware User Guide](https://github.com/MeshSr/wiki/blob/master/doc/msr-ons20-hwug.pdf).
