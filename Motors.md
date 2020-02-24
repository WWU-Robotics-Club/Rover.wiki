The encoder motors that came with the kit had these specifications:
<details>
<summary>Encoder motor specifications</summary>
![motor](uploads/c1464a1f83d70741f81577e955b1e512/motor.png)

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
    - Supply power: 5V
</details>

The motor has a quadrature encoder connected to the the A and B outputs. By "Wire speed: 360" it means that each phase of the quadrature encoder cycles 360 times per revolution.

For the motor driver, we used [TB6612FNG breakout boards](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide). Each chip can drive two motors at 1A. They use MOSFETs so they are efficient compared to some other motor driver chips like the LN298N. The driver has two inputs to control motor direction and braking (see previous link) and a pwm input to control speed.

To read the encoders and control the motors, the [Teensy 3.2](https://www.pjrc.com/teensy/teensy31.html) has some nice features. It is much faster than an Arduino and supports hardware interrupts on all pins. That means it doesn't have to constantly poll if each encoder output is high or low. The [PJRC Encoder library](https://www.pjrc.com/teensy/td_libs_Encoder.html) supports doing this and has good documentation on how quadrature encoders work. The Teensy also runs the PID controls. See the [ROS-motor-driver repo](https://gitlab.cs.wallawalla.edu/robotics-club/ROS-motor-control) for the code. 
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

The circuit board schematics and pcb are available [here](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/tree/master/Schematics/motor-driver).