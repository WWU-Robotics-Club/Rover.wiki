## Updating the GitLab docker image

1. `docker login gitlab.cs.wallawalla.edu:5050`
2. `docker build -t gitlab.cs.wallawalla.edu:5050/robotics-club/rover .`
3. `docker push gitlab.cs.wallawalla.edu:5050/robotics-club/rover`