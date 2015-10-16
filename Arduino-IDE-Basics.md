The Arduino IDE is a simplified programming environment that makes is possible to write and compile code in as little as a few lines of code and the push of a button.

The first thing you'll want to check is that the Blink example is able to compile correctly. You can select the Blink sketch (jargon for an Arduino project file) by going to File->Examples->01.Basics->Blink. Then compile the sketch using the Verify (checkmarked) button in the main toolbar. Once you've ensure that completed successfully, you should go through each of the test sketches in the test directory for this git repository and make sure that they do what they are supposed to. You'll need to have finished assembling your board in order to go through this step. You should ensure that there are no loose solder joints, shorts, or other electrical problems with the circuit before doing this in order to avoid burning anything accidentally. This can be done by using the a continuity tester which is built into most multimeters (like the ones over the workbenches in the Mechatronics lab). They produce a beep whenever there is an electrical path between the two leads and are useful in determining shorts and breaks before connecting your circuit to a power source.

After soldering your board and putting together all of the mechanical parts into a programmable robot, then you should be able to program your chip with the test sketches and check what is working or not. Some things don't have to be exact (like the direction of the motor spins which can easily be changed), but just make sure that you can tell the components are doing what they are supposed to.

After testing that all the components are programmable, you'll also want to tune the different parameters for your robot. Although everyone should have the same circuit, depending on lighting conditions or various other factors, the thresholds that you use for the phototransistors in detecting color (black vs. white), or the motor duty cycle scaling factors will need to be adjusted (one motor may operate slightly different than another because they are cheap). There is also a calibration sketch (calibrate.ino) that will help you do this by running through a couple of different values that you specify for a certain amount of time making it easier to determine what parameters seem to work the best.

### *Arduino Sketch Format*

By now, you'll have noticed that each sketch has had two function defined for you. Both the void setup() and void loop() functions are predefined because of the fact that most embedded programs follow the same structure shown below.

```C++

// Static global variables.
// ...
int g_var;

void main() {
  // One time configuration code.
  // ...
  while (true) {
    // Never-ending loop typically performing updates in a feedback loop.
    // ...
  }
}

```

Essentially the Arduino IDE abstracts this structure into a void setup() and void loop() functions which behave similar to the code below.

```C++

// Static global variables.
// ...
int g_var;

void setup() {
  // One time configuration code.
  // ...
}

void loop() {
  // Never-ending loop typically performing updates in a feedback loop.
  // ...
}

void main() {
  setup();
  while (true) {
    loop();
  }
}

```