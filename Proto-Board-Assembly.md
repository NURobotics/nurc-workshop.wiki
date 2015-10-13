### Overview

The goal of this workshop is to build a line-following robot using a minimal set of parts. The robot will achieve motion through two DC motors whose power / speed can be independently controlled but whose direction will be fixed. Additionally, line sensing will be done using two phototransistors that will be placed at the middle of the front of the robot. They will be used to detect the brightness of the floor beneath them which will be illuminated by an LED.

### ATtiny85 Microcontroller

The ATtiny85 does not have very many capabilities. Below is a diagram of the chip which you'll note has only 8 pins, of which only 5 of them are programmable. The benefit of having such a minimal footprint and functionality is that these chips are very cheap ($1.67 per unit and even cheaper when bought in bulk).

![ATtiny85](https://github.com/tgdiriba/nurc-workshop/blob/master/res/attiny85.png)

The blue numbers are the digital pin numbers while the red numbers are their analog id. In the Arduino library digital operations are distinguished using the blue number while analog read operations require the red number.

The green PWM symbols indicate that a pin can be used as an "analog output". Rarely will a chip actually output an analog voltage. This is because all of the internal operations are digital and so analog values can only ever really be approximated by "smoothing" the digital signals. Since the footprint of these chips is so small, most of these additional components are left to the user.

The digital to analog approximation is done in this case via Pulse Width Modulation (PWM). The general concept is that by turning a digital pin on and off under a given frequency, then the percentage of the time in a given period (for the oscillating frequency) that the signal is on can be smoothed, through a capacitor for example, and used as an approximation of an analog value in the output voltage range of the digital signal. This is illustrated below.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/pwm.gif" style="float: center;" />

Note that in the Arduino library the analogWrite function is used to generate a PWM signal on a pin which is identified by its blue digital pin number. There are 256 different PWM duty cycles (percentages) that you can specify ranging from [0-255]. You can find more about the API [here](https://www.arduino.cc/en/Reference/HomePage) under [analogWrite](https://www.arduino.cc/en/Reference/AnalogWrite).

A circuit element like a capacitor is great at averaging the changes in a signal and can be hooked up in the following way to approximately convert the changing digital signal to an analog value.

![Capacitor](https://github.com/tgdiriba/nurc-workshop/blob/master/res/capacitor.png)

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

The main thing you should know about the LED is that it is a very efficient way of producing light and is really easy to use. It stands for Light Emitting Diode and essentially does what it sounds. By applying a current through a diode (which is unidirectional) the LED will emit photons. Be careful not to apply too much current though because they're very prone to burning. This is because LEDs don't follow the typical linear voltage to current curve you may be familiar with through Ohm's Law where V=IR. They are more exponential as you can see from below.

LED V vs. I

![LED V vs. I](https://github.com/tgdiriba/nurc-workshop/blob/master/res/led-vi.jpg)

![LED Casing](https://github.com/tgdiriba/nurc-workshop/blob/master/res/led.png)

#### Motor Control



### Protoboard



### Wiring



If you've never soldered before --- [check out the how to solder page](https://github.com/tgdiriba/nurc-workshop/wiki/How-to-Solder)