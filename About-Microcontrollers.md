## What are microcontrollers? How do they work? What do they do?


### What are mircocontrollers? Why do we use them?
A microcontroller is a very small computer. NU Robotics and other organizations that work with electro-mechanical systems regularly use microcontrollers for applications where full computers don't make sense (they're too big, too expensive, we only need it to do something simple). The major differences between microcontrollers and the sort of computers you're probably used to working with are: 
* Microcontrollers are usually **embedded** in another device (usually consumer products). There are microcontrollers in your TV remote, your household appliances, power tools and electronic toys. 

* Microcontrollers are usually **dedicated** devices. Once they're programmed to do what they're supposed to and they work, they are usually not programmed to do anything else. They just continue running the same program that they were created to run. 

* Microcontrollers are **small, low-cost and low-power**. As you'll notice throughout this workshop, the ATtiny you're working with is very small and only runs on power from a battery. Your laptop's battery is much much much larger than our whole micrcontroller and it has to be plugged into the wall to charge. These particular features of micrcontrollers are usually why we use them. If you're designing a medical device to be implanted in someone's body---you wouldn't want them to have to carry around a full desktop computer for it to function. You also wouldn't want your toaster to cost as much as a laptop. 

### What do microcontrollers do? How do we use them?

* To program a microcontroller, you usually write programs in C on a computer in a special software environment associated with the type of microcontroller you're using (for example, Microchip's PIC microcontrollers are usually programmed in MPLABX and Arduinos are programmed in the aptly named Arduino software). Next, you download your program onto the micrcontroller using a device called a "programmer". The micrcontrollers we're using are of the ATtiny variety and the programmers they use are small and red (you'll use them soon!). 

* Microcontrollers can do a wide variety of things, but most of them involve interacting with the world through some inputs and outputs. Microcontrollers can read sensors and set output according to these readings, control LED displays to make pictures and animations, and even control machines like motors and pumps. We'll be using our microcontrollers today to read sensors, evaluate this data and then control motors according to our sensor readings.  

***
If you're interested in learning more about micrcontrollers, [ME 333](http://hades.mech.northwestern.edu/index.php/ME_333_Introduction_to_Mechatronics) is a course where you learn to use and program PICs and use them to control motors and other devices. EECS also has several microcontroller project design courses like EECS 395/495 Embedded Systems, EECS 346 Microprocessor System Design, and EECS 347 Microprocessor Systems Projects. There are also various opportunities in and out of the robotics club to do a 399/499 Independent Study in EECS or ME.

If you're interested in learning more about microcontrollers on your own, try programming your ATtiny chip to do something other than drive your robot, or look into getting an Arduino Uno starter kit.