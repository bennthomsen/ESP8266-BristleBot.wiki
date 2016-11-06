Now that we can flash an LED we can use the same technique to turn on and off the Vibromotors. The vibromotors are attached to pins 5 and 15 of the microcontroller. The ESP8266_Motor_OnOff code, shown below, first initialises the pins as outputs and then sets the pins high to turn the motors on. You will note that this is all done inside the **setup()** function so once turned on the motors will run until you turn of the power. You can also see the that Blink LED code has been left in the **loop()** function which will case the LED to blink forever.  
``` cpp
//pin assignments
#define REDLED 16

#define RIGHTMOTOR 15
#define LEFTMOTOR 5

void setup() {                
  // initialize the digital pin as an output.
  pinMode(REDLED, OUTPUT);   
  pinMode(RIGHTMOTOR, OUTPUT); 
  pinMode(LEFTMOTOR, OUTPUT); 
  analogWriteFreq(400);         // Set the pulse frequency of the PWM motor drive signal
  analogWrite(RIGHTMOTOR,100);  //Set the Right motor power (0-255)
  analogWrite(LEFTMOTOR,100);   //Set the Left motor power (0-255)
}
   
// the loop routine runs over and over again forever:
void loop() {
  // Blink LED
  digitalWrite(REDLED, LOW);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(REDLED, HIGH);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}
```

It is always good practice to give the pins names at the top of your code rather than simply using the pin numbers, as if we need to change the physical pinout at a later date we only need to change the definition. To do this we use the **#define** directive e.g.  
``` cpp
#define REDLED 16
```
##Running the program
1. Open the ESP8266_MotorControl code **File>Sketchbook>BristleBot>ESP8266_MotorControl**
2. Compile and Upload the ESP8266_MotorControl code. Note you can simply press the **Upload** button to compile, verify and upload the code in one step.
3. Observe and record the behaviour of the BristleBot.

##Modifying the program
Modify the code by inserting lines into the loop() so that initially neither motor comes on for 2 seconds then the Left motor only for 5 seconds, then both motors for 5 seconds and only the right motor for 5 seconds. Note you should turn on the LED for 0.1 seconds at at the start of each new motor state to indicate the change, i.e. left motor on, led on, delay 0.1s, led off, delay 4.9s, led on, rightmotor on, …