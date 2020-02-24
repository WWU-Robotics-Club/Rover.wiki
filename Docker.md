[Docker](https://www.docker.com/) is a way of creating containers that act kind of like virtual machines. They are useful because you can create one configuration and run it on any machine. For example, the GitLab servers run tests in a container that is identical to the one that is run on the actual robot.

The configuration is stored in a file named [Dockerfile](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/blob/master/Dockerfile) and is more or less just an install script. The most important thing to note that it is built on top of [a docker image with ROS already installed](https://hub.docker.com/r/osrf/ros/). That shortens the dockerfile significantly.

There are a lot of parameters that can be used to start a docker container, especially when multiple containers are running. We use [docker compose](https://docs.docker.com/compose/) to manage this. All the parameters are stored in [docker-compose.yml](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/blob/caleb/docker-compose.yml). This handles stuff like which ports are passed through and what USB ports the container will have access to. Starting everything is as simple as running `docker-compose up`.

Some useful docker commands:

[Updating the GitLab docker image](Build-system#updating-the-gitlab-docker-image)

Misc:
```
# create the docker image
sudo docker image build -t rover:1.0 .
# create the docker container
sudo docker container create --name dockertest rover:1.0
# start the container
sudo docker run -it --name dockertest rover:1.0
# list running containers
sudo docker ps
# get interactive bash terminal
sudo docker exec –it dockertest /bin/bash
# or
sudo docker attach dockertest
# kill the docker container
sudo docker container rm --force dockertest
```