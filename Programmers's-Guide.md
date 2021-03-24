## Computer specification

**Fortuna-1** is a computer in a level similar to Commodore 64 or MSX. The specifications are:

* CPU: Z80 running at 6 Mhz
* Memory: 64 KBytes
* Storage: SD card
* Video: VGA

## Startup

At startup, the computer will load the first 512 bytes of the SDCard and place them at position `0x0` of RAM.

## Interrupts

Fortuna-1 uses the [Z80 interrupt mode 0](https://z80journal.wordpress.com/2015/04/15/z80-interrupts/). This means that any interrupts will be redirected to an interrupt handling routine, which the location is dependent on the device. Interrupts can be activated with the following code:

```Assembly
im 0
ei
```

## Terminal output

Printing text to screen is accomplished by writing the byte to be written to I/O port `0x1`. For example, the following code prints the character 'H' in the screen.

```Assembly
include fortuna1.z80   ; contains hardware definitions

ld  a, 'H'
out (TERMINAL), a        ; TERMINAL = 0x1
```

The screen is treated as a terminal - the character is printed in the current cursor location, and the cursor is then moved forward.

## SD card I/O

To be written.