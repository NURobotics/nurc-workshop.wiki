## **What are DC motors? How do we use them?**
<img src="https://cdn.sparkfun.com//assets/parts/1/0/5/6/1/13302-01a.jpg" width="200" height="200" />    
A DC Motor is an electrical machine that converts electrical energy to mechanical energy. If you connect one lead of the motor to one terminal of your battery and connect the other motor lead to the other battery terminal, you'll notice that the shaft starts spinning. Try reversing which lead connects to the battery where. What happens? 

[Our motors](https://www.sparkfun.com/products/13302) have gearboxes on them  (the yellow plastic casing protects it) that translate the motion of the motor's shaft (inside the gearbox) to the large white shaft that sticks out from the gearbox. These motors are designed to be used with small mobile robots and the gearbox allows the motors to be mounted more easily and for the motion of the shaft to be more accessible. 

So, connecting the motor to the battery makes the shaft move in one of two directions. What would happen if we connected the motor to a less powerful battery? What if we wanted to use this motor in a way such that we don't have to keep switching which leads go where to change which way the motor runs? These are all problems that can be solved by using an H-bridge. 
## **What's an H-bridge? How do we use it?**
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/H_bridge.svg/2000px-H_bridge.svg.png" width="200"/>
<img src="https://a.pololu-files.com/picture/0J4056.200.jpg?c04dc0dba6293777436f8a523565e9e6" width="200"/>

An H-bridge is a special type of electrical circuit that allows you to switch voltages in two directions. We use a board called the [DRV8833 from Pololu](https://www.pololu.com/product/2135). This board is a packaged device that allows us to drive up to two DC motors forward and backward at various speeds. H-bridges are useful and commonly used in robotics because they allow you to change the direction and speed of multiple motors without needing to rewire electrical connections or add new batteries. 

The way that our specific board works follows the diagram below. The H-bridge has two channels, one for each of your robot's motors. Let's call them motor "A" and motor "B". Half the board gets wired up to your microcontroller board (this is where the directions come in), and the other half gets wired into the battery power and your motors (this is where instructions come out). Each motor is controlled by an "enable" and a "phase" pin, which are given instructions from your microcontroller. The enable pin tells the H-bridge what speed the motor should drive at, and the phase pin tells it what direction to drive in. 

<img src="https://a.pololu-files.com/picture/0J4058.600.png?9eff351b63a93064f7eaeb6b781449d6" width="500"/>

