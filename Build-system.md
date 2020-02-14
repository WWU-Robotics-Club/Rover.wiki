This project's build system is based on the Continuous Integration and Continuous Delivery concepts. There are no large updates. Everything is updated incrementally and put into production (on the robot) as soon as possible.
This image shows the general process:

![build-system](uploads/16cf56cdbea2ed6ecc1671adc9464c78/build-system.png)

## Updating the GitLab docker image

1. `docker login gitlab.cs.wallawalla.edu:5050`
2. `docker build -t gitlab.cs.wallawalla.edu:5050/robotics-club/rover .`
3. `docker push gitlab.cs.wallawalla.edu:5050/robotics-club/rover`