[ROS](http://wiki.ros.org/) is an open-source operating system and a software framework for robots. ROS performs like an expected operating system and provides many tools and libraries for developing the robot that is wanted. ROS has many useful tutorials that can be used to start working on a robot. Here below is some of the tutorials used for this project.

## How ROS is set up

ROS is installed on the docker image we use or can be installed manually on Ubuntu. See [Docker](Docker) or [Setup](Setup).

The `ROS` folder of this repository is a [catkin workspace](http://wiki.ros.org/catkin/workspaces) (many tutorials use the name catkin_ws instead of ROS). Catkin is a tool like cmake used to build everything in the workspace. Packages are put or created in the `ROS/src` folder. Packages contain the code defines topics and nodes. Everything in the workspace can be built by running `catkin_make`. If that doesn't work, you might need to source (run) the ROS setup file. See the [Create a ROS Workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment#Create_a_ROS_Workspace) and [Creating a ROS Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage) tutorials for how to do all these steps.

## Packages

- rover_core - Our package.
- [IntelRealsense](https://github.com/IntelRealSense/realsense-ros) - Connects to the T265 camera. Says it supports ROS Kinetic but seems to work on Melodic.
- [rosserial](https://github.com/ros-drivers/rosserial) - Connects to any nodes running on microcontrollers over USB.

## Startup

todo: talk about roslaunch

## Nodes

*  navigation
*  realsense: provided by the realsense-ros package
*  wheels

## Topics

*  wheel_velocity
    *  Publisher: navigation
    *  Subscriber: wheels
    *  Message type: `std_msgs/String` of 4 velocities in revolutions/s separated by commas. Example: "1.0,3.4,0.9,3.2"
    *  Description: Set the target velocity of each of the robot's wheels
*  wheel_position
    *  Publisher: wheels
    *  Subscriber: navigation
    *  Message type: `std_msgs/String` of 4 positions in revolutions since start separated by commas. Example: "10,120,400,40"
    *  Description: Read how many rotations each of the robot's wheels have made

## Tutorials

### [Servo Controller](http://wiki.ros.org/rosserial_arduino/Tutorials/Servo%20Controller)


### [Publisher and Subscriber Node](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)