## Communication between PC debugger and Controller (via Serial)

Communication between PC debugger and controller happens via USB, where a FTDI
board translates the message to the microcontroller serial port (RX/TX).

The protocol used on is based on [protobuf](https://developers.google.com/protocol-buffers). The library [nanopb](https://jpa.kapsi.fi/nanopb/) is used to encode/decode messages on the microcontroller side.

The communication is always started by the PC debugger, which sends a **Request** message and receives a **Reply** message from the microcontroller.

The **Request** message has the following format:

|Data|Size|
|-|-|
|Follows protobuf request (`0xf0`)|1 byte|
|Message size|2 bytes|
|[Protobuf encoded Request](https://github.com/andrenho/fortuna-1/blob/master/common/messages.proto)|variable|
|[Checksum](https://en.wikipedia.org/wiki/Fletcher%27s_checksum)|2 bytes|
|Request over (`0xfd`)|1 byte|

The **Reply** message has the following format:

|Data|Size|
|-|-|
|Follows protobuf reply (`0xf1`) or [error](https://github.com/andrenho/fortuna-1/blob/master/common/protocol.h)|1 byte|
|Message size|2 bytes|
|[Protobuf encoded Response](https://github.com/andrenho/fortuna-1/blob/master/common/messages.proto)|variable|
|[Checksum](https://en.wikipedia.org/wiki/Fletcher%27s_checksum)|2 bytes|
|Reply over (`0xfe`)|1 byte|

If the character `0xf2` is sent as reply instead of `0xf1`, a null-terminated string read from the controller and print on the console by the debugger. This is meant to print debugging information from the controller. Immediately after the end-of-string null byte is received, the debugger continues waiting for the `0xf1` byte representing the expected reply. Multiple debug messages can be print in one single message exchange.

The same serial interface can be used to interact manually with the controller via a terminal. If instead of the byte `0xf0` the controller receives any starting byte which is a valid character, it will interact with the user via the terminal until the end of the command.

## Communication between Controlller and DMA (via SPI)

Communication between Controller and DMA happens through SPI, using `DMA_CS` as active line.

The commands are the following:

|Request|Response|
|-|-|
|`0x1`: acknowledgement|String "`Hello\0`" (6 bytes)|
|`0x2`: read memory byte, address (2 bytes)|byte read (1 byte)|
|`0x3`: write memory byte, address (2 bytes), 1 byte to write|the byte written (1 byte)|
|`0x4`: read memory block, address (2 bytes), size (2 bytes)|all bytes..., checksum (2 bytes)|
|`0x5`: write memory block, address (2 bytes), size (2 bytes), all bytes...|checksum (2 bytes)|
|`0x6`: read from data bus|byte read(1 byte)|
|`0x7`: write to data bus, 1 byte to write|same byte (1 byte)|

An invalid command will respond with `0xFE`.

## Communication between Controller and I/O board (via SPI)

Not created yet.

## Test protocol

1. Test DMA IC
   1. Connect FTDI card to controller DMA serial output
   2. Uncomment [this line](https://github.com/andrenho/fortuna-1/blob/d728169923921294a5d35f975b2d0bf4be9fc469/firmware/dma/Makefile#L10) on DMA `Makefile`
   3. `make clean upload`
   4. Restart the DMA with the terminal connected to the serial. A list of test should appear on the terminal.

2. Test Controller IC
   1. Connect the USB cable to the serial port of the controller.
   2. Connect to it using the terminal
   3. Press 'T' - it should run a list of tests
      1. If the controller responds with "Syntax error", recompile and reupload the controller firmware setting `-DENABLE_TESTS` in the compiler flags.
