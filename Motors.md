## Hardware

The encoder motors that came with the kit had these specifications:

- PH2.0 6pin connector
- DC motor
    - Rated rpm: 330rpm
    - Rated voltage: 12V
    - Rated power: 4.8W
    - Rated current: 360mA
    - Rated torque: 1.0kgf*cm
    - Gear reduction ratio: 1:30
    - Stall current: 2.8A
    - Stall torque 10kgf*cm
- AB phase quadrature encoder
    - Hall sensors
    - "Wire speed": 360 cycles per revolution on each phase
    - Supply voltage: 5V

<details>
<summary>Encoder motor specs and pinout image</summary>
![motor](uploads/c1464a1f83d70741f81577e955b1e512/motor.png)
</details>

The quadrature encoder outputs two square waves, one on the A output and one shifted 90 degrees on the B outputs. Depending on which rising or falling edge comes first, the directing can be determined. In this case each output cycles 360 times per revolution. With a 4x decoder that counts rising and falling edges of each phase, it will count 1440 times per revolution. See the [PJRC Encoder library page](https://www.pjrc.com/teensy/td_libs_Encoder.html) for a more detailed explanation with images.

For the motor driver, we picked [TB6612FNG breakout boards](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide) because they are readily available and their specifications are a nice fit for the motors. Each chip can drive two motors. [Specifications](sparkfun.com/datasheets/Robotics/TB6612FNG.pdf):

- Power supply voltage: 2.5V-13.5V recommended , 15V max
- Output current on both channels: 0.9A max continuous, 3.2A max pulse
- Output current on only 1 channel: 1.2A max continuous, 3.2A max pulse
- Logic supply voltage (VCC): 3.3V-5V recommended, 6V max
- Max switching frequency: 100kHz

They use MOSFETs so they are efficient compared to some other motor driver chips like the popular LN298N that have a large voltage drop from supply to motor. For each of the two motors it can drive, the driver has two inputs to control motor direction and braking (see previous link) and a PWM input to control speed.

To read the encoders and control the motors, the [Teensy 3.2](https://www.pjrc.com/teensy/teensy31.html) has some nice features. It has a 32bit processor running at 72mHz, compared to most Arduinos which have 8 bit processors running at 16mHz. The Teensy also supports hardware interrupts on all pins, making it more useful for reading encoders. Hardware interrupts mean it doesn't have to constantly poll if each encoder output is high or low. The [PJRC Encoder library](https://www.pjrc.com/teensy/td_libs_Encoder.html) supports doing this and has good documentation on how quadrature encoders work.

After creating the first prototype using the Teensy 3.2, the schematic was redesigned to use the [Teensy 4.0](https://www.pjrc.com/teensy/teensy31.html) microcontroller. It features many upgrades such as a Cortex-M7 processor running at up to 600Mhz, double-precision floating point unit, more pins, and four hardware quadrature encoder interfaces (PJRC 2020). The faster clock speed and floating point unit allow it to do the calculations needed for position and velocity control many times faster. The quadrature encoder interfaces mean that it doesn’t have to spend any time reading the motor position sensors, but some problems were encountered when using all four of them at the same time, so they weren’t used. One disadvantage of the Teensy 4.0 is it can only handle 3.3V on all its pins, so level shifter ICs are used to allow it to connect to 5V logic like the motor position sensors. Another benefit of redesigning the board is that more pins are available to connect to peripherals such as sensors and servos in the future.

Once the parts were selected, the circuit was designed in KiCAD. The design is fairly simple because we are using breakout boards instead of surface mount chips. For the most part, it didn't matter which pins to connect the drivers to on the Teensy. One exception is that all the driver PWM inputs were connected to pins that shared the same [PWM timer](https://www.pjrc.com/teensy/td_pulse.html#frequency). This way, changing the PWM frequency for one motor would change it for all of them. Finally, several decoupling capacitors were added to help prevent any voltage spikes caused by the motors.

<details>
<summary>Motor driver v1 schematic</summary>
For Teensy 3.2
![driver-schematic](uploads/79753d1f227a100c9d85e5e8154c8c5e/driver-schematic.png)
</details>

Version 2 schematic (for Teensy 4.0):
![schematic](uploads/ee3c556d57f1fe78038ef5d4baecade6/image.png)
PCB layout:
![image](uploads/2c4a6db1dbda4b35de33cc8387679aac/image.png)

After the schematic was made, we made the PCB layout and had it fabricated by [JLCPCB](https://jlcpcb.com/). SparkFun has a good basic [tutorial on how to use KiCAD](https://learn.sparkfun.com/tutorials/beginners-guide-to-kicad/introduction). Beyond what is covered in the tutorial, I used an [online trace width calculator](https://www.4pcb.com/trace-width-calculator.html) to make sure the traces could handle the current. Trace widths are set by assigning classes to nets in KiCAD under File > Board Setup > Design Rules > Net Classes. I also created new symbols for the T6612 breakout boards and motor connectors using the Symbol Editor, and made footprints for them in the Footprint Editor using the footprint wizard. 

<details>
<summary>PCB design</summary>
![driver-PCB](uploads/b36ed0409e313358fca0b60984215536/driver-PCB.png)
</details>

The circuit board schematics and pcb are available [here](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/tree/master/Schematics/motor-driver).

## Driver software

The code that runs on the Teensy is set up as a PlatformIO project, as talked about in the [build system](Build system) section. The Teensy runs software that controls motor speed, motor position, and communication. See the [ROS-motor-control repository](https://gitlab.cs.wallawalla.edu/robotics-club/ROS-motor-control) for all the code.

The motor controller code connects the motor driver hardware to the ROS network. The code that runs on the Teensy is set up as a PlatformIO project, as talked about in the build system section. The Teensy runs software that controls robot velocity, position, and communication. The easiest way to explain this is probably from the ground up starting with the code that controls an individual motor.

Everything used to control a motor is in the Motor class. The Motor class constructor is passed the pin numbers that the motor driver and encoders are connected to. It creates an Encoder object to manage reading the motor encoder, and two PID (Proportional Integral Derivative) controller objects to control motor position and velocity. When the init() function is called, the mode of each pin the code will use is set, motor driver is enabled by setting the driver’s standby pin to high, and the PID controllers are enabled. 

PID controllers are a relatively simple and capable way of using feedback (from encoders in this case) to correct for error (in this case the difference between target and actual velocity or position). The PID class used is from the [pid_v1 library](https://github.com/br3ttb/Arduino-PID-Library/). The first PID controller continuously adjusts the power going to the motor to keep it turning at the desired speed (aka the setpoint). When in position control mode, another PID controller sets the speed controller setpoint to move the motor to the desired position. Tuning the controllers was done by setting all the controller coefficients to 0 and then raising the P coefficient until just before the motor started to oscillate. Then the I coefficient is raised until the motor reaches the desired velocity or position without overshooting. The D coefficient was not changed as overshooting did not appear to be a problem.

The motors are coordinated by the MecanumController class. It has methods to control position of velocity such as move forward 1 meter, rotate 90 degrees, or drive sideways at 1 meter per second. These functions are given speeds or distances in the format of forward, sideways, and rotational components. It translates these directions into rotations or rotational velocity targets for each of the motors using some [kinematic equations](https://www.hindawi.com/journals/jr/2018/9373580/).

Finally, the main ROS-motor-control.cpp file pulls everything together. It creates four instances of the Motors class and passes them to an instance of the MecanumController class to control. It also has the code to act as a rosserial node to communicate with the PC, running a loop that constantly checks for new commands from ROS and updates the motors. It also sends position and velocity data back to ROS. See the ROS section for an explanation of rosserial and the topics that can be used to control and read data from the motors.

The code can be compiled to read commands over a serial terminal for debugging. There is a line of code at the beginning of ROS-motor-control.cpp that enables this. A serial terminal to the Teensy can be opened with PlatformIO and clicking the “Monitor” button in the sidebar. Then the speed of each motor can be set by sending a command such as “1.0,0.7,0.5,0”. 

An alternative way to set the speed when testing is using an RC transmitter and receiver. The receiver outputs a PPM (Pulse Position Modulation) signal with a series of pulses corresponding to different channels. The Teensy measures the length of each pulse using the [PulsePosition library](https://www.pjrc.com/teensy/td_libs_PulsePosition.html) and sets the motor speeds accordingly. An example of code to do this is available on the [ROS-motor-control rc-control](https://gitlab.cs.wallawalla.edu/robotics-club/ROS-motor-control/tree/rc-control/) branch.

### Teensy 4.0 Hardware quadrature encoder interface

As mentioned above the Teensy 4.0 has hardware counters that can be configured to read quadrature encoders. This means that a counter somewhere in the microcontroller gets incremented when the encoder turns without any software involvement. This leaves more time for software to do other stuff or potentially allows the microcontroller to run at a lower clock speed and save power. Two alternatives are polling the encoder signals in a loop, and using interrupts to run some code each time the encoder signal changes (this is how the [Encoder library](https://www.pjrc.com/teensy/td_libs_Encoder.html) works).

A library that handles all the hardware encoder reader setup is available here: (Teensy-4.x-Quad-Encoder-Library)[https://github.com/mjs513/Teensy-4.x-Quad-Encoder-Library]. I was able to get this working with three out of four hardware encoder channels, say channels 2,3,4 or 1,2,4, but whenever I tried to read channels 1 and 3 at the same time it would stop working. I don't think this is an issue with the PCB or solder bridging or anything as it was carefully tested. Maybe the Teensy 4.0 we have was damaged or something. I'm not sure why it doesn't work, but the software is set up to use the QuadEncoder library by just commenting some code. For now it uses interrupt based interfaces and works fine because the Teensy is way overpowered for this.

## Basic PID Control example

Example of driving one motor with PID velocity control
Arduino code:

```
// https://www.pjrc.com/teensy/td_libs_Encoder.html
#include <Encoder.h>

Encoder encoder(11,12);
double currentPos = 0;
double previousPos = 0;
float currentError = 0;
float previousError = 0;
double previousTime = 0;

int stepsPerRev = 1435;

float kp = 90;
float ki = 100;
float kd = 5;

float errorIntegral = 0;
float targetSpeed = 0.8;

void setup() {
    Serial.begin(9600);
    Serial.println("Encoder Test:");
    // set up motor pins
    pinMode(1, OUTPUT);
    pinMode(2, OUTPUT);
    pinMode(3, OUTPUT);
    // enable going one direction
    digitalWrite(1, HIGH);
    digitalWrite(2, LOW);
}

void loop() {
    // put your main code here, to run repeatedly:
    previousPos = currentPos;
    currentPos = encoder.read();
    float dPos = (float)(currentPos-previousPos)/stepsPerRev; // revolutions
    
    double currentTime = millis();
    float dT = (currentTime-previousTime)/1000.0; // seconds
    previousTime = currentTime;

    float speed = dPos/dT;
    
    previousError = currentError;
    currentError = speed - targetSpeed;
    
    errorIntegral += currentError * dT;
    float errorDerivative = (currentError - previousError)/dT;
    
    float output = targetSpeed * kp - errorIntegral * ki - errorDerivative * kd;
    writeSpeed(output);
    Serial.println(String(speed) + "," + currentPos + "," + String(errorIntegral));
    if (Serial.available()) {
        Serial.read();
        Serial.println("Reset to zero");
        encoder.write(0);
    }
    delay(10);
}

void writeSpeed(float speed) {
    if (speed > 0) 
    {
        digitalWrite(1, LOW);
        digitalWrite(2, HIGH);
    }
    else {
        digitalWrite(1, HIGH);
        digitalWrite(2, LOW);
    }
    analogWrite(3, constrain(abs(speed),0,255));
}
```