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

This is the brains of the operation, and connects all of the various other devices. It would honestly be easier to use a 5v model for performance, but also so you do not have to deal with interfacing 5V and 3.3V devices, but that is what I had on hand, so I worked around that limitation. Basically any microcontroller could be used for this project, however, as there are not huge pin or performance requirements. The only things that are necessary is to have at least 9 pins, pwm, and I2C output.

### Adafruit MMA8451 Breakout Board

This accelerometer board is integrated via i2c, and outputs 14bit acceleration data in 3 axes. It was fairly straightforward to use, just beware that depending on your implementation of the clock itself, you may have to write code to take out the gravity component of acceleration so that it is not constantly being triggered.

### SparkFun BOB-12708 Real Time Clock Module 

The core of this project is a clock so you need an accurate clock to keep the time. While theoretically you could use the arduino and do some programming gymnastics to have it handle the time as well as the state machine, that is not the direction that I wanted to go with this project. Instead this module has an i2c interface that worked well, and it outputs a lot of time and date data that you can parse and use as necessary. One issue that I had was setting the AM/PM bit within the module while in 12 hour mode, but that wasn't too big a deal to deal with.

### 3 Digit LED Seven Segment Display Module (Or Equivalent)

Part of the fun of this project was getting to work with the seven segment display. I have had a no name brandless 3-digit display sitting around forever, that I wanted to use just to use it for something. Because there were no pinouts or information availible online, I had to figure out what the inputs and outputs of my chip were. The results are in the pinout text document in the code section. Any generic seven segment displays should work though, and more would provide more flexibility in the final design.

### SparkFun 3.3V - 5V logic level converter (Or Equivalent)

The Sensors and Modules that I used for this project are all 5V logic level chips. Because of this, to communicate via i2c, you cannot simply plug the two together. Instead you must run the connection through a logic level converter. I did not actually use the sparkfun variant, but rather a cheaper clone with the same design and pinout. As long as it correctly converts the signals though, your chip should work.

### SparkFun 3.3V FTDI Programmer

The arduino pro mini cannot be programmed by a typical usb, so you need something to go between the usb of your computer and the ftdi pins of the arduino. To do this you need an ftdi programmer chip. If you are using the 3.3V arduino as I am, take care that your programmer is a 3.3V version. I was able to convert my 5V programmer to 3.3V by cutting a trace on the board and soldering a different pad into the input. If that is useful to you, google is your friend, though it is not a difficult procedure.

### 3.3V/5V power supply

I am using a Toaster usb power supply to power the project. Any power supply that can produce 3.3V and 5V should work, as you need both to power your sensors as well as your arduino. Be careful to not mix up the different pins and fry any of your strictly 3.3V components.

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