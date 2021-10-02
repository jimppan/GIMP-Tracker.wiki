# Foreword

Since i'm not too interested in hosting a public service for this application, you are going to have to install and host it yourself if you're interested in using this application.

I will only be showing the installation process for windows

# Prerequisites
Install these before you start the installation process.

- GIT [https://git-scm.com/downloads](https://git-scm.com/downloads)
- Node [https://nodejs.org/en/](https://nodejs.org/en/)

# Installation

## First of all
* Create a new folder anywhere you'd like, this is where we will be downloading every part of this project.
* Open up the command line in this folder, an easy way of doing this is by simply clicking the path field in windows explorer and typing 'cmd' and press enter.
![How to open CMD from windows explorer](https://i.imgur.com/LT6UwEe.png)
* With the command line open, type the following commands to download the required applications:
> 1. `git clone https://github.com/Rachnus/osrs-gimp-tracker-frontend.git`
> 2. `git clone https://github.com/Rachnus/osrs-gimp-tracker-backend.git`


## Grabbing the assets

Assets required for the frontend are compiled into a .zip file here [https://github.com/Rachnus/osrs-gimp-tracker-frontend/releases/tag/assets-v1.0](https://github.com/Rachnus/osrs-gimp-tracker-frontend/releases/tag/assets-v1.0)
Download the `img.zip` and extract the contents into `public` folder inside `osrs-gimp-tracker-frontend`

The folder structure should look like this:
> * osrs-gimp-tracker-frontend/public/img/map
> * osrs-gimp-tracker-frontend/public/img/world
> * osrs-gimp-tracker-frontend/public/img/ui
> * osrs-gimp-tracker-frontend/public/img/items

## Starting the back-end & front-end


### Front-End
1. First install http-server by opening the command line (cmd) and typing the following command `npm install --global http-server`
2. Take a look inside `osrs-gimp-tracker-frontend\public\config.js` and change the CONFIG_BACKEND_URL to point to the back-end you want to communicate with
3. Take a look inside the `start_http_server.bat` folder incase you would want to change the port, or launch the server with any other commands, list of commands can be found here [https://www.npmjs.com/package/http-server](https://www.npmjs.com/package/http-server)
4. (Optional) If you really care about security, you could enable TLS/SSL, theres instructions [here](https://www.npmjs.com/package/http-server) on how to do it, but theres nothing of value being sent between the front end and backend really..
5. Double click the `start_http_server.bat` to launch the front end

![](https://i.imgur.com/aclrIRD.png)

### Back-End
1. Take a look inside `osrs-gimp-tracker-backend\config.js` and change the password to something appropriate, something that only you and your users would know, you could also change the port to something else if you wish, only do so if you know what you're doing however.
2. Launch it by opening the `osrs-gimp-tracker-backend` folder in the command line, and type `node .` If you see `Listening at http://localhost:<port>` then it should be working


## Portforwarding

If you followed the steps above and everything seems to be fine, but for some reason users cannot connect to your website. Then its most likely an issue with your ports, and you would need to forward the ports for the backend and frontend (port 5000 and 3000 by default)

I cannot guide you through this as its different for everyone since we do not all have the same modem, but I suggest you look it up how to do it for your own modem.


