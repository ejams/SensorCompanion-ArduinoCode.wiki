**SensorCompanion-ArduinoCode**

To use, download the Arduino source file and load it in the Arduino IDE. Once your Arduino is configured with the IDE, flash the code to it. If your Arduino is set up the same as I have below in the diagram, the HC-05 module should begin blinking as it is looking for a connection. Once a connection is established to the associated SensorCompanion Android app, the module will change its blinking period to indicate a successful connection, and you should start receiving sensor data.

*Before using, ensure that the HC-05 has been paired in the Bluetooth settings of the Android device with pair code 1234 as default.

![](https://github.com/ejams/SensorCompanion-ArduinoCode/blob/master/version2-battery.png)

Figure 1 - This shows an example setup with an Arduino Uno, Battery pack, HC-05 module for Bluetooth and force sensor.

![](https://github.com/ejams/SensorCompanion-ArduinoCode/blob/master/version2-arbitraryFSR-hc05.png)

Figure 2 - Same as above, but USB-powered rather than battery.