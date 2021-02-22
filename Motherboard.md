This board simply connect the pins in all boards, and also connects user controls (reset button, debug switch, etc).

### Schematic
![Schematic](./images/Motherboard.png)

### Board
![Photo](./images/motherboard.jpg)

### Pinout
| #| Pin | Description | Direction |
|--|-----|-------------|-----------|
| 1| `A0`  | Address line | `Controler <-> Computer`
| 2| `A1`  ||
| 3| `A2`  ||
| 4| `A3`  ||
| 5| `A4`  ||
| 6| `A5`  ||
| 7| `A6`  ||
| 8| `A7`  ||
| 9| `A8`  ||
|10| `A9`  ||
|11| `A10` ||
|12| `A11` ||
|13| `A12` ||
|14| `A13` ||
|15| `A14` ||
|16| `A15` ||
|17| `M1`  | Z80: indicate operation complete | `Computer -> Controller`
|18| `NC`  | Not used yet
|19| `D7`  | Data line | `Computer <-> Controller`
|20| `D6` |
|21| `D5` |
|22| `D4` |
|23| `D3` |
|24| `D2` |
|25| `D1` |
|26| `D0` |
|27| `ZRST` | Z80: reset line | `Controller -> Computer`
|28| `SDCS` | SD card chip select | `Controller -> SD card`
|29| `BUSACK` | Z80: bus acknowledge | `Computer -> Controller`
|30| `BUSREQ` | Z80: bus request | `Controller -> Computer`
|31| `NMI` | Z80: non-maskable interrupt | `Controller -> Computer`
|32| `INT` | Z80: interrupt | `Controller -> Computer`
|33| `AVCS` | Audio/video chip select | `Controller -> I/O board`
|34| `HALT` | Z80: halt state | `Computer -> Controller`
|35| `WE` | Memory write | `Computer <-> Controller`
|36| `RD` | Memory read | `Computer <-> Controller`
|37| `MREQ` | Memory request | `Computer <-> Controller`
|38| `DBG` | Select between debug and run mode | `User -> Controller`
|39| `MOSI` | SPI MOSI line | `Controller -> Everyone`
|40| `MISO` | SPI MISO line | `Everyone -> Controller`
|41| `SCK`  | SPI clock line | `Controller -> Everyone`
|42| `RX` | Serial receive line | `PC -> Controller`
|43| `TX` | Serial transmit line | `Controller -> PC`
|44| `IORQ` | Z80: I/O request | `Computer -> Controller`
|45| `RESET` | Controller reset | `User/PC -> Controller`
|46| `ZCLK` | Z80: clock | `Controller -> Computer`
|47| `VCC` | 5V+ line
|48| `GND` | Ground line
