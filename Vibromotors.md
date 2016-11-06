Now that we can flash an LED we can use the same technique to turn on and off the Vibromotors. The vibromotors are attached to pins 5 and 15 of the microcontroller. The ESP8266_Motor_OnOff code, shown below, first initialises the pins as outputs and then sets the pins high to turn the motors on. You will note that this is all done inside the **setup()** function so once turned on the motors will run until you turn of the power. You can also see the that Blink LED code has been left in the **loop()** function which will case the LED to blink forever.

It is always good practice to give the pins names at the top of your code rather than simply using the pin numbers, as if we need to change the physical pinout at a later date we only need to change the definition. To do this we use the **#define** directive e.g.  
``` cpp
#define REDLED 16
```
