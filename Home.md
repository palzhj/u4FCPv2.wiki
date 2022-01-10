# u4FCP - MicroTCA.4 fast control and proccess board

# Overview

To provide the generic clock, trigger and control function and fulfill the data transmission performance requirement in high energy physics (HEP) experiments, an u4FCP and uRTM were developed based on the Advanced Mezzanine Card (AMC) and the Micro Rear Transition Module speciﬁcation. Built around the Xilinx Kintex UltraScale Plus FPGA, the u4FCP provides users with a platform with data memory, reference clock and trigger connections that are required in general experiments. In addition, u4FCP and uRTM have access to four on-board  VITA-57.1 FPGA Mezzanine Card (FMC) sockets with a large array of conﬁgurable I/O and high-speed links up to 28 Gbps.

# Block Diagram

A block diagram of the u4FCP and uRTM is shown below.
![Block Diagram](https://github.com/palzhj/u4FCP/blob/main/readme/figures/block_diagram.PNG)

# Board Features

The u4FCP and uRTM features are listed in this section. Detailed information for 
each feature is provided in Component Descriptions in following sections.

## u4FCP

> Kintex UltraScale+ XCKU11P FPGA
> Memory
>> Two up to 16G-Byte DDR4 SODIMM with 72-bit wide data bus
>> 2K-bit I2C Serial EEPROM with EUI-48™ Identity, providing a unique node Ethernet MAC address for mass-production process
>> 1M-bit I2C Serial EEPROM for MMC
>> 32M-Byte Quad SPI Flash for storing the FPGA ﬁrmware bitstreams
> Configuration
>> JTAG from AMC backboard
>> JTAG header provided for use with Xilinx download cables such as the Platform Cable USB II or Digilent usb cable
> Expansion Connectors
>> FMC-HPC (Partial Population) connector x2(8 GTH/GTY Transceiver, 50 single-ended or 25 differential (17 LA & 8 HB) user defined signals), Vadj can be programmed to support 0.9V~1.8V.
>> Control & I/O
>> 8x DIP Switches
>> FAN Header
>> LEMO input x2

# Clocking

Based on cross-point switches and programmable clock multipliers, the clock distribution circuit offers a large selection of input clock sources (e.g. the LEMO connectors in the front/rear panel, the AMC clocks, the FMC clocks, or onboard oscillators). This makes the uFC give users the possibility of implementing various high speed serial data protocols for custom applications.

# Power
        

