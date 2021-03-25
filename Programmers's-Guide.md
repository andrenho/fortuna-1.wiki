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

## Terminal output (video text out)

Printing text to screen is accomplished by writing the byte to be written to I/O port `0x1`. For example, the following code prints the character 'H' in the screen.

```Assembly
include fortuna1.z80     ; contains hardware definitions

ld  a, 'H'
out (TERMINAL), a        ; TERMINAL = 0x1
```

The screen is treated as a terminal - the character is printed in the current cursor location, and the cursor is then moved forward.

## Terminal input (keyboard)

If the interrupts are activated, any keypresses will fire an interrupt and place the Z80 on the address `0x8` - this is the position where the keyboard handling routine should be written.

The last key pressed can be read from the terminal management unit by reading from the I/O port `0x1`.

This is an example code that intercepts a keyboard interrupt and places the last pressed key in the register `A`.

```Assembly
    include fortuna1.z80     ; contains hardware definitions

    ;
    ; INITIALIZATION
    ;
    im  0                    ; activate interrupts
    ei
    jp  skip_interrupt_routine

    ;
    ; KEYBOARD HANDLING ROUTINE
    ;
    org INTERRUPT_ROUTINE    ; interrupt routine in 0x8
    di                       ; disable interrupts
    in  a, (TERMINAL)        ; place last pressed key in `A`
    ; do something with the key that was loaded...
    ei                       ; re-enable interrupts
    reti

    ; 
    ; REGULAR CODE
    ; 
skip_interrupt_routine:
    ; rest of the code...
```

## SD card I/O

The SD card is accessed always one 512-byte block each time. The block is copied directly to the RAM by the address indicated by the user.

To read or write a block on the SD card, the following procedure must be followed:

1. Place in a contiguous RAM location `X` the block number of the SDCard (4 bytes) followed by the RAM destination/origin of the data to be copied.
2. Execute an I/O output on port `SD_READ_HIGH`/`SD_WRITE_HIGH` passing the high byte of the address location `X`.
3. Execute an I/O output on port `SD_READ_LOW`/`SD_WRITE_LOW` passing the low byte of the address location `X`. The read/write will happen at this moment.

Example reading data from SD block `0xAE0012` to memory location `0xABCD`. We'll use address location `0xF000` to store the parameters.
 
```Assembly
    include fortuna1.z80      ; contains hardware definitions

    ld  bc, 0x0012            ; SD block (0xAE0012)
    ld  (0xf000), bc
    ld  bc, 0x00ae
    ld  (0xf002), bc

    ld  bc, 0xabcd            ; RAM destination (0xABCD)
    ld  (0xf004), bc

    ld  a, 0xf0               ; read from disk 
    out (SD_READ_HIGH), a 
    ld  a, 0x0
    out (SD_READ_LOW), a
```

Writing to the SD card is similar, just use `SD_WRITE` instead of `SD_READ`.