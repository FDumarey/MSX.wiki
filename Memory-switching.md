# How to handle the 64KB memory limit on MSX

## Pages

The MSX memory is divided in four pages:
- Page 0 from &h0000 to &h3FFF
- Page 1 from &h4000 to &h7FFF
- Page 2 from &h8000 to &hBFFF
- Page 3 from &hC000 to &hFFFF

## Slots

The MSX has 4 slots. Those slots can be (example):
- Slot 0: ROM-BIOS
- Slot 1: Cartridge A
- Slot 2: RAM
- Slot 3: Cartridge B

You can map a specific slot to a Page using this instruction:
`OUT &HA8,&b33221100`

where xx = the slot coupled to the page 3,2,1,0

You can read the slot configuration using `INP &HA8`

## Inter-slot calls

The MSX-BIOS has routines designed to perform calls to routines in another slot. The most common are:
- BIOS is called from MSX-DOS
- BIOS is called from SUB-ROM in MSX-BASIC v2.0 and higher
- BIOS is called from a cartridge

Some inter-slot call examples are:
`RDSLT (&H000C)`
`WRSLT (&H0014)`
`CALSLT (&H001C)`
`ENASLT (&H0024)`

## Cartridge ROM header

The ROM cartridge header is as follows (offset addresses):
- +0000 ID: is &h41,&h42, thus "AB"
- +0002 INIT: the initial address of the routine to be executed
- +0004 STATEMENT: MSX-BASIC CALL extensions routine
- +0006 DEVICE: address for the device expansion routine (eg. CAS:, LPT1:, ...)
- +0008 TEXT: pointer to the program in MSX-BASIC
- +000A Reserved

## Sub-slots

From the MSX-2 on, there is the concept of sub-slots, meaning the slots itself have maximum 4 sub-slots. An example for a MSX-2+ machine is:
- slot 0.0: Main ROM
- slot 1.0: MSX-DOS v2
- slot 1.1: Cartridge A
- slot 1.2: Sub-ROM and FM
- slot 1.3: Reserved
- slot 2.0: 256KB memory-mapper
- slot 3.0: Cartridge B

You can change the sub-slot configuration by using address &HFFFF:
`POKE &HFFFF,&b33221100`

where xx = the sub-slot coupled to the page 3,2,1,0

## Memory-mapper

Even the concept of sub-slots is not always enough to address memory needs, so there is also a possibility from MSX-2 on to use the so called memory-mapping. This means that when a page is configured for a certain slot and subslot-configuration, one can swap the banks.

You can swap maximum 256 (&hFF) banks of 16KB (the page size), so arriving at maximum 4MB per memory-mapper.

The bank switching is done as follows:
- `OUT &HFC` to indicate the bank number for page 0
- `OUT &HFD` to indicate the bank number for page 1
- `OUT &HFE` to indicate the bank number for page 2
- `OUT &HFF` to indicate the bank number for page 3

To find a memory-mapper size, you can enter: `PRINT 256-INP(&HFF)`

