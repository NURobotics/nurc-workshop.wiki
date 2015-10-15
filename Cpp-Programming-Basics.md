Most embedded devices are programmed in C or C++ because of the fact that these two languages were and are designed to stay very low to the hardware that they run on. This means that you're able to run native assembly within your C/C++ code as well as directly translate these programs into a low level representation. The main advantage this gives you is the full control of memory and execution which is essential in low memory and low speed systems.

The general compilation process is roughly sketched below, although you should look into the details of [avr-gcc](https://gcc.gnu.org/wiki/avr-gcc) if you are interested in learning more of the exact details. At the end of this stage, a programmer is used to directly map the bits present in the .hex file into regions of memory on the device specified by the linker.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/compilation.png" />

Using the Arduino IDE you can typically focus all your energy in the Preprocessor and Compiler stages, though you it may be necessary to go deeper than that if you run into anything really low-level (i.e. really small 8-bit chips).

This section is primarily intended to familiarize you with the environment and point you to some resources you can use to begin programming the Arduino. In particular you should visit the [this page](https://www.arduino.cc/en/Tutorial/Foundations) to read about anything you find unintuitive.