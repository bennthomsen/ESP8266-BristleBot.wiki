The microprocessor on the BristleBot has a WiFi radio that allows it to either connect to the internet via a WiFi router or act as an access point that you can connect your WiFi enabled device (e.g. smart phone, tablet, laptop) to. We are going to use the BristleBot as an Access Point that we can connect to in addition to acting as an access point we will run a small web server on the BristleBot so that you can access pages and control the BristleBot from your web browser.
Before connecting to the BristleBot we need to download the code that runs the access point and web server on the BristleBot.

## Getting Started
1. Use the Arduino IDE to upload the ESP8266_BristleBot code. **File>Sketchbook>BristleBot>ESP8266_BristleBot**
2. Use the data upload tool to upload the HTML files. **Tools>ESP8266 Sketch Data Upload**. More information about this process can be found [here][[Uploading HTML Files]].
2. Once the code and data files has uploaded go to the WiFi settings on your device and connect to the access point
  * SSID: BristleBot_APxxxx (where xxxx is the ID of the BristleBot which is printed on the BristleBot Shield)  
  * Password: uclbristlebot  
3. Once connected open your web browser and type in the following IP address: http://192.168.4.1

You are probably used to typing in more user friendly web addresses that look more like www.google.com, rather than the actual IP address. When you enter a web address it is first sent to a DNS (domain name server) that converts the user friendly text into the actual IP address. Our BristleBot doesn’t run a DNS so you have to type in the actual IP Address.
Assuming you successfully connected to the BristleBot it should return a welcome page with several options. For motor control click the link to the complete control page
Task: Human in the loop. See if you can drive your Bristle bot using the left and right motor slider controls. Explain how the BristleBot can be steered using this system.