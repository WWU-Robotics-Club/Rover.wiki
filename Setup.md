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

## Jenkins setup
1. Run the `jenkins-setup.sh` script
2. Navigate to localhost:8080 and follow the instructions there. The default setup works fine.
3. Optional: set up dynamic dns. This is how to set it up to route a domain to your local ip. First enable dynamic dns for your domain and add an A record for dynamic dns to modify.
4. Install ddclient `sudo apt-get install ddclient -y`
5. Enter the configuration if you know it ([namecheap's example](https://www.namecheap.com/support/knowledgebase/article.aspx/583/11/how-do-i-configure-ddclient)). Guess if you don't know.
6. Edit the configuration file `sudo nano /etc/ddclient.conf`. Edit most fields to match instructions from your dns provider, there are a lot of tutorials for this so I'll skip that. To make it use the local ip, the "use" line should be `use if, if=wlp1s0` or similar. This makes check the wifi interface's ip instead of getting the public ip by asking some website. View available interfaces with the `ifconfig` command.
7. Restart ddclient `sudo /etc/init.d/ddclient restart`
8. Hopefully you should be able to access jenkins at your.domain.com:8080 or similar when you are on the same network.

## Useful software tools
* git GUI such as [SmartGit](https://www.syntevo.com/smartgit/download/) or [GitKraken](https://www.gitkraken.com/download)
    - or just install [git](https://git-scm.com/downloads)