The motors that came with the kit had these specifications:
<details>
<summary>Motor specifications image</summary>
![motor](uploads/c1464a1f83d70741f81577e955b1e512/motor.png)
</details>

The motor has a quadrature encoder connected to the the A and B outputs. By "Wire speed: 360" it means that each phase of the quadrature encoder cycles 360 times per revolution.

For the motor driver, we used [TB6612FNG breakout boards](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide). Each chip can drive two motors at 1A. They use MOSFETs so they are efficient compared to some other motor driver chips like the LN298N. The driver has two inputs to control motor direction and braking (see previous link) and a pwm input to control speed.

To read the encoders and control the motors, the [Teensy 3.2](https://www.pjrc.com/teensy/teensy31.html) has some nice features. It is much faster than an Arduino and supports hardware interrupts on all pins. That means it doesn't have to constantly poll if each encoder output is high or low. The Teensy also runs the PID controls. See the [ROS-motor-driver repo](https://gitlab.cs.wallawalla.edu/robotics-club/ROS-motor-control) for the code. The circuit board schematics and pcb are available [here](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/tree/master/Schematics/motor-driver).