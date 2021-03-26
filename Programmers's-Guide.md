## Computer specification

**Fortuna-1** is a computer in a level similar to Commodore 64 or MSX. The specifications are:

* CPU: Z80 running at 6 Mhz
* Memory: 64 KBytes
* Storage: SD card
* Video: VGA

## Memory map

Fortuna-1 has the following memory map:

|Start  |End     |Description|
|-------|--------|-----------|
|`0x0`  |`0x1FF` |Bootloader (after boot can be reused as RAM)
|`0x200`|`0x2FF` |Device registers (see below)|
|`0x300`|`0xFFFF`|RAM - free for use|

The devices registers are:

|Register|Address|Size|Description|
|--------|-------|----|-----------|
|`SD_BLOCK`|`0x200` | 4  | SD Block to read/write |
|`SD_RAM`  |`0x204` | 2  | Address location for SD to read from / write to
|`SD_STATUS`|`0x205` | 1  | SD Card status |

Device numbers are used to execute IN/OUT instructions from Z80. The device list is:

|#  |Device|
|---|------|
| `0x1` | Terminal (keyboard/video) |
| `0x2` | SD Card |

## Startup

At startup, the computer will load 420 bytes from the SDCard (starting at position `0x5a`) and place them at position `0x0` of RAM.

The boot location follows the FAT32 convention.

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

## SD card status

The status of the last SD Card operation can be read from register `SD_STATUS` (`0x1B5`). The bitmap is:

|Bit|Description|
|---|-----------|
|`0`| Last operation successful = `1`, failed = `0`|
|`1`| Last operation was initialization|
|`2`| Last operation was read|
|`3`| Last operation was write|
|`4`| Boot sector present on card|

## SD card I/O

The SD card is accessed always one 512-byte block each time. The block is copied directly to the RAM by the address indicated by the user.

To read or write a block on the SD card, the following procedure must be followed:

1. Load `SD_BLOCK` with the SDCard (4 bytes) block number.
2. Load `SD_RAM` with the RAM destination/origin of the data to be copied.
3. Execute an I/O output on port `SD_CARD` (`0x2`), passing `SD_READ` (`0`) to read data and `SD_WRITE` (`1`) to write.
4. Check `SD_STATUS` to verify if the operation was successful.   

Example reading data from SD block `0xAE0012` to memory location `0xABCD`. We'll use address location `0xF000` to store the parameters.
 
```Assembly
    include fortuna1.z80      ; contains hardware definitions

    ld  bc, 0x12              ; set SD origin block
    ld  (SD_BLOCK_LOW), bc
    ld  bc, 0xAE
    ld  (SD_BLOCK_HIGH), bc
    
    ld  bc, 0xABCD            ; set ram destination
    ld  (SD_RAM), bc
    
    out (SD_CARD), SD_READ    ; execute the read
```

Writing to the SD card is similar, just use `SD_WRITE` instead of `SD_READ`.