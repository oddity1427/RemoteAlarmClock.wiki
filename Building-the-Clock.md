## Wiring

### Buttons

One of the capacitors needs to be hooked up across the gap that the switch closes. On the "High" side, simply connect to 3.3V. On the low side, connect to the appropriate arduino input pin as well as to ground through a 10k resistor. Button 1 should connect to arduino digital pin 5, button 2 to digital pin 3, and button 3 to digital pin 4.

### Accelerometer

Connect the marked vcc and ground pins to 5v, and ground, respectively. The SDA and SCL pins should be wired to theit corresponding spot on the 5v side of the logic converter. Interrupt 1 pin should be connected through the level converter to digital pin 2 of the arduino.

### RTC module

Much like the other module, connect vcc and ground to 5v and ground. Connect the SDA and SCL pins to the corresponding spots on the high side of the logiv converter, along with the ones with the Accelerometer.

### shift registers and Display

Each shift register should have pins 8 and 13 connected to ground, as well as pins pins 10 and 16 connected to 3.3V. One of the capacitors should go between pins 12 and 13 of each shift register. Each of the shift registers pin 11 should be connected to the arduinos pin 9. All of the shift registers pin 12 should be connected to the arduinos pin 8. These are the common latch and clock lines for all of the registers. Pin 14 of the register that you are using for the first digit should be connected to pin 13 of the arduino. Pin 9 of the first digit register should be connected to pin 14 of the second register, and pin 9 of the second register connected to pin 14 of the third register. For each shift register, pin 15 controls should control segment 1 of the corresponding digit, and pins 1-7 should correspond to segment 2-8. Refer to the pinout text file for the breakdown of the pinout of the display if you are using one like mine, or hook up as designated for other seven segment displays.
### Arduino