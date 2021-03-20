## Computer specification

**Fortuna-1** is a computer in a level similar to Commodore 64 or MSX. The specifications are:

* CPU: Z80 running at 6 Mhz
* Memory: 64 bytes
* Storage: SD card
* Video: VGA

## Startup

At startup, the computer will load the first 512 bytes of the SDCard and place them at position `0x0` of RAM.

## Terminal I/O

Printing text to screen is accomplished by writing the byte to be written to I/O port `0x1`. For example, the following code prints the character 'H' in the screen.

```Assembly
include fortuna1.z80   ; contains hardware definitions

ld  a, 'H'
out (TERMINAL), a        ; TERMINAL = 0x1
```

The screen is treated as a terminal - the character is printed in the current cursor location, and the cursor is then moved forward.

## SD card I/O

To be written.