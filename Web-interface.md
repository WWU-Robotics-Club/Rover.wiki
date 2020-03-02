One of the stretch goals for this project is to create a web interface. Besides the many features we could add for human interaction with a web page, it would be useful to testing on the robot and manually driving it without a dedicated remote control. There are several existing projects that could help us make this. A ROS package called [rosbridge](https://wiki.ros.org/rosbridge_suite/Tutorials/RunningRosbridge) allows accessing ROS topics over web sockets. rosbridge can be connected to from a web page using the [roslibjs](https://wiki.ros.org/roslibjs/Tutorials/BasicRosFunctionality) javascript library. This is simple to set up for testing on the robot's PC, but the challenge is allowing other computers to access the web page and making it secure so unauthorized users can't hijack the robot.

Here is one way of doing this: Using docker-compose, we can easily start a web server that runs on the rover. The web server and rosbridge can be secured using a self-signed certificate, which will cause warnings in the browser, but still be secure. The web server would have a login system to only give authorized users access. Because the rover is connected to the university network it would be inaccessible to the outside world. The robot would have dynamic DNS set up to point a domain name to its local IP. Anyone who puts goes to that domain name (like robot.example.com) and is on the university network would be able to view the website.

## Node.js

Everything in the `node` folder is run in a docker container made from the official Node.js image. Their setup instructions are [available on GitHub](https://github.com/nodejs/docker-node#how-to-use-this-image). docker-compose mounts a volume so everything in the `node` folder is available in the container in the `/home/node/app` folder.

The Node.js package setup was done following [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-build-a-node-js-application-with-docker). If you need to run npm commands, start the nodejs container and get a terminal to it by running `sudo docker-compose run nodejs sh`. npm and ROS conflict so you have to do all your npm stuff in the docker container.

The key functions of node.js:

* Host the website that allows interacting with the robot.
* Hosts a [websocket](https://github.com/websockets/ws) server that functions as a relay to rosbridge in the ROS container. Maybe use this to require a login to connect to the websocket. See [example websocket server with authentication](https://github.com/websockets/ws/blob/master/examples/express-session-parse/index.js).

[webviz.io](https://webviz.io) provides a ROS viewer that can display ROS topics and image streams. Access it at https://webviz.io/app/?rosbridge-websocket-url=wss://localhost/ws after changing `wss://localhost/ws` to whatever your ROS websocket url is.

## nginx

nginx is a webserver that relays requests to Node.js and handles ssl encryption. Key functions:

* Handle ssl connections
* Redirect http and ws (port 80) to https and wss (port 433) respectively
* Relay https requests to http://nodejs:8080
* Relay websocket requests to wss://<hostname>/ws to http://nodejs:8081

It uses a self-signed certificate, which is not ideal because it causes browsers to show a warning but provides fairly good security. It also doesn't check what the host domain is so the website can be accessed by IP, any domain that points to its IP, or locally by going to localhost or 127.0.0.1. Many things about this aren't ideal but it works ok. [DigitalOcean provides a tutorial](https://www.digitalocean.com/community/tutorials/how-to-secure-a-containerized-node-js-application-with-nginx-let-s-encrypt-and-docker-compose) that was partially followed when setting this up that shows how to properly host a website with docker and nodejs. Using [certbot](https://certbot.eff.org/) to get a real certificate for a website on a local IP might be possible using a DNS authentication method if you DNS provider has a [certbot plugin](https://certbot.eff.org/docs/using.html#dns-plugins). The self-signed certificate nginx uses in this project is generated with openssl by running the generate-cert.sh script. It was set up following [this tutorial](https://medium.com/@oliver.zampieri/self-signed-ssl-reverse-proxy-with-docker-dbfc78c05b41).

## firewall

Be careful because mapping ports with docker seems to overrule the default ufw firewall rules. This is convenient in production but is something to be aware of when developing.  More information [here](https://askubuntu.com/questions/652556).
