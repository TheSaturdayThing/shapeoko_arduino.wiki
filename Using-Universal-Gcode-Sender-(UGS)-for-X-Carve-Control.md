# What is it?
A full featured gcode platform used for interfacing with advanced CNC controllers like GRBL and TinyG. **[UGS](https://winder.github.io/ugs_website/)** is a self-contained Java application which includes all external dependencies (that means if you have the Java Runtime Environment setup, UGS provides the rest).
# How do I use it?
Since **UGS** is a Java app, it should run on any platform, including Linux:
* Install or update Java (Version 7 or greater) on your computer.
* [Download](https://winder.github.io/ugs_website/download/) UGS (latest version is 1.0.9).
  * X-Carve testing has been done with the 'Classic' version of UGS.
  * A next-generation 'Platform' version (requires Java Version 8) is available, but has not been used yet since it is still in beta testing.
* Unpack the download and copy the **UniversalGcodeSender.jar** file onto your desktop.
* Connect your computer to the X-Carve with a USB cable and power up the machine.
* Double click the 'jar' file to start **UGS**.
  * Connect UGS to the X-Carve over the USB serial port at a baud rate of 115200 with the **GRBL** firmware profile.
  * You should get a **GRBL** prompt in the **UGS** console window.
  * Use the jog buttons in the **Machine Control** tab to test the X-Carve gantry movement.