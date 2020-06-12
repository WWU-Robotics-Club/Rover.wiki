The goal of the build system is to make programming the robot as easy as possible. It allows code changes to be tested without having to worry about breaking things and allows automatic code deployment to the rover. This project's build system is based on the Continuous Integration (CI) and Continuous Delivery (CD) concepts. There are no large updates. Instead, everything is updated incrementally and put into production (on the robot) as soon as possible.

The entire process is managed by GitLab. GitLab markets themselves as a "complete DevOps platform" and a "complete CI/CD toolchain in a single application." The Computer Science Department provides a GitLab server for students to use for free. We use it to host our source code, track issues, host documentation, and manage CI/CD. One alternative to GitLab is GitHub combined with a Travis CI or Jenkins build server. Travis CI is expensive and Jenkins setup was a huge time sink so we went with GitLab.

This image shows the general CI/CD process:

![build-system](uploads/c677e8bbe5bca6226af654e241feab6c/build-system.jpg)

After pushing a change to the git repository on GitLab, it will run any pipelines/jobs defined in the [gitlab-ci.yml](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/blob/master/.gitlab-ci.yml) file ([documentation](https://docs.gitlab.com/ee/ci/yaml/)). Each job in a stage must complete (unless it has the allow_failure parameter) before the next stage starts. 

The first stage is Analysis which checks that the code is formatted nicely and doesn't have any obvious problems like an undeclared variable being used. Next, the Build stage compiles all the code and makes sure there aren't any compiler errors. Then the Test stage will run any unit tests on the code and make sure the changes didn't break anything. Finally, the Deploy stage copies the code to the robot and starts it.

GitLab has a feature that allows jobs to be run on different computers, or “runners.” Which runner the jobs run on is determined by the tags they have. The CS department provides a runner with the "docker" tag and is a [docker executor](https://docs.gitlab.com/runner/executors/docker.html), meaning all the commands run in it are done in a docker container. The docker image it uses is set by the `image:` line at the top of the gitlab-ci.yml file. In this case, it uses an image hosted on GitLab's [container registry](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/container_registry) and currently needs to be [manually updated](Build-system#updating-the-gitlab-docker-image) because docker-in-docker is disabled on the CS department runner and would be fairly time consuming for the rover runner to upload.

The GitLab runner on the rover has the "rover_remote" tag and uses a [shell executor](https://docs.gitlab.com/runner/executors/shell.html), meaning it runs all its commands in a shell terminal. The two main things the rover runner needs to do when updating are rebuild/restart its docker image(s) and program any microcontrollers. The docker configuration handles which containers to start and what scripts to run when they start. See the [ROS page](ROS) for how the ROS startup works.

The benefit of doing everything with docker containers is that development can be done in a near identical clone of the software environment on the robot. See the page on [Docker](Docker) for more information on how to use it.

## Microcontroller programming

Arduino programming is done with [PlatformIO](https://docs.platformio.org/en/latest/) because it is easy to use from the command line and automates a lot of setup. Any Arduino code can be ported to PlatformIO by changing the folder structure a little and adding a platformio.ini file. See the [motor controller repo](https://gitlab.cs.wallawalla.edu/robotics-club/ROS-motor-control) for an example. From the command line the code can be compiled and uploaded by installing PlatformIO and running `platformio run --target upload`. It also supports easy [unit testing](https://docs.platformio.org/en/latest/plus/unit-testing.html), even on a host machine.

To upload to Teensy from command line using the Arduino tools would require installing the [Arduino CLI](https://github.com/arduino/arduino-cli), [gcc packages](pjrc.com/teensy/gcc.html), and setting up [Make](https://github.com/PaulStoffregen/cores/blob/master/teensy3/Makefile), and the [Teensyloader CLI](https://www.pjrc.com/teensy/loader_cli.html). Unit testing would be even more work to set up.

**Troubleshooting:**

- Potentially helpful for PlatformIO USB related errors on windows: https://forum.pjrc.com/threads/40632?p=126667&viewfull=1#post126667
- Linux USB errors. Most are caused by permissions issues. Some of this stuff is done in the install.sh script.
    - Shouldn't be needed with PlatformIO but try installing the teensy udev rules from here: https://www.pjrc.com/teensy/td_download.html
    - Try the steps in the Arduino Linux setup section: https://www.arduino.cc/en/Guide/Linux#toc6
    - If using a virtual machine, you will have to give it access to USB ports. View available usb devices with `lsusb`

## Updating the GitLab docker image

The docker [container registry](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/container_registry) image should be updated when changes are made to the dockerfile.

1. `docker login gitlab.cs.wallawalla.edu:5050`
2. `docker build -t gitlab.cs.wallawalla.edu:5050/robotics-club/rover .`
3. `docker push gitlab.cs.wallawalla.edu:5050/robotics-club/rover`