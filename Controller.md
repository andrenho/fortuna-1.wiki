The controller:
* loads the bootsector from the SD card into the RAM during initialization;
* provides I/O functionality, firing interrupts and providing I/O registers;
* controls the Z80 clock;
* provides debugging functionality for the debugger that is running on the PC.

At has:
* An ATMEGA328p the contains all controller logic;
* An ATMEGA16 that works as a DMA IC. The microcontrollers communicate via SPI.

See [Protocol](https://github.com/andrenho/fortuna-1/wiki/Protocol) for the communcation protocol between the Controller and the PC.

### Schematic

![Schematic](./images/Controller.png)