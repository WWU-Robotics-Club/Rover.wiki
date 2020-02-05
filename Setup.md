## Project Setup

1. Install Ubuntu 18.04.2 LTS: https://www.ubuntu.com/download/desktop  There are several ways to do this:
    - [Install in a virtual machine](https://itsfoss.com/install-linux-in-virtualbox/). Lets Ubuntu and windows run at the same time. Runs slower and can be hard to get drivers working.
    - [Install on bootable USB drive](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows#0). Useful because you can switch between computers. Requires a fast USB drive.
    - [Boot from USB drive in virtual machine](https://www.howtogeek.com/187721/how-to-boot-from-a-usb-drive-in-virtualbox/). Combination of the previous 2.
    - [Dual boot](https://itsfoss.com/install-ubuntu-1404-dual-boot-mode-windows-8-81-uefi/). Windows and Ubuntu installed on the same drive.
    - [Install ROS in a Docker container](http://wiki.ros.org/docker/Tutorials/Docker). Might be useful if you already have Ubuntu.
2. Install git `sudo apt install git`
3. Clone this repository `git clone https://github.com/WWU-Robotics-Club/Rover.git`
4. Run the installation script `cd Rover && install.sh`
    - Installs ROS Melodic: http://wiki.ros.org/melodic/Installation/Ubuntu
    - Installs Arduino IDE: https://www.arduino.cc/en/guide/linux
    - Installs Teensyduino (have to manually click through installer): https://www.pjrc.com/teensy/td_download.html
5. Install rosserial arduino library http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup
6. Install the "PID" library by Brett Beauregard in the Arduino IDE by going to Sketch > Include Library > Manage Libraries...

## Useful software tools
* git GUI such as [SmartGit](https://www.syntevo.com/smartgit/download/) or [GitKraken](https://www.gitkraken.com/download)
    - or just install [git](https://git-scm.com/downloads)

## Rover PC Setup

1. [Install docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-convenience-script)
2. [Install docker compose](https://docs.docker.com/compose/install/)
3. [Install the GitLab runner](https://docs.gitlab.com/runner/install/linux-repository.html)
4. [Register the runner](https://docs.gitlab.com/runner/install/linux-repository.html) as a shell executor and give it the rover_remote tag. Be sure to give it docker permissions. [Another page on registering a runner](https://docs.gitlab.com/runner/register/index.html). Get the url and token from the repository Settings > CI/CD > Runners page.