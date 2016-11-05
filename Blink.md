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
In computer programming writing a program that prints “hello world” to the screen is the standard way to test that your programming environment is correctly setup and working. Unfortunately, most microcontroller applications, such as the BristleBot, don’t have screens, however they do often have one or more LEDs. So to test our programme we will turn and LED on and off repeatedly by creating the “blink” program above.

##Uploading the code

1. Start the Arduino Program on your computer. This will open the Arduino Integrated Development Environment (IDE). An IDE is simply a program that brings the whole process of writing a program and getting it running on a device into one place. It provides:
  *An **Editor**: so you can write the program
  *A **Compiler**: to turn your human readable code into machine code that the the machine/device can execute
  *An **Uploader**: to write the machine code to the device so that it can run your program.
2. Open the **ESP8266_Blink** code from **File>Sketchbook>BristleBot>ESP8266_Blink**. The code should look like the code above.
3. Before compiling make sure that the correct board is selected in the **Tools** menu as shown in the image below.
![Board settings](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/nodeMCU%20Arduino%20board%20settings.png)
4. To compile the code and verify that there are no syntax errors, press the ![Compile](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/Compile.png "Verify") **Verify Button** in the Toolbar. If there are no syntax errors in the program compilation will successfully complete and report "Done compiling".
5. To upload the compiled program to the ESP8266 (BristleBot) first ensure that the BristleBot is connected to the computer via the USB cable. Use the **Tools>Port** menu to check that the BristleBot has been recognised by the Arduino IDE. On windows the selected port should appear as "COMX" where X is greater than 0. On MacOS as Port: "/dev/cu.SLAB_USBtoUART". If these ports do not appear you may not have installed the device driver see here for [device driver installation instructions][Install USB to UART Bridge driver].
6. Press the ![Upload](https://github.com/bennthomsen/ESP8266-BristleBot/blob/master/Wiki%20Images/Upload.png "Upload") **Upload Button** to upload the code. Uploading can take up to 1 minute so be patient. Whilst uploading the blue LED near the WiFi Antenna on the NodeMCU board will flash rapidly.
7. When uploading is finished the Red (sometimes Blue depending on NodeMCU model) LED near the USB connector will turn on for one second and then go off for two seconds as per the program instructions.

Once you have successfully uploaded the program and verified that it is working correctly try to modify the code to do the following:

1. Make the LED flash on and off more quickly.
2. Make the LED flash on for 5 second, off for 2 seconds and then back on again for 5 seconds. 
3. Now modify the code so that the LED constantly blinks with the frequency of your choice.