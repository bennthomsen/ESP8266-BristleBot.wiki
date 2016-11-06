In the previous tasks you simply turned the motor on at full power. To control the BristleBot we are going to have to be able to control the power sent to each motor and hence the speed of the motors. With a Microcontroller this is problematic as a digital device can only set the output pins to be either on (full power) or off. However, our microcontroller can turn it's output on and off at a much faster rate than the motor can respond to. We exploit this property to control the power to the motor, by rapidly turning the output on and off, at a frequency of 400Hz, and varying the ratio of the on time to off time. The motor then only responds to the average of this signal. This technique of using a digital signal to obtain analogue control is known as Pulse Width Modulation (PWM) and the on off ratio is known as the duty cycle which can vary between 0 and 100%. Example PWM output signals are shown below, where the red dashed lines indicate the average power that the motor responds to. This microcontroller operation is abstracted into a function called analogWrite(pin, dutyCycle) where the parameter pin defines the output pin and dutyCycle which controls the power ranges from 0 (0%) off to 255 (100%) full power.![PWM](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/PWM.png)

##LED Brightness Control
To explore this concept we are first going to use it to control the brightness of an LED. In this case, unlike the motor, the LED is easily able to turn on and off at 400Hz, however it is your eyes that do the averaging in this case as they are only able to detect changes up to around 20Hz.

1. To determine your eye response modify the **ESP8266_Blink** example code by reducing the on and off delays, keeping on and off of equal duration, until you can no longer see that the LED is flashing on and off. The Period of the single is simply the sum of the on and off times and from this your can calculate your corresponding maximum eye response frequency (f=1/T).
2. Leaving the period shorter than your eye response time (so you can't see the flashing) reduce the on time whilst increasing the off time to ensure that the period remains constant. And observe the brightness of the LED.

##Motor speed control
Rather than using delays to create PWM signal for the motor control we will use the in built **analogWrite()** function which implements the same behaviour as we implemented for the LEDs. In the **ESP8266_MotorControl** code shown below we first define the pins that the two motors are attached to. The **analogWrite** functions are then called only once at startup in the **setup()** function. First the frequency for the PWM signal is set to 400Hz
``` cpp
analogWriteFreq(400);
```
 and then both motors are set to a power level of 100,
``` cpp
analogWrite(RIGHTMOTOR,100);
```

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

1. Open the ESP8266_MotorControl code **File>Sketchbook>BristleBot>ESP8266_MotorControl

**Task:** Now change the pin to one of the motor pins and observe the behaviour. You can even add another analogWrite command to turn on both motors.

Programmatically setting the motor speed at compile time is fine for testing but not very useful if we want to change the motor speed in real time or get the BristleBot to react to the environment. Now we are going to see how we can use the WiFi connection to update the system parameters and control the BristleBot remotely.