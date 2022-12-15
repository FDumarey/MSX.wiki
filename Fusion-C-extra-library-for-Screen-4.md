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

```
void SC4SetDisplayPage(unsigned char page)
{
  unsigned char bit16;
  unsigned int PatternAddress;
  unsigned int ColorAddress;
  unsigned int NameAddress;
  unsigned char Register4;
  unsigned char Register3;
  unsigned char Register10;
  unsigned char Register2;
  
  if (page>7) return; //invalid page number

  bit16 = (page>3) ? 1 : 0; //are we above 64KB - 16bits?
  page %= 4; //make 16-bit adress
  PatternAddress = SC4BasePatternAddress + page * 0x4000; //calculate new adresses
  ColorAddress = SC4BaseColorAddress + page * 0x4000;
  NameAddress = SC4BaseNameAddress + page * 0x4000;
  Register4 = ((unsigned char)(PatternAddress >> 11)) & 0x1C | 0x03 | (bit16 << 5); //calculate VDP register values for base adresses
  Register3 = ((unsigned char)(ColorAddress >> 6)) & 0x80 | 0x7F;
  Register10 = ((unsigned char)(ColorAddress >> 14)) & 0x03 | (bit16 << 2);
  Register2 = ((unsigned char)(NameAddress >> 10)) & 0x3F | (bit16 << 6);

  DisableInterrupt();
  VDPwriteNi(4,Register4); //set VDP registers in order to realign base adresses
  VDPwriteNi(3,Register3);
  VDPwriteNi(10,Register10);
  VDPwriteNi(2,Register2);
  EnableInterrupt();
}
```

```
void SC4SetActivePage(unsigned char page)
{
  if (page>7) return; //invalid page number
  SC4Page = page;
}
```

```
void SC4Vpoke(unsigned int address, unsigned char value)
{
  unsigned char bit16;
  unsigned char page;
  unsigned int Address;
  
  bit16 = (SC4Page>3) ? 1 : 0; //are we above 64KB - 16bits?
  page = SC4Page % 4; //make 16-bit adress
  Address = address + page * 0x4000; //calculate new adresses
  
  DisableInterrupt();
  VDPwriteNi(14,(unsigned char)(Address >> 14) & 0x07 | (bit16 << 2));
  OutPort(0x99,(unsigned char)(Address));
  OutPort(0x99,(unsigned char)(Address >> 8) & 0x3F | 0x40);
  OutPort(0x98,value);
  EnableInterrupt();
}
```

```
unsigned char SC4Vpeek(unsigned int address)
{
  unsigned char bit16;
  unsigned char page;
  unsigned int Address;
  
  bit16 = (SC4Page>3) ? 1 : 0; //are we above 64KB - 16bits?
  page = SC4Page % 4; //make 16-bit adress
  Address = address + page * 0x4000; //calculate new adresses
  
  DisableInterrupt();
  VDPwriteNi(14,(unsigned char)(Address >> 14) & 0x07 | (bit16 << 2));
  OutPort(0x99,(unsigned char)(Address));
  OutPort(0x99,(unsigned char)(Address >> 8) & 0x3F);
  EnableInterrupt();
  return InPort(0x98);
}
```

```
void SC4SetTilePattern(unsigned char block, unsigned char tilenumber, char *p_pattern)
{
  unsigned int Address;
  
  if (block>3) return; //illegal block number

  Address = SC4BasePatternAddress + block * 256 + tilenumber * 8;
  SC4Vpoke(Address, p_pattern[0]);
  OutPorts(0x98, ++p_pattern, 7);
}
```

```
void SC4SetTileColor(unsigned char block, unsigned char tilenumber, char *p_color)
{
  unsigned int Address;
  
  if (block>3) return; //illegal block number

  Address = SC4BaseColorAddress + block * 256 + tilenumber * 8;
  SC4Vpoke(Address, p_color[0]);
  OutPorts(0x98, ++p_color, 7);
}
```

```
void SC4PutTile(unsigned char block, unsigned char tilenumber, unsigned char x, unsigned char y)
{
  unsigned int Address;

  if (block>3 || x>31 || y>7) return; //illegal parameter

  Address = SC4BaseNameAddress + block * 256 + y * 32 + x;
  SC4Vpoke(Address, tilenumber);
}
```

```
void SC4CopyRamToVram(char *RamAddress, unsigned int VramAddress, unsigned char count)
{
  if (VramAddress > 0x3FFF || count <2) return; //illegal address (>16KB)

  SC4Vpoke(VramAddress, RamAddress[0]);
  OutPorts(0x98, ++RamAddress, count-1);
}
```

```
void SC4CopyVramToRam(unsigned int VramAddress, char *RamAddress, unsigned char count)
{
  if (VramAddress > 0x3FFF || count <2) return; //illegal address (>16KB)

  RamAddress[0] = SC4Vpeek(VramAddress);

  //make inports function
  __asm
  ld iy,#2
  add iy,sp ;bypass the return address of the function call
  ld c,#0x98 ;set in port to port 0x98
  ld l,2(iy) ;bypass vramaddress, get ramaddress lsb
  ld h,3(iy) ;get ramaddress msb
  inc hl ;increase ramaddress by one since vpeek done
  ld b,4(iy) ;get count
  dec b ;decrease count by one since vpeek done
  di ;dissable interrupt
  inir ;in instruction increase and repeat
  ei ;enable interrupt
  __endasm;
}
```
