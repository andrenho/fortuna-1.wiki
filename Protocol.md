## System architecture

![System architecture](https://raw.githubusercontent.com/andrenho/fortuna-1/master/doc/architecture.png)

A debugger can be connected to the **fortuna-1** computer via a USB cable.

The debugger on the PC side is made of the following modules:

* **debugger**: a GUI application that shows everything that is happening inside **fortuna-1**
* **libfortuna1**: the library that manages the communication between the GUI and the computer. It also contains an emulator that allows the GUI to be used without the real hardware
* **libf1comm**: library responsible for serializing/deserializing messages between the PC and the controller.

The hardware contains the following modules:

* **FTDI**: a ready-made board that translates from USB to UART
* **Controller**: a microcontroller that controls the Z80, serves as a bridge between the Z80 and the other I/O peripherals, and allow for debugging via the external debugger
* **DMA**: a microcontroller that provides communication with the RAM
* **Terminal Card**: a still unfinished card that provides output via VGA and allows a physical USB keyboard to be connected.

## Communication between PC debugger and Controller (via Serial)

Communication between PC debugger and controller happens via USB, where a FTDI
board translates the message to the microcontroller serial port (RX/TX).

The communication is always started by the PC debugger, which sends a **Request** message and receives a **Reply** message from the microcontroller.

The messages have the following format:

![Controller protocol](./images/protocol_ctrl.jpg)

A list of message types and other definitions can be found at [libf1comm/defines.hh](https://github.com/andrenho/fortuna-1/blob/master/common/libf1comm/defines.hh).

When the CPU is in a state of **debug running**, it will still accept commands. Events need to be checked periodically to verify if a character was printed on the screen, if a breakpoint was reached, or if the user stopped the execution.

![Running diagram](./diagrams/run.png)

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
