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

The quadrature encoder outputs two square waves, one on the A output and one shifted 90 degrees on the B outputs. Depending on which rising or falling edge comes first, the directing can be determined. In this case each output cycles 360 times per revolution. With a 4x decoder that counts rising and falling edges of each phase, it will count 1440 times per revolution.

For the motor driver, we picked [TB6612FNG breakout boards](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide) because they are readily available and their specifications are a nice fit for the motors. Each chip can drive two motors. [Specifications](sparkfun.com/datasheets/Robotics/TB6612FNG.pdf):

- Power supply voltage: 2.5V-13.5V recommended , 15V max
- Output current on both channels: 0.9A max continuous, 3.2A max pulse
- Output current on only 1 channel: 1.2A max continuous, 3.2A max pulse
- Logic supply voltage (VCC): 3.3V-5V recommended, 6V max
- Max switching frequency: 100kHz

They use MOSFETs so they are efficient compared to some other motor driver chips like the popular LN298N that have a large voltage drop from supply to motor. For each of the two motors it can drive, the driver has two inputs to control motor direction and braking (see previous link) and a PWM input to control speed.

To read the encoders and control the motors, the [Teensy 3.2](https://www.pjrc.com/teensy/teensy31.html) has some nice features. It has a 32bit processor running at 72mHz, compared to most Arduinos which have 8 bit processors running at 16mHz. The Teensy also supports hardware interrupts on all pins, making it more useful for reading encoders. Hardware interrupts mean it doesn't have to constantly poll if each encoder output is high or low. The [PJRC Encoder library](https://www.pjrc.com/teensy/td_libs_Encoder.html) supports doing this and has good documentation on how quadrature encoders work.

Once the parts were selected, the circuit was designed in KiCAD. The design is fairly simple because we are using breakout boards instead of surface mount chips. For the most part, it didn't matter which pins to connect the drivers to on the Teensy. One exception is that all the driver PWM inputs were connected to pins that shared the same [PWM timer](https://www.pjrc.com/teensy/td_pulse.html#frequency). This way, changing the PWM frequency for one motor would change it for all of them. Finally, several decoupling capacitors were added to help prevent any voltage spikes caused by the motors.

![driver-schematic](uploads/79753d1f227a100c9d85e5e8154c8c5e/driver-schematic.png)

After the schematic was made, we made the PCB layout and had it fabricated by [JLCPCB](https://jlcpcb.com/). SparkFun has a good basic [tutorial on how to use KiCAD](https://learn.sparkfun.com/tutorials/beginners-guide-to-kicad/introduction). Beyond what is covered in the tutorial, I used an [online trace width calculator](https://www.4pcb.com/trace-width-calculator.html) to make sure the traces could handle the current. Trace widths are set by assigning classes to nets in KiCAD under File > Board Setup > Design Rules > Net Classes. I also created new symbols for the T6612 breakout boards and motor connectors using the Symbol Editor, and made footprints for them in the Footprint Editor using the footprint wizard. 

<details>
<summary>PCB design</summary>
![driver-PCB](uploads/b36ed0409e313358fca0b60984215536/driver-PCB.png)
</details>

The circuit board schematics and pcb are available [here](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/tree/master/Schematics/motor-driver).

## Driver software

The Teensy runs software that controls motor speed, motor position, and communication. The first main part of it is the Motor class, which has everything needed to control one motor. The main ROS-motor-control.cpp file creates four instances of this class to coordinate all four motors. It also has the code to act as a rosserial node to communicate with the PC.

The motor class constructor takes pin numbers for all the connected motor and encoders.

The Teensy runs PID control loops to keep the motor running at the desired speed. See the [ROS-motor-driver repo](https://gitlab.cs.wallawalla.edu/robotics-club/ROS-motor-control) for the code. 


<details>
<summary>Example of driving one motor with PID control</summary>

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

</details>