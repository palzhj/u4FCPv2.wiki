# u4FCP - MicroTCA.4 fast control and proccess board
# Introduction
## Overview
To provide the generic clock, trigger and control function and fulfill the data transmission performance requirement in high energy physics (HEP) experiments, an u4FCP and uRTM were developed based on the Advanced Mezzanine Card (AMC) and the Micro Rear Transition Module (RTM) speciﬁcation. Built around the Xilinx Kintex UltraScale+ FPGA, the u4FCP provides users with a platform with data memory, reference clock and trigger connections that are required in general experiments. In addition, u4FCP and uRTM have access to four on-board  VITA-57.1 FPGA Mezzanine Card (FMC) sockets with a large array of conﬁgurable I/O and high-speed links up to 28 Gbps.
## Block Diagram
A block diagram of the u4FCP and uRTM is shown below.

<img src="https://github.com/palzhj/u4FCP/blob/main/readme/figures/block_diagram.PNG" width="800px">

## Board Features
The u4FCP and uRTM features are listed in this section. Detailed information for 
each feature is provided in Component Descriptions in following sections.
### u4FCP
* Kintex UltraScale+ XCKU11P FPGA
* Memory
1. Two up to 16G-Byte DDR4 SODIMM with 72-bit wide data bus
2. 2K-bit I2C Serial EEPROM with EUI-48™ Identity, providing a unique node Ethernet MAC address for mass-production process
3. 1M-bit I2C Serial EEPROM for MMC
4. 256M-bite Quad SPI Flash for storing the FPGA ﬁrmware bitstreams
* Configuration
1. JTAG from AMC backplane
2. JTAG header provided for use with Xilinx download cables such as the Platform Cable USB II or Digilent usb cable
* Clock sources
1. AMC backplane redundant clocks
2. FMC input/output clocks
3. LEMO input clock
4. Si570 I2C programmable LVDS clock generator
5. Si5345 programmable clock multiplier jitter attenuator
6. Si5332 programmable clock generator
* 52 GTY/GTH transceivers (5 GTY Quads and 8 GTH Quads)
1. FMC HPC connector (8 GTY/GTH transceivers) x2
2. AMC ports (16 GTH transceivers)
3. RTM ports (20 GTY/GTH transceivers)

<img src="https://github.com/palzhj/u4FCP/blob/main/readme/figures/GT_Quads.PNG" width="700px">

**IMPORTANT**: Other than RTM[19:16](GTY 131), every GT Quad else is in reverse order for PCIe connection (For instance, [3:0]=>[0:3]).
* Expansion Connectors
1. FMC-HPC (Partial Population) connector x2(8 GTH/GTY Transceiver, 50 single-ended or 25 differential (17 LA & 8 HB) user defined signals), Vadj can be programmed to support 0.9V~1.8V.
2. Control & I/O
3. 8x DIP Switches
4. Fan Header
5. LEMO input x2
6. USB-to-UART bridge with type-c USB connector for MMC debugging
* Power management with PMBus voltage monitoring through TI power controllers 
and GUI
* Single 10-bit 0.2 MSPS ADC system monitor (SYSMON) analog-to-digital front end
### uRTM
* Kintex 7 XC7K325T FPGA
* Memory
1. Up to 8G-Byte DDR3L SODIMM with 64-bit wide data bus
2. 1M-bit I2C Serial EEPROM for MMC
3. 256M-bite Quad SPI Flash for storing the FPGA ﬁrmware bitstreams
* Configuration
1. JTAG from AMC backplane
2. JTAG header provided for use with Xilinx download cables such as the Platform Cable USB II or Digilent usb cable
* Clock sources
1. AMC backplane clocks
2. FMC input/output clocks
3. LEMO input clock
4. Si5332 programmable clock generator
* 16 GTX transceivers
1. SAMTEC FireFly transceivers x3 ( 12 GTX transceivers)
2. RTM ports (4 GTX transceivers)

<img src="https://github.com/palzhj/u4FCP/blob/main/readme/figures/GTX_Quads.PNG"  width="200px">

* Expansion Connectors
1. FMC-HPC (Partial Population) connector x2(8 GTH/GTY Transceiver from/to AMC(u4FCP board), 80 single-ended or 40 differential (34 LA & 6 HB) user defined signals), Vadj can be programmed to support 0.9V~3.3V.
2. Control & I/O
3. 8x DIP Switches
4. Fan Header
5. LEMO input x2
* Power management with PMBus voltage monitoring through TI power controllers 
and GUI
* Dual 12-bit 1 MSPS ADC system monitor (SYSMON) analog-to-digital front end

## Board Specifications
### Dimensions
#### u4FCP
* Height: 180.6 mm
* Length: 148.5 mm
* Thickness 1.6 mm ±5%
#### uRTM
* Height: 182.5 mm
* Length: 148.5 mm
* Thickness 1.6 mm ±5%
### Environmental
#### Temperature
* Operating: 0°C to +45°C
* Storage: -25°C to +60°C
#### Humidity
10% to 90% non-condensing
#### Operating Voltage
+12 VDC

# Board Setup and Configuration

## Board Component Location
Figure below shows the board component locations. Each numbered component 
shown in the figure is keyed to Table x-x. Table x-x identifies the components, references 
the respective schematic page numbers, and links to a detailed functional description of the components and board features in the next section.

<img src="https://github.com/palzhj/u4FCP/blob/main/readme/figures/photo.png" width="700px">

**IMPORTANT**: Figure is for visual reference only and might not reflect the current revision of the board.

**CAUTION!** The u4FCP and uRTM board can be damaged by electrostatic discharge (ESD). Follow standard ESD prevention measures when handling the board.

Table

## Installing the u4FCP and uRTM Board in a MicroTCA crate

## Using the u4FCP and uRTM Board on desktop

# Board Component Descriptions

## Component Descriptions

### u4FCP
#### Kintex UltraScale+ XCKU11P Device

#### DDR4 Memory

#### Quad SPI Flash Memory

#### JTAG Interface

#### Clocking
Based on cross-point switches and programmable clock multipliers, the clock distribution circuit offers a large selection of input clock sources (e.g. the LEMO connectors in the front/rear panel, the AMC clocks, the FMC clocks, or onboard oscillators). This makes the u4FCP give users the possibility of implementing various high speed serial data protocols for custom applications.

#### GTY/GTH Tansceives

#### User GPIO

#### User LEDs

#### FMC Interface

#### Power System
In bench-top prototyping, a 12V adapter is used as input power, and a switch helps to bypass the AMC initialization in MMC and 3.3V Management Power. 

### uRTM
#### Kintex 7 XC7K325T Device

#### DDR3L Memory

#### Quad SPI Flash Memory

#### JTAG Interface

#### Clocking
Based on cross-point switches and programmable clock multipliers, the clock distribution circuit offers a large selection of input clock sources (e.g. the LEMO connectors in the front/rear panel, the AMC clocks, the FMC clocks, or onboard oscillators). This makes the uRTM give users the possibility of implementing various high speed serial data protocols for custom applications.

#### GTX Tansceives

#### User GPIO

#### User LEDs

#### FMC Interface

#### Power System
In bench-top prototyping, a 12V adapter is used as input power, and a switch helps to bypass the AMC initialization in MMC and 3.3V Management Power. 

