Here we are going to see how we program the BristleBot by using a program known as blink that will simply cause one of the LEDs on the BristleBot to turn on and off.

Microcontrollers are typically used to support standalone devices that when turned on are constantly doing whatever it is that they are meant to be doing, whether that is keeping your fridge at the optimum temperature, or maintaining a satellite in orbit. Because of this a typical microcontroller program has two key sections, known as the **setup()** and **loop()** functions as shown in the Arduino blink code below. The code inside the setup function is only executed one when the power is first applied to the microcontroller. This section is used to initialise the microcontroller and setup the operation of your program. The code inside the loop function is repeatedly executed over and over again until the power is removed. This is where you would put the code that monitors the fridge temperature and decides whether to turn the cooling motor on or not.

``` cpp
// Define pin assignments
#define REDLED 16              // Corresponds to GPIO16 labelled pin D0 on NodeMCU board

// The setup function runs code that is only executed once at the begining of the program
void setup() {
  pinMode(REDLED, OUTPUT);     // Initialize the LED_BUILTIN pin as an output
}

// The code insiude the loop function is repeatedly executed forever
void loop() {
  digitalWrite(REDLED, LOW);   // Turn the LED on (Note that LOW is the voltage level
                               // but actually the LED is on, this is because
                               // it is active low on the ESP-01)
  delay(1000);                 // Wait for a second
  digitalWrite(REDLED, HIGH);  // Turn the LED off by making the voltage HIGH
  delay(2000);                 // Wait for two seconds (to demonstrate the active low LED)
}
```