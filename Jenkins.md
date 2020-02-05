Todo: decide what to do with this page. We switched away from Jenkins to GitLab.

## Jenkins setup
1. Run these commands:
```
# https://pkg.jenkins.io/debian-stable/
# Install java
sudo apt -y install default-jre
# Add the jenkins package repository
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
# https://stackoverflow.com/questions/3557037
SOURCE_NAME="deb https://pkg.jenkins.io/debian-stable binary/"
FILE_PATH="/etc/apt/sources.list"
sudo grep -qxF "$SOURCE_NAME" "$FILE_PATH" || echo "$SOURCE_NAME" | sudo tee --append "$FILE_PATH"
# install jenkins
sudo apt-get -y update
sudo apt-get -y install jenkins
```
2. Navigate to localhost:8080 and follow the instructions there. The default setup works fine.
3. Optional: set up dynamic dns. This is how to set it up to route a domain to your local ip. First enable dynamic dns for your domain and add an A record for dynamic dns to modify.
4. Install ddclient `sudo apt-get install ddclient -y`
5. Enter the configuration if you know it ([namecheap's example](https://www.namecheap.com/support/knowledgebase/article.aspx/583/11/how-do-i-configure-ddclient)). Guess if you don't know.
6. Edit the configuration file `sudo nano /etc/ddclient.conf`. Edit most fields to match instructions from your dns provider, there are a lot of tutorials for this so I'll skip that. To make it use the local ip, the "use" line should be `use if, if=wlp1s0` or similar. This makes check the wifi interface's ip instead of getting the public ip by asking some website. View available interfaces with the `ifconfig` command.
7. Restart ddclient `sudo /etc/init.d/ddclient restart`
8. Hopefully you should be able to access jenkins at your.domain.com:8080 or similar when you are on the same network.

## Automatic Builds

Jenkins can be configured to run a build when a commit is pushed to github or pull requests are made. I didn't get this working fully but there are tutorials on this. To get github webhooks to a PC not publicly accessible, you can use a service like https://smee.io/ . Create a channel there, make that the github webhook destination, and run smee on the local machine.
Installation:
```
sudo apt-get install nodejs-dev node-gyp libssl1.0-dev
sudo apt-get install npm
sudo npm install -g smee-client
```
Start smee:
`smee --url https://smee.io/yourchannelhere --path /github-webhook/ --port 8080`