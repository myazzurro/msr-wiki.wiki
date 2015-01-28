###Intro  
This project set intends to show the availability of certain transceivers on the boards, using Xilinx IBERT tools.

_Demo runs in **Vivado hardware manager**._  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|N/A|
|ONetSwitch30|[ons30-gsg-2-gt_ibert](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-2-gt_ibert)|
|ONetSwitch45|[ons45-gsg-2-gt_ibert](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-2-gt_ibert)|

###Pre-Built Images  
Notice that in IBERT project, we use boot.bin for board clock setup while the FPGA bitfile for directly JTAG downloading.  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |`N/A` |[`Download`](#) |`N/A` |
| system.bit   |`N/A` |[`Download`](#) |[`Download`](#) |

###Target  
1. Verify the quality of the signal from/to each transceiver by sending PRBS.  
2. Check the PLL status and link status for transceivers.
3. Check the eye-diagrams.

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1. Follow the steps described in [Xilinx PG132](#) to generate the GTX Quad according to the board hardware specifications. Notice to use the correct refclk for the Quad.  
  * ONS30, 6Gbps(150MHz) or 5Gbps(125MHz)
  * ONS45, 10GBase-R 10.3125Gbps(156.25MHz)
2. Generate the final bitfile.  
3. (For ONS30) Download the boot.bin for refclk configuration.  

###Demo  
* Setup the demo environment depicted as following.

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

* (For ONS30) Prepare the images in SD/TF card, or download the pre-built ones.  
* Program the FPGA using Vivado hardware manager, follow the guide to create links among the transceivers.  
* Check the link status and bit errors. Should be without any BER. You can manually use error injection to check.  
* Optional eye-diagram scanning can be performed.  
