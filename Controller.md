The controller:
* loads the bootsector from the SD card into the RAM during initialization;
* provides I/O functionality, firing interrupts and providing I/O registers;
* controls the Z80 clock;
* provides debugging functionality for the debugger that is running on the PC.

### Schematic

![Schematic](./images/Controller.png)