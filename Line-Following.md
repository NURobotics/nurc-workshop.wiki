Line following is a fun way to get started in robotics because there are both really easy and really sophisticated ways of doing it. For this project, we won't be doing any serious stunts because we'll be using a limited processor and a small number of sensors, however, we should be able to get the robot to follow simple curves even if it'll take a bit longer than usual. Some systems use a full blown camera to perform line following, and although it make seem like overkill, it works a lot better.

The general structure of the line following code involves the three updates below which are performed in a loop.

Sensor Update -> State Update -> Motion Update

The sensor update reads the voltages from the phototransistors and determines what color each side is seeing. Based on the current color and the previous color, we're then able to determine what state to put the robot it. If you're not familiar with a Finite State Machine (FSM), it will be explained in more detail below, but essentially each state will have a well defined behavior for the robot, and state transitions happen based on specific changes in the environment (in this case color changes). The behavior of the robot in this case will involve determining the speeds for the robot's two wheels. Since the direction of rotation cannot be changed, only the magnitude of the rotation can be updated. This still allows for turning though it'll need to be smaller turns.

### *Finite State Machines*

FSMs are used everywhere in computer systems. This is because they are deterministic, easy to specify, and modular. There are typically four main things you need to specify for an FSM.

1. A set of states.
2. A set of state transitions for each state.
3. A set of outputs for each state.
4. An initial state.

The current states for the LineFollower are ON_COURSE, FAR_LEFT, FAR_RIGHT, and OFF_COURSE. The state transition table and diagram are given below.

!STATE TRANSITION DIAGRAM!

|Current State        |Left Color |Right Color |Next State   |
|---------------------|-----------|------------|-------------|
|ON_COURSE            |Black      |Black       |ON_COURSE    |
|ON_COURSE            |White      |Black       |FAR_LEFT     |
|ON_COURSE            |Black      |White       |FAR_RIGHT    |
|ON_COURSE            |White      |White       |OFF_COURSE   |
|FAR_LEFT             |Black      |Black       |ON_COURSE    |
|FAR_LEFT             |White      |Black       |FAR_LEFT     |
|FAR_LEFT             |Black      |White       |FAR_RIGHT    |
|FAR_LEFT             |White      |White       |FAR_LEFT     |
|FAR_RIGHT            |Black      |Black       |ON_COURSE    |
|FAR_RIGHT            |White      |Black       |FAR_LEFT     |
|FAR_RIGHT            |Black      |White       |FAR_RIGHT    |
|FAR_RIGHT            |White      |White       |FAR_RIGHT    |
|OFF_COURSE           |Black      |Black       |ON_COURSE    |
|OFF_COURSE           |White      |Black       |FAR_LEFT     |
|OFF_COURSE           |Black      |White       |FAR_RIGHT    |
|OFF_COURSE           |White      |White       |OFF_COURSE   |

Also, below is a table of the outputs for each state, which in this case consists of the wheel speeds.

|Current State        |Left Wheel Speed |Right Wheel Speed |
|---------------------|-----------------|------------------|
|ON_COURSE            |100%             |100%              |
|FAR_LEFT             |100%             |50%               |
|FAR_RIGHT            |50%              |100%              |
|OFF_COURSE           |0%               |0%                |

Note that the initial state is ON_COURSE which makes it easier to have the robot start following the line on initialization so long as it is position correctly.

Feel free to modify this FSM to be more robust, though it should be a minimal working system that you can use to implement the state_update function.

