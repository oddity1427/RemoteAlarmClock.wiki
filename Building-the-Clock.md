##Wiring

### Buttons

One of the capacitors needs to be hooked up across the gap that the switch closes. On the "High" side, simply connect to 3.3V. On the low side, connect to the appropriate arduino input pin as well as to ground through a 10k resistor. Button 1 should connect to arduino digital pin 5, button 2 to digital pin 3, and button 3 to digital pin 4.

### Accelerometer

Connect the marked vcc and ground pins to 5v, and ground, respectively. The SDA and SCL pins should be wired to theit corresponding spot on the 5v side of the logic converter. Interrupt 1 pin should be connected through the level converter to digital pin 2 of the arduino.

### RTC module

Much like the other module, connect vcc and ground to 5v and ground. Connect the SDA and SCL pins to 

### shift registers and Display
### Arduino