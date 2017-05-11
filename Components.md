## Parts List

* Arduino Pro Mini (3.3V, 8MHz)
* Adafruit MMA8451 Breakout Board
* SparkFun BOB-12708 Real Time Clock Module 
* 3 Digit LED Seven Segment Display Module (Or Equivalent)
* SparkFun 3.3V - 5V logic level converter (Or Equivalent)
* SparkFun 3.3V FTDI Programmer
* 3.3V/5V power supply
* (3) TI SN74HC595N Shift Registers
* Piezoelectric buzzer
* (6) 100 nF ceramic capacitors
* (3) 220 Ohm Resistors
* (3) 10k Ohm Resistors
* (2) Full Size Breadboards
* (Lots) Wires

### Arduino Pro Mini (3.3V, 8MHz)
### Adafruit MMA8451 Breakout Board
### SparkFun BOB-12708 Real Time Clock Module 
### 3 Digit LED Seven Segment Display Module (Or Equivalent)
### SparkFun 3.3V - 5V logic level converter (Or Equivalent)
### SparkFun 3.3V FTDI Programmer
### 3.3V/5V power supply
### (3) TI SN74HC595N Shift Registers

The 3-digit display has 24 input pins to control, far more than the number of digital output pins of the arduino. By using these shift registers, we can control all 24 of those inputs using just 3 of the pins of the arduino. The latch functionality of the registers lets us not update the display until all of the values are in place, so there is no flickering or discontinuity in the display that we see.

### Piezoelectric buzzer

This is used as the audio output for the alarm part of the clock. Could be relplaced with any other speaker or noise maker, depending on what you want the alarm to be.

### (6) 100 nF ceramic capacitors

One of these is used to stabilize the latch pin on each of the Shift registers and one is used in the debounce circuitry for each of the switches.

### (3) 220 Ohm Resistors

One 220 Ohm resistor is used for each of the cathodes in the 3-digit display.

### (3) 10k Ohm Resistors

One 10k resistor is necessary as part of the debounce circuit for each of the switches.

### (2) Full Size Breadboards

There are a lot of components in this project that require being placed across the center of the breadboard to access all of the pins, and so at least two full sized breadboards are necessary to hold all of the pieces.