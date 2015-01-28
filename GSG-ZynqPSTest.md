###Intro  
This project set implements a minimum Zynq PS block with basic board settings, using templates provided by the SDK to test all peripherals and the DDR3 memory on the CPU side.  

###Project List  
| Board | Project |
| ----- | ------- |
|ONetSwitch20|[ons20-gsg-1-procsys](https://github.com/MeshSr/onetswitch20/tree/master/ons20-gsg-1-procsys)|
|ONetSwitch30|[ons30-gsg-1-procsys](https://github.com/MeshSr/onetswitch30/tree/master/ons30-gsg-1-procsys)|
|ONetSwitch45|[ons45-gsg-1-procsys](https://github.com/MeshSr/onetswitch45/tree/master/ons45-gsg-1-procsys)|

###Ready-to-Download  
Notice that all the pre-built images for GSG projects are using FAT boot ONLY.  
* For quick start demo.  

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| boot.bin     |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| devicetree   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| kernel       |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (FAT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| sw-lib       | `N/A` | `N/A` | `N/A` |
| sw-app       | `N/A` | `N/A` | `N/A` |

* For image assembling.

| File         | ONetSwitch20 | ONetSwitch30 | ONetSwitch45 |
| ----         |:------------:|:------------:|:------------:|
| system.bit   |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| fsbl         |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (FAT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| u-boot (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |
| rootfs (EXT) |[`Download`](#) |[`Download`](#) |[`Download`](#) |

###Design Target  
1. Setup a minimum embedded system with Linux.
2. Finish the peripheral test and memory test using SDK templates.
3. Generate the FSBL, with optional configuration for the on-board clock generator.
4. Verify the PS Ethernet.

List of the targets in SDK PeripheralTest.  

| Test | Target |
| ---- | ------ |
| ScuGicSelfTestExample | SCU/GIC |
| XDmaPs_Example_W_Intr | PS DMA |
| EmacPsDmaIntrExample  | PS Ethernet |
| QspiSelfTestExample   | QSPI |
| DcfgSelfTestExample   | Device Config. |
| ScuTimerPolledExample | SCU Timer Polling |
| ScuTimerIntrExample   | SCU Timer Interrupt |
| ScuWdtIntrExample     | SCU Watchdog Interrupt |
| WdtPsSelfTestExample  | PS Watchdog |

List of the targets in SDK MemoryTest.  

| Test | Target |
| ---- | ------ |
| PS DDR3 | DDR Wr/Rd in 32- 16- and 8-bit |
| PS RAM  | RAM Wr/Rd in 32- 16- and 8-bit |

###Block Diagram  

![](https://github.com/myazzurro/meshsr-wiki/blob/master/images/img-wiki-spacer.png)  

###Design Outline  
1. Create a minimum ZYNQ7 Processing System IP in Vivado block design, generate the wrapper and implement the design, get the final bitfile.  
2. Export the hardware design for SDK, create a new FSBL project using the template, add the configuration for the clock generator according to the [guide](#), build the FSBL for the .elf file.
3. Add and then build the PeripheralTest and MemoryTest using templates in SDK.  

###Demo  
1. Prepare the images in SD/TF card, or download the pre-built ones.
2. (For ONS30/45) Check the message "AD9516 configuration done.." or a similar one displayed during the bootloader stage. This means the on-board clock generator is correctly configured.  
3. Enable the PS Ethernet.  
  * Check the log during the startup process or 'dmesg'.  
    ```
    *** example ***
    libphy: XEMACPS mii bus: probed
    xemacps e000b000.ps7-ethernet: pdev->id -1, baseaddr 0xe000b000, irq 54
    ```
  * Configure the Ethernet port up and check the status.  
    ```
    *** example ***
    zynq> ifconfig eth0 up
    zynq> xemacps e000b000.ps7-ethernet: Set clk to 124999998 Hz
    xemacps e000b000.ps7-ethernet: link up (1000/FULL)
    ```
  * Ping other hosts or more.
4. Run the peripheral and memory test in the SDK GDB.
  * Peripheral test.  
    ```
    *** example ***
    ---Entering main---
    Running ScuGicSelfTestExample() for ps7_scugic_0...
    ScuGicSelfTestExample PASSED
    ScuGic Interrupt Setup PASSED
    Running XDmaPs_Example_W_Intr() for ps7_dma_s...
    Test round 0
    XDmaPs_Example_W_Intr PASSED
    Running Interrupt Test  for ps7_ethernet_0...
    EmacPsDmaIntrExample PASSED
    Running QspiSelfTestExample() for ps7_qspi_0...
    QspiPsSelfTestExample PASSED
    Running DcfgSelfTestExample() for ps7_dev_cfg_0...
    DcfgSelfTestExample PASSED
    Running ScuTimerPolledExample() for ps7_scutimer_0...
    ScuTimerPolledExample PASSED
    Running Interrupt Test  for ps7_scutimer_0...
    ScuTimerIntrExample PASSED
    Running Interrupt Test  for ps7_scuwdt_0...
    ScuWdtIntrExample PASSED
    Running WdtPsSelfTestExample() for ps7_wdt_0...
    WdtPsSelfTestExample PASSED
    ---Exiting main---
    ```
  * Memory test.  
    ```
    *** example ***
    --Starting Memory Test Application--
    NOTE: This application runs with D-Cache disabled.As a result, cacheline requests will not be generated
    Testing memory region: ps7_ddr_0
    Memory Controller: ps7_ddr
    Base Address: 0x00100000
    Size: 0x3ff00000 bytes
    32-bit test: PASSED!
    16-bit test: PASSED!
    8-bit test: PASSED!
    Testing memory region: ps7_ram_1
    Memory Controller: ps7_ram
    Base Address: 0xffff0000
    Size: 0x0000fe00 bytes
    32-bit test: PASSED!
    16-bit test: PASSED!
    8-bit test: PASSED!
    --Memory Test Application Complete—
    ```  
