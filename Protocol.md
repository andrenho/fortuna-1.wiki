## System architecture

![System architecture](https://raw.githubusercontent.com/andrenho/fortuna-1/master/doc/architecture.png)

## Communication between PC debugger and Controller (via Serial)

Communication between PC debugger and controller happens via USB, where a FTDI
board translates the message to the microcontroller serial port (RX/TX).

The communication is always started by the PC debugger, which sends a **Request** message and receives a **Reply** message from the microcontroller.

The messages have the following format:

![Controller protocol](./images/protocol_ctrl.jpg)

The same serial interface can be used to interact manually with the controller via a terminal. If the controller receives any starting byte which is a valid character (that is, `< 0x7f`), it will interact with the user via the terminal until the end of the command.

## Communication between Controlller and DMA (via SPI)

Communication between Controller and DMA happens through SPI, using `DMA_CS` as active line. The DMA uses the `DMA_RDY` line to signal to the controller that the operation is completed.

The protocol is the following:

![Controller protocol](./images/protocol_dma.jpg)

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
