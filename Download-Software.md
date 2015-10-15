Please go through and follow the instructions to download and install each item. You only need to follow the steps, though there is additional information if you have time and are interested in learning something extra about the tool.

### Arduino IDE

Almost all the tools that we'll be using for this workshop are open source and free to download and use. The first thing that we'll need is the Arduino IDE (Integrated Development Environment). It is an easy to use text editor as well as programmer. It is built atop the open source [Processing](https://processing.org/) environment and is great for projects that are not too complex. Under the hood, the Arduino IDE uses tools like avr-gcc in order to compile and link your code ([learn more here](https://www.arduino.cc/en/Hacking/BuildProcess)). Additionally, it runs the avrdude tool in order to program your device with the final hex file (the lowest level in the build chain) tailored for a specific chip. Typically the first thing you do in an Arduino sketch is to specify what device you will be using. This is then used in the build and programming process. If you are interested in other ways of developing for the Arduino (not necessary for this workshop) you can take a look at the [Arduino Makefile](https://github.com/sudar/Arduino-Makefile) project or [Visual Studio for Arduino](http://playground.arduino.cc/Code/VisualStudio) for example.

1. Go to the [Arduino Software Page](https://www.arduino.cc/en/Main/Software) and download the latest version (1.6.5 at the time of writing).
2. Install the software and make note of what directory all your projects will be in. On Windows, it is typically in C:\Users\<username>\Arduino, while on Mac and Linux it is typically in ~/Arduino (~ is your home directory, i.e. /home/<username>/ on Linux).
3. Next, we'll need to download some drivers for the Tiny AVR Programmer. Please follow the instructions for your respective OS below.<br /><br />
[Windows and Mac OS](https://learn.sparkfun.com/tutorials/tiny-avr-programmer-hookup-guide#driver-installation) <br /><br />
Fedora or Ubuntu <br />
Although these distributions should support the Tiny AVR programmer out of the box, you'll need to change some udev rules in order to allow non-root users to program it. udev is the device manager for most Linux systems and can be configured via a set of rules outlined in the link below though first you should make sure that you are in the dialout group. <br />
You can do this using the following command. <br />
sudo usermod -a -G dialout [username] <br />
[Instructions](https://learn.adafruit.com/usbtinyisp/avrdude)
4. The drivers allow for your computer to recognize and communicate with the programmer, however, the Arduino IDE still needs to be configured to register the ATtiny85 as a target device. Instructions for how to set this up can be found [here](http://highlowtech.org/?p=1695) and require an updated version of the Arduino IDE (at least 1.6.5).