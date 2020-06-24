The [RealSense T265](https://www.intelrealsense.com/tracking-camera-t265/) is used as the eyes for our rover. This camera has many great features that are a good match for this rover. The camera is equipped with SLAM, which stands for Simultaneous Localization and Mapping. SLAM is used to create a map of where the rover is while simultaneously tracking the position. One great feature is that SLAM creates a 3D map of the area with objects that are detected. This can be used to drive around while avoiding the objects. Intel provides a [RealSense ROS]( https://github.com/IntelRealSense/realsense-ros) package on their GitHub repository that can be used for projects.

## StartUp
To start the Realsense T265 camera node in ROS use:\
`roslaunch realsense2_camera rs_t265.launch`

## AprilTags
[AprilTags](https://april.eecs.umich.edu/software/apriltag) are used for object detection (such as the charging station) for the rover. These tags were created by the April Robotics Laboratory at the University of Michigan (APRIL Robotics Laboratory 2010). AprilTags are a type of two-dimensional barcode used for localization. They are encoded with small bits of data which is useful for detecting them easier and from a longer range. AprilTags are also great for finding a 3D position with respect to the camera. There are many different types of tags which are divided into families. In each family, there are many different forms of the tag marked by an ID number. The April Robotics Laboratory provides pre-generated AprilTags of different families with different IDs.

For the rover, the AprilTag family “Tag36h11” is used for detection. The charging station will have a tag from this family with the ID number 33. The RealSense camera is set up to detect this tag and provide the position so the rover can drive to it and charge itself. 

To detect additional objects, AprilTags from the same family with a different ID can be used.

[AprilRobotics](https://github.com/AprilRobotics/apriltag) has a GitHub repository provided for many pre-generated tags and more information.

The official repository is listed above, but for our rover we used a different repository. The ROS package used for this is called [apriltag](https://pypi.org/project/apriltag/) which was used with the [Swatbotics](https://github.com/swatbotics/apriltag) repository. In a terminal type `pip install apriltag` to install the package.

## Topics Description
Fisheye1 is left camera.\
Fisheye2 is right camera.

-  /camera/fisheye(1,2)/image_raw
    -  Message Type: `sensor_msgs/Image` - [link](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)
    *  Description: Provides the data needed to retrieve the image from the camera. 

*  /camera/fisheye(1,2)/camera_info
    *  Message Type: `sensor_msgs/CameraInfo` - [link](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)
    *  Description: Provides the data need to retireve the intrinsics from the camera and other information.


