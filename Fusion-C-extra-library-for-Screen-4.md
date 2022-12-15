# Introduction
The Fusion-C library already contains a lot of interesting functions for all of the bitmap modes. There are not a lot functions present in order to work with tile modes (Graphics Screen 3 for MSX-2), so I made some own developed functions in order to help people using tile graphics in a easy way. I introduced the concept of "pages" to address the whole 128KB VRAM, and the concept of "blocks" in order to work on the upper, middle and lower screen parts.

Please be aware that this is early stage, and a lot of testing is still needed!
Thanks.

# Tile functions
The following tile functions are available with their source code (see lower on this page):

## Prototypes

### void SC4SetDisplayPage (unsigned char page);

Sets the display page. Comparable to Basic instruction set page x,y (the x part).

`page `must be between 0 and 7 (8 pages of 16KB are available).

### void SC4SetActivePage (unsigned char page);

Sets the active or working page. All other tile functions will use the active page. Comparable to Basic instruction set page x,y (the y part).

`page `must be between 0 and 7 (8 pages of 16KB are available).

### void SC4Vpoke (unsigned int address, unsigned char value);

Put a value in Video RAM, using the address from 0x0000 to 0x3FFF, and takes into account the active page.

`address`: vram address between 0x0000 and 0x3FFF (16KB).

`value`: a 8-bit value.

### unsigned char SC4Vpeek (unsigned int address);

Reads a value from Video RAM.

`address`: vram address between 0x0000 and 0x3FFF (16KB).

_return value_: a 8-bit value.

### void SC4SetTilePattern (unsigned char block, unsigned char tilenumber, char *p_pattern);

Sets a 8x8 bit tile pattern. The block concept divides the screen in three parts (upper, middle and lower).

`block`: between 0 and 2 (0=upper part, 1=middle part, 2=lower part).

`tilenumber`: between 0 and 255, the actual tile number.

`*p_pattern`: an array containing the 8 8-bit pattern values (same concept as sprite patterns).

### void SC4SetTileColor (unsigned char block, unsigned char tilenumber, char *p_color);

Sets a tile color. The pattern for the color is 0xAB where A is the background color and B the foreground color.

`block`: between 0 and 2 (0=upper part, 1=middle part, 2=lower part).

`tilenumber`: between 0 and 255, the actual tile number.

`*p_color`: an arrar containing the 8 8-bit color values of the tile.

### void SC4PutTile (unsigned char block, unsigned char tilenumber, unsigned char x, unsigned char y);

Puts a tile on the screen at a specific location.

`block`: between 0 and 2 (0=upper part, 1=middle part, 2=lower part).

`tilenumber`: between 0 and 255, the actual tile number.

`x`: x location is between 0 and 31.

`y`: y location is between 0 and 7.

### void SC4CopyRamToVram (char *RamAddress, unsigned int VramAddress, unsigned char count);

Fast loop Ram to Vram copy instruction.

`*RamAddress`: the source address of the buffer (array) in memory.

`VramAddress`: the destination VRAM address (between 0x0000 and 0x3FFF). If you need higher regions, please use the SC4SetActivePage function.

`count`: the number of bytes to copy, maximum is 255.

### void SC4CopyVramToRam (unsigned int VramAddress, char *RamAddress, unsigned char count);

Fast loop Vram to Ram copy instruction.

`VramAddress`: the source VRAM address (between 0x0000 and 0x3FFF). If you need higher regions, please use the SC4SetActivePage function.

`*RamAddress`: the destination address of the buffer (array) in memory.

`count`: the number of bytes to copy, maximum is 255.

## Source code