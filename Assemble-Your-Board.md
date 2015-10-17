### Overview

The goal of this workshop is to build a line-following robot using a minimal set of parts. The robot will achieve motion through two DC motors whose power / speed can be independently controlled but whose direction will be fixed. Additionally, line sensing will be done using two phototransistors that will be placed at the middle of the front of the robot. They will be used to detect the brightness of the floor beneath them which will be illuminated by an LED.

### ATtiny85 Microcontroller

The ATtiny85 does not have very many capabilities. Below is a diagram of the chip which you'll note has only 8 pins, of which only 5 of them are programmable. The benefit of having such a minimal footprint and functionality is that these chips are very cheap ($1.67 per unit and even cheaper when bought in bulk).

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/attiny85.png" width="400" />

The blue numbers are the digital pin numbers while the red numbers are their analog id. In the Arduino library digital operations are distinguished using the blue number while analog read operations require the red number.

The green PWM symbols indicate that a pin can be used as an "analog output". Rarely will a chip actually output an analog voltage. This is because all of the internal operations are digital and so analog values can only ever really be approximated by "smoothing" the digital signals. Since the footprint of these chips is so small, most of these additional components are left to the user.

The digital to analog approximation is done in this case via Pulse Width Modulation (PWM). The general concept is that by turning a digital pin on and off under a given frequency, then the percentage of the time in a given period (for the oscillating frequency) that the signal is on can be smoothed, through a capacitor for example, and used as an approximation of an analog value in the output voltage range of the digital signal. This is illustrated below.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/pwm.gif" style="float: center;" />

Note that in the Arduino library the analogWrite function is used to generate a PWM signal on a pin which is identified by its blue digital pin number. There are 256 different PWM duty cycles (percentages) that you can specify ranging from 0, off, to 255, on. You can find more about the API [here](https://www.arduino.cc/en/Reference/HomePage) under [analogWrite](https://www.arduino.cc/en/Reference/AnalogWrite).

A circuit element like a capacitor is great at averaging the changes in a signal and can be hooked up in the following way to approximately convert the changing digital signal to an analog value.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/capacitor.png" width="400" />

When used with motors, usually the PWM signal does not need to be filtered directly because the response time of the mechanical elements is so much lower than the frequency of the digital signal that this occurs naturally. 


### Electrical Components

We will need to following electrical components:
+ [LED](https://www.sparkfun.com/products/9979)
+ [2 Phototransistors](http://www.digikey.com/product-detail/en/SFH%20310-2%2F3/475-1443-ND/1228089)
+ [10K Potentiometer](http://www.digikey.com/product-detail/en/3386P-1-103TLF/3386P-103TLF-ND/1232547)
+ [Battery Screw Terminal](https://www.sparkfun.com/products/10571)
+ [DIP Socket](https://www.sparkfun.com/products/7937)
+ [5V Regulator (LM7805)](http://www.digikey.com/product-detail/en/LM7805CT/LM7805CT-ND/458698)
+ [9V Battery Connector Leads](https://www.sparkfun.com/products/91)
+ [9V Battery](http://www.digikey.com/product-detail/en/6LF22XWA%2FB/P687-ND/5067196)

The primary components are the phototransistors, LEDs, and the 5V regulator.

The main thing you should know about the LED is that it is a very efficient way of producing light and is really easy to use. It stands for Light Emitting Diode and essentially does what it sounds. By applying a current through a diode (which is unidirectional) the LED will emit photons. Be careful not to apply too much current though because they're very prone to burning up through power dissipation. This is because LEDs don't follow the typical linear voltage to current curve you may be familiar with through Ohm's Law where V=IR. They are more exponential as you can see from below.

LED I vs. V

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/led-vi.jpg" width="400" />

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/led.png" width="400" />

One more helpful tip is that the short end of an LED is the anode (negative), while the longer end is the cathode (positive).

Phototransistors work in much the same way but instead of emitting photos, they allow for the passage of a unidirectional (via the diode) current when bombarded with photons. This means that a fully illuminated phototransistors has a very small forward resistance while an unilluminated one will have too high of a resistance to allow for the passage of current.

Most microcontrollers don't allow you to measure current but instead are only able to sample the voltages at their pins using what is known as an ADC (Analog to Digital Converter). This is because it is much easier to do so and requires less electronics. You can learn more about it [here](http://www.microcontrollerboard.com/analog-to-digital-converter.html), but the gist is that for most projects, you'll need to find a way to convert whatever real world signal that you are interested in into an easy to read voltage within the operating range of your device (in this case [0-5]V).

One common way to determine a voltage using a current is to place a resistor in parallel. Using Ohmm's law, V=IR, so this relationship can be used to not only produce a voltage for the current, but if you know the range of currents that you want to sense you can calibrate the resistors to ensure that the voltage is within it.

### **What are DC motors? How do we use them?**

<img src="https://cdn.sparkfun.com//assets/parts/1/0/5/6/1/13302-01a.jpg" width="400" />

A DC Motor is an electrical machine that converts electrical energy to mechanical energy. If you connect one lead of the motor to one terminal of your battery and connect the other motor lead to the other battery terminal, you'll notice that the shaft starts spinning. Try reversing which lead connects to the battery where. What happens? 

[Our motors](https://www.sparkfun.com/products/13302) have gearboxes on them  (the yellow plastic casing protects it) that translate the motion of the motor's shaft (inside the gearbox) to the large white shaft that sticks out from the gearbox. These motors are designed to be used with small mobile robots and the gearbox allows the motors to be mounted more easily and for the motion of the shaft to be more accessible. 

So, connecting the motor to the battery makes the shaft move in one of two directions. What would happen if we connected the motor to a less powerful battery? What if we wanted to use this motor in a way such that we don't have to keep switching which leads go where to change which way the motor runs? These are all problems that can be solved by using an H-bridge. 

### **Motor Control: What's an H-bridge? How do we use it?**

Whenever you are working with electronics you should keep in mind the operating parameters of your components. In particular, the ATtiny85 microcontroller, whose datahsheet can be found [here](https://github.com/tgdiriba/nurc-workshop/blob/master/res/Atmel-2586-AVR-8-bit-Microcontroller-ATtiny25-ATtiny45-ATtiny85_Datasheet.pdf), has an overall current limit of 200mA, and a peak of 40mA per pin. Motors are current hogs and can be difficult to power directly through a microcontroller because of the large variations in current that they use. That's why it's typical to instead control them using H-bridges. They are more complex to describe here, although they mainly use diodes and transistors, so below are a few links that you should look into the learn more about them and how they work.

[Details on diodes and transistors](http://hades.mech.northwestern.edu/index.php/Diodes_and_Transistors)

[Details on H-bridges](http://www.societyofrobots.com/schematics_h-bridgedes.shtml)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/H_bridge.svg/2000px-H_bridge.svg.png" width="250"/><img src="https://a.pololu-files.com/picture/0J4056.200.jpg?c04dc0dba6293777436f8a523565e9e6" width="250"/>

The way that our specific board works follows the diagram below. The H-bridge has two channels, one for each of your robot's motors. Let's call them motor "A" and motor "B". Half the board gets wired up to your microcontroller board (this is where the directions come in), and the other half gets wired into the battery power and your motors (this is where instructions come out). Each motor is controlled by an "enable" and a "phase" pin, which are given instructions from your microcontroller. The enable pin tells the H-bridge what speed the motor should drive at, and the phase pin tells it what direction to drive in. 

<img src="https://a.pololu-files.com/picture/0J4058.600.png?9eff351b63a93064f7eaeb6b781449d6" width="400"/>

Essentially, using this chip you are able to control the speed, via PWM, and direction, via GPIO, of each motor independently without having to worry about the large current draw burning the ATtiny85 because you can supply a separate power source / current path for the motors.

### **Voltage Regulator**

Voltage regulators (VRegs) are important components that transform an input voltage into a target output voltage. The simplest VReg is a linear VReg whose key property is that the power dissipated by dropping the input voltage to the output voltage is given by the voltage difference between the output and input times the current draw (P=IV). This means that you shouldn't have too large of a difference in the two voltages in order to avoid overheating the element. It's for this reason that typically large metal heat sinks are attached to this class of VRegs. Further detail can be found in the datasheets though they typically follow the layout as shown from the LM7805 below.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/vreg.png" width="400" />


### Circuit Diagram

Now that you've gained an understanding of the different analog and digital components that we'll be using, the next step is to put everything together! There are many places to start, but typically you'll want to have a full circuit diagram illustrating how everything is connected and potentially other important things to know when building and using the circuit.

Circuit diagrams follow a pretty standard format with many of the symbols of many of the parts you may want to use found at this [tutorial by Sparkfun](https://learn.sparkfun.com/tutorials/how-to-read-a-schematic).

There aren't too many different symbols in this particular circuit because everything is relatively simple though it's handy to know many of them to be able to read and understand other circuits from datasheets.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/line_follower_schematic.png" />

You can right-click on the image to open it separately in case it is too small.


### Breadboard vs. Protoboard vs. PCB

Given a circuit diagram, we should be able to go through one by one and put together a fully function circuit in no time. Wait, this isn't actually true, because most circuits take time to assemble unless that step is done for you using a pick and place machine. For this project, part of the value is gained by assembling the parts and get exposed to them in a more direct way, though for a larger, more long-term, project this could be a better and more viable option. 

There are there primary ways to build the circuit for assembly. The first, and possibly the easiest one, is using a breadboard. Breadboards are meant to make hooking up different elements with wires really easy and are never permanent allowing you to change the circuit and reuse the breadboard. Details for how to use them can be found in the Northwestern Mechatronics Wiki page [here](http://hades.mech.northwestern.edu/index.php/Using_Solderless_Breadboard).

<img src="http://hades.mech.northwestern.edu/images/7/70/Solderlessbreadboard.gif" height="500" />

The second possible way of building the circuit is using a protoboard or perfboard. These have very similar electrical layouts as the breadboard but are PCBs that require you to solder on components instead of plugging them in using wire. The advantage here is that your circuit is more stable and doesn't suffer from the problem of wires popping off due to stress. The disadvantage is that it is more difficult to debug and change the circuit around, which a breadboard affords you. Protoboards usually look that the one below and have visible wire traces that make it easy to determine how ports are interconnected.

<img src="https://cdn.sparkfun.com//assets/parts/2/0/5/9/08812-02-L.jpg" width="400" />

In larger projects where you are certain about the circuit and want to polish the design, you would have a PCB made (Printed Circuit Board). A PCB though requires you to use a CAD program to generate special [Gerber](https://en.wikipedia.org/wiki/Gerber_format) files that are used by machines to produce the circuit layer by layer through a chemical process. We used EagleCAD as it is has a free version and also has many [tutorials available](https://www.youtube.com/watch?v=1AXwjZoyNno) that make it easy to get started. At the present time, version 6 is the most well supported (Adafruit and SparkFun both release their libraries in its format). You can pick any manufacturer for the PCB though [Advanced Circuits](http://www.4pcb.com/) is pretty well known for giving good student discounts.

<img src="http://www.expresspcb.com/wp-content/uploads/2015/06/PhotoProtoProPCB1_800.jpg" width=400" />

For this project we'll use small protoboards to put together the circuit with instructions for how to do so in the next section.

### Soldering and Wiring

You should first make sure that you have all the materials needed for the protoboard.
+ 1 DIP Socket
+ 1 LED
+ 1 330 Ohm Resistor
+ 2 0.1uF Capacitors
+ 1 DRV8835 H-Bridge
+ 1 LM7805 5V Regulator
+ 2 Phototransistors
+ 1 10K Potentiometer
+ 1 Battery Screw Terminal
+ 1 9V Battery Connector
+ 1 9V Battery
+ 1 Protoboard
+ Sets of female Header pins for the H-Bridge, power ports, and ATtiny85 pins.

In case you've never soldered before, you should go through the following posts, [without demonstrations](http://hades.mech.northwestern.edu/index.php/How_to_solder), and [with demonstrations](http://hades.mech.northwestern.edu/index.php/EDI_Bootcamp), to familiarize yourself and practice on some wire (putting two together).

Although the order in which you solder components doesn't typically matter very much, below is a suggested order that may make it easier to solder the components. You should make sure that you know where everything is placed before you begin soldering anything in order to avoid mistakes down the line.

1. H-bridge
2. H-bridge 8 female headers (4 on each side)
3. ATtiny85 DIP socket
4. ATtiny85 4 female header
5. Potentiometer
6. Pushbutton
7. Resistors
8. Power terminal
9. Voltage regulator
10. Extra power rails

Below are some images of an example solder job.

_Top Down_

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/solder_up.jpg" width="500" /><br />

_Bottom Up_

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/solder_down.jpg" width="500" /><br />

_Side View_

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/solder_side.jpg" width="500" /><br />