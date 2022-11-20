# VRAM usage

## MSX and MSX-2 VRAM

The MSX-1 standard has a TMS VDP with 16KB on board.
MSX-2 added some Video RAM with the v9938 chip in order to have a total of 128KB available.

## Programming the VRAM

The VRAM is used for all graphical presentations, and thus output to a monitor. In short, there are 3 types of modes available:
* the **TEXT** modes, used for showing character patterns on the screen
* the **TILE** modes, used for showing tiles and sprites on the screen in multi-color
* the **BITMAP** modes, used for showing pixels in different colors on the screen

Dependent of the size of the corresponding mode, multiple "pages" are available to work in. In MSX-BASIC there is a SET PAGE command available for modes SCREEN 5 and higher, but not for the lower modes. The VDP register#2 bit 5 that handles this paging has another purpose in the lower screen modes.

Also, for modes SCREEN 5 and higher, there are specialized VDP commands for copying VRAM, Hardware scrolling, Sprite handling, etc...
_You can find all this in detail in the MSX2 Technical Handbook_

## SCREEN 2 and SCREEN 4 tile mode programming

These two modes are almost the same, SCREEN 2 is for MSX-1 with mode-1 sprites, and SCREEN 4 is for MSX-2 with mode-2 sprites. These modes are really great for tile-based programs or games.

The only inconvenient thing is that the page and copy concepts do not exist on an abstracted layer (BIOS routines, MSX-BASIC, ...). Both screen modes use the following addressing scheme:
* `0x0000 - 0x17FF` for the tile patterns
* `0x1800 - 0x1AFF` for the tile name table (the tiles on the visual screen)
* `0x1C00 - 0x1DFF` for the sprite color table
* `0x1E00 - 0x1E7F` for the sprite attibute table
* `0x1E80 - 0x1E9F` for the screen color palette
* `0x2000 - 0x37FF` for the tile color table
* `0x3800 - 0x3FFF` for the sprite patterns

so, occupying only 16KB of the available VRAM memory. Since there are no other VDP commands by default available, the rest is considered as "free".

### How to use the full VRAM potential in SCREEN 4 tile mode

Since the VPOKE and VPEEK instructions are limited to a 16-bit address, you can only address by default 64KB of the 128KB available VRAM.

The only way to use all VRAM is to use real CPU related instructions. Hereunder you can see what methodology should be followed to address all the available VRAM:
* set `VDP register#14` with the address-part three: bits A14 (LSB) to A16 (17-bit to go to 0x10000 until 0x1FFFF)
* `OUT#99` with address-part one: bits A0 until A7
* `OUT#99` with address-part two: bits A8 until A13, bit 6= 0(read) or 1(write), bit 7=0

Then one can read or write data using this instruction:
* `OUT#98` with the data to write, or `INP#98` for reading the data

### Fusion-C tile library

I will make a specific C-library for GRAPHIC MODE 3 in order to have user-friendly functions to address the BIOS and VDP shortcomings in the upcoming weeks or months.