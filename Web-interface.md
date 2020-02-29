One of the stretch goals for this project is to create a web interface. Besides the many features we could add for human interaction with a web page, it would be useful to testing on the robot and manually driving it without a dedicated remote control. There are several existing projects that could help us make this. A ROS package called [rosbridge](https://wiki.ros.org/rosbridge_suite/Tutorials/RunningRosbridge) allows accessing ROS topics over web sockets. rosbridge can be connected to from a web page using the [roslibjs](https://wiki.ros.org/roslibjs/Tutorials/BasicRosFunctionality) javascript library. This is simple to set up for testing on the robot's PC, but the challenge is allowing other computers to access the web page and making it secure so unauthorized users can't hijack the robot.

Here is one way of doing this: Using docker-compose, we can easily start a web server that runs on the rover. The web server and rosbridge can be secured using a self-signed certificate, which will cause warnings in the browser, but still be secure. The web server would have a login system to only give authorized users access. Because the rover is connected to the university network it would be inaccessible to the outside world. The robot would have dynamic DNS set up to point a domain name to its local IP. Anyone who puts goes to that domain name (like robot.example.com) and is on the university network would be able to view the website.

## Node.js

Runs everything in the `node` folder in a docker container made from the official Node.js image. Their setup instructions are [available on GitHub](https://github.com/nodejs/docker-node#how-to-use-this-image).

docker-compose mounts a volume so everything in the `node` folder is available in the container in the `/home/node/app` folder. NodeJS or npm depend on the libssl-dev package which conflicts with the libssl1.0-dev package ROS uses so you have to do all your nodejs/npm stuff in the docker container. Get a sh terminal to the container by running `sudo docker-compose run webserver sh`.

Package created with `npm init`

https://www.digitalocean.com/community/tutorials/how-to-build-a-node-js-application-with-docker

## nginx

https://www.digitalocean.com/community/tutorials/how-to-secure-a-containerized-node-js-application-with-nginx-let-s-encrypt-and-docker-compose

## firewall

`sudo ufw enable`
`sudo ufw allow 8080`
