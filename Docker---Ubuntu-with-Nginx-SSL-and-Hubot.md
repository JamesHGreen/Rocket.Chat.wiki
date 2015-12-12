# RocketChat Deployment Guide
## Docker-Ubuntu 14.04 (64 bit) VPS with Nginx SSL and Hubot
By [McLaren](https://github.com/MuhClaren)  
  
### Introduction:
This guide will walk you through installation and configuration of a Docker based Rocket Chat instance on Ubuntu 14.04 (64 bit) VPS, using Nginx as a reverse SSL proxy, Hubot chatbot, and necessary scripts for automatic restart and crash recovery.   
  
For people new to docker here's a quick primer: Docker is a program to allow other programs and their dependencies to be run in a type of virtual container. Using this deployment guide, you do not need to download any of the rocket chat program files manually whatsoever. Docker will get everything that is needed for Rocket Chat to run. If you follow this guide closely, it provides everything from start to finish needed to install, create, and run your own Rocket Chat web instance.  
  
  
### What we'll cover in this guide:
1. Securing the server: Firewall basics (optional)
2. Securing the server: Fail2Ban IDS (optional)
3. Installing Docker and Docker-Compose
4. Editing the hosts file
5. Installing Nginx SSL Reverse Proxy
6. Creating docker-compose.yml
7. Automatic start-up, and crash recovery
8. Reboot & Status check
9. Registering & Configuring Hubot, the chat robot
10. FAQ & Troubleshooting
11. TODO
12. Known Issues  
  
  
### Prerequisites:
This guide is written assuming that you're starting with:  
* a clean new installation of Ubuntu 14.04 (64 bit)
* properly configured DNS that resolves requests to your domain name
* basic knowledge of how to connect to a linux host via SSH, and how to use the terminal for entering commands
  
It is recommended to **first install and test your rocket chat deployment** before adding or changing the server role(s). In other words, lets get Rocket Chat working properly before you add other stuff, like an email server, etc.  
  
  
### 1. Securing the server: Firewall basics (optional, recommended)
First, make sure UFW (Uncomplicated Fire Wall) is installed. It should be installed by default in Ubuntu, but if it’s not, you can install the package using apt-get. **IMPORTANT:** We're going to add a firewall rule to permit your SSH connection on port 22/tcp. That is the default SSH port. If you have changed it to something else, you must modify the rule below to reflect your required port number. Failure to do so will break your SSH connection and lock you out of the server as soon as you enable the firewall! 

**Confirm UFW is installed:**  
`sudo apt-get install ufw`  
  
**Set the default access rules:**  
`sudo ufw default deny incoming`  
`sudo ufw default allow outgoing`  
  
**Set the service rules (SSH / HTTP / HTTPS):**  
`sudo ufw allow 22/tcp`  
`sudo ufw allow 3000/tcp` (This is only needed for troubleshooting and can be skipped for now)
`sudo ufw allow 443/tcp`  
  
**Enable the firewall:**  
`sudo ufw enable`  
  
**Check the Firewall status:**  
`sudo ufw status`  
  
[![ufw status](https://www.imageforge.us/images/fd7844735e2885b5cbdcbc39c9950821.png)](https://www.imageforge.us/image/60KDL)  
  
**If you ever add or delete rules you should reload the firewall:**  
`sudo ufw reload`  
  
**If you ever need to turn off the firewall:**  
`sudo ufw disable`  
  
### 2. Securing the server: Fail2ban (optional, recommended)
Fail2ban is an intrusion prevention software framework which protects computer servers from brute-force attacks.   
  
**Install:**  
`sudo apt-get update`  
`sudo apt-get install fail2ban`  
  
Press **Y** when prompted to proceed with the install.  
  
  
### 3. Installing Docker and Docker-Compose
Some VPS providers, such as OVH and others, provide pre-made images of Docker and Ubuntu 14.04 (64 bit) Server available for installation on your VPS when you set it up. I'm using the OVH "Docker ubuntu 14.04 server" image. If you don't have any pre-made images available, that's OK, you can install docker and docker-compose manually.  
  
**If you didn't use a pre-made Docker-OS, install Docker:**  
https://docs.docker.com/linux/step_one/
  
**Install Docker-Compose version 1.4.2 (64 bit) via cURL**  
```
sudo curl -L https://github.com/docker/compose/releases/download/1.4.2/docker-compose-Linux-x86_64 > /usr/local/bin/docker-compose
```    
  
**Set the executable permissions:**  
`sudo chmod +x /usr/local/bin/docker-compose`  
  
Note: If you get a "Permission denied" error, your `/usr/local/bin` directory probably isn't writable and you'll need to install Compose as the superuser. Run `sudo -i`, then the two commands above, then `exit`. (credit: docker compose docs)  

Note: We're using version 1.4.2 for this guide. If you wish to try a newer version, you will need to edit the cURL command to reflect the alternate version number.   
  
**Confirm docker-compose is properly installed:**  
`sudo docker-compose --version`  
  
[![docker-compose --version](https://www.imageforge.us/images/6e4edc088bb154065d8f11c584ccd108.png)](https://www.imageforge.us/image/60WFX)  
  
### 4. Editing the hosts file  
In order for our chat app to properly function, we need to change our hosts file by editing the IP address for our hostname, mapping it to the local address. This file will probably have two entries.  One will map the IP 127.0.0.1 to localhost, the other will map your publicly routable IP to your hostname.  
  
Our original hosts file looked like this:  
  
[![/etc/hosts before](https://www.imageforge.us/images/839e0cbd0fd33a3ad532bd58aa6d47ff.png)](https://www.imageforge.us/image/60Czd)  
  
We need to change our publicly routed IP (165.114.165.21) to the local address. Your IP may be either public or private, and will be different than mine shown in the example. The important part is to change it from whatever it is, to the local address. Leave the line containing localhost undisturbed.  
  
**Edit the hosts file:**  
`sudo nano /etc/hosts`  
  
[![/etc/hosts after](https://www.imageforge.us/images/07be886857616599fa0068a696f53fa4.png)](https://www.imageforge.us/image/60SxI)  
  
**Save and Exit:**  
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename.  
  
### 5. Installing Nginx SSL Reverse Proxy
NGINX (pronounced "Engine X") is a reverse proxy server that is installed in a server network. Typically, reverse proxies are used in front of web servers. In this case, we're installing nginx in front of the Rocket Chat docker instance. Nginx can act as SSL acceleration software and offload the web servers by caching static content, such as images, css, js, static html pages, and can optimize and compress the content to speed up the load time.  
  
**First, we install Nginx:**  
`sudo apt-get install nginx`  

#### 5a. Using a commercial SSL cert:  
We'll install your commercial SSL cert by simply copy / pasting it into the appropriate files. If you haven't yet purchased one, you will first need to generate a CSR (Certificate Signing Request), which is outside the scope of this tutorial, however, any good SSL vendor will have detailed instructions on how to generate a CSR using openSSL. If you want to use a self-signed SSL cert instead, skip this part and continue at "Self-Signed SSL" below.  
  
**Install the private key (created when you generated the CSR):**  
`sudo nano /etc/nginx/certificate.key`  
  
Open the private key and Copy the entire private key text-block from the file that was generated when you created the CSR. Right click on the terminal window and select paste to paste it into nano.

**Save and Exit:**  
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename. 

**Install the SSL certificate (note that this goes in certificate._crt_, not ._key_):**  
`sudo nano /etc/nginx/certificate.crt`  

Open the SSL Certificate provided by the SSL vendor (will probably have a .crt or .pem extension) and copy the entire text-block. Right click on the terminal window and select paste to paste it into nano.
  
**Save and Exit:**  
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename.  

#### 5b. Self-Signed SSL:  
If you bought an SSL cert and installed it via the steps above, skip this step. Below, I will cover how to install a self-signed SSL cert.    
  
**Create and install a self-signed SSL certificate:**  
```  
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/certificate.key -out /etc/nginx/certificate.crt
```  
    
**Follow the prompts.** Tip: It is very important that the Common Name be set appropriately. Enter your fully qualified domain name (FQDN) here or, if you don’t have FQDN, use your public IP address. For example, my FQDN for the chat server is `chat.inumio.com`  
  
**Save and Exit:**  
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename.  
  
#### 5c. Set Permissions & Configure NGINX  
**IMPORTANT:** Whether you bought an SSL cert, or created a self-signed one, you should lock down your private key. It's valuable, and should never be shared or disclosed with anyone. So, next lets...

**Set permissions:**  
`sudo chmod 400 /etc/nginx/certificate.key`  
  
**Generate Strong Diffie Helman group**  
`sudo openssl dhparam -out /etc/nginx/dhparams.pem 2048`  
  
**Configure Nginx:**  
`sudo nano /etc/nginx/sites-enabled/default`  
  
Delete the default config from this file first by selecting all, then delete (cut). Using nano, to select all text, place your cursor at the beginning of the text you want to select. Press **ALT-A** once, and then arrow down to move to the end of the text you want to select. Now press **CTRL-K** to delete / cut your selection.  
 
Next, from the example below, copy & paste the entire configuration. Right click on the terminal in nano, and paste it into the now-blank file. Edit the server name and proxy_pass to reflect your own details.   
 
```   
# HTTPS Server
    server {
        listen 443 ssl;
        server_name chat.inum.io;
    
        error_log /var/log/nginx/rocketchat.error.log;

        ssl_certificate /etc/nginx/certificate.crt;
        ssl_certificate_key /etc/nginx/certificate.key;
        ssl_dhparam /etc/nginx/dhparams.pem;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
	ssl_prefer_server_ciphers on;
	ssl_session_cache shared:SSL:20m;
	ssl_session_timeout 180m;
    
        location / {
            proxy_pass http://chat.inum.io:3000/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forward-Proto http;
            proxy_set_header X-Nginx-Proxy true;
            proxy_redirect off;
        }
    }
```  
  
**Save and Exit:**
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename.  
  
**Test the config & Restart nginx:**  
`sudo service nginx configtest && service nginx restart`  
  
### 6. Create the docker-compose.yml file  
This is the directory where we'll create the docker-compose.yml file. The docker-compose.yml file is what defines the attributes of the docker instance that's created when it's called.  
  
**Create the directories:**  
`sudo mkdir /var/www`  
`sudo mkdir /var/www/rocket.chat`  	
  
**Create the docker-compose.yml file:**  
`sudo nano /var/www/rocket.chat/docker-compose.yml`  
  
Select the entire text-block from the example below, and copy it. Right click in the terminal and paste it into the blank file.  
      
```
db:
  image: mongo
  volumes:
    - ./data/runtime/db:/data/db
    - ./data/dump:/dump
  command: mongod --smallfiles

rocketchat:
  image: rocketchat/rocket.chat
  environment:
    - MONGO_URL=mongodb://db:27017/rocketchat
    - ROOT_URL=https://chat.inumio.com
  links:
    - db:db
  ports:
    - 3000:3000

hubot:
  image: rocketchat/hubot-rocketchat
  environment:
    - ROCKETCHAT_URL=165.114.165.21:3000
    - ROCKETCHAT_ROOM=GENERAL
    - ROCKETCHAT_USER=Botname
    - ROCKETCHAT_PASSWORD=BotPassw0rd
    - BOT_NAME=Botname
    - EXTERNAL_SCRIPTS=hubot-help,hubot-seen,hubot-links,hubot-greetings
  links:
    - rocketchat:rocketchat
```  
  
* Edit the ROOT_URL value to be your FQDN. 
* Edit the ROCKETCHAT_URL to be your *public* IP address. Keep the port (3000) the same.
* Edit ROCKETCHAT_USER, ROCKETCHAT_PASSWORD, and BOT_NAME.  
  
**Save and Exit:**  
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename.  
  
[![docker-compose.yml](https://www.imageforge.us/images/eb21ece2052d7c2bdec5dc218c3b2a52.png)](https://www.imageforge.us/image/60FSj)  
  
  
### 7. Automatic Startup & Crash Recovery
We want rocketchat and hubot to automatically come online after a server restart, or if something else causes the chat app to crash / exit. For these reasons we'll create an "upstart" script, telling it to launch our chat / bot apps once the docker main binary is finished loading. With the 'respawn' option, whenever the main script/exec exits, without the goal of the job having been changed to stop, the job will be started again. For all of the different upstart options available, see: http://upstart.ubuntu.com/cookbook/  
  
**Create the upstart script:**  
`sudo nano /etc/init/rocketchat.conf`  
  
Copy and paste the following example into the terminal window (nano):  
  
```
description "www.iNumio.com chat service runner"
start on filesystem and started docker
stop on runlevel [!2345]
respawn
chdir /var/www/rocket.chat
script
# Wait for docker to finish starting up first.
FILE=/var/run/docker.sock
while [ ! -e $FILE ] ; do
inotifywait -t 2 -e create $(dirname $FILE)
done
/usr/local/bin/docker-compose up
end script  
```  
  
**Save and Exit:**  
Press **CTRL-X** to save, **Y** for yes, then **ENTER** to save as current filename.  
  
  
### 8. Reboot and Status check
We're ready to start the show! With luck, you should be able to reboot, and the chat system will come online by itself. The first time the system runs, it will have to download a bunch of docker image files. You won't see this occurring when you log back in. It's important to allow the downloads to complete without interruption.   
  
After the downloadables are extracted, the total combined installation is around 800 MB, so this initial downloading may take it awhile. On a commercial server with a fast connection, this will typically take a few minutes.  
  
**Restart the server:**  
`sudo reboot`  
  
**Reconnect via SSH, and do a systems check by viewing the docker containers:**  
`sudo docker ps -a`  
  
[![docker ps -a](https://www.imageforge.us/images/c90bd55a7b357c20b18815a5560f43f3.png)](https://www.imageforge.us/image/60kNT)  
  
As you can see, our three docker containers are up and running: Rocket Chat, MongoDB, and Hubot. NOTE: You may see only one, or none at all if the downloads are still in progress. Be patient, and check it periodically. 
Eventually, it should look similar to our sample screenshot. If it does, congratulations, you did it! GREAT JOB!   
  
Next, let's try opening the web browser and going to your new chat room. Provided that your DNS is properly configured, you should be able to simply type your chatroom URL into the browser and open it up.   
  
**First try with HTTPS:**  
`https://chat.inumio.com`  
  
**If for some reason that fails, try HTTP:**  
`http://chat.inumio.com:3000`  
  
**PROBLEM?** See Section 10: Troubleshooting 
  
Once you've successfully reached your chat room login page, you need to register your admin account. 
By default, the first account to register on Rocket Chat becomes the admin, so if your chat room is public, do this immediately in order to prevent someone else from registering and becoming the administrator.  
  
_Great! I'm in, but the bot is nowhere to be seen!_   
  
No worries! In order to get your bot up and running, we must register it…   
  
  
### 9. Registering & Configuring Hubot, the chat robot  
Previously, we created the docker-compose.yml file. It's this file where we defined the basic attributes for hubot. We set the bot name, password, room to join, and scripts to run. Before the bot can join the chat room, we must manually register the bot using the configuration details we provided in docker-compose.yml. Log out, if you're logged in to the chat room.  
  
Browse to the chat room login page, and click the link to register a new account. This time, you must register an account for your bot to use.  
  
Name: use the value you specified for ROCKETCHAT_USER  
Email: if you plan to enable new account email verification, be sure to use a valid email here  
Password:  use the value you specified for ROCKETCHAT_PASSWORD  
  
When prompted in the next screen to specify a name for @ mentions, use the value you specified for BOT_NAME.  
  
Once you're logged in with the new bot account, you can go ahead and set some of the preferences, such as bot avatar. When finished, log out of the bot account.  
  
With the bot account registered, you can force it to join by simply rebooting the server, upon which the init script should automatically launch your chat room, and the bot should join the “General” room.   
  
For basic command help, in the chat message box, type BOTNAME help (where BOTNAME is your bot's name).  
  
  
### 10. Trouble Shooting & FAQ  
  
#### FAQ:  
Q: _It works! But how do I add more functionality to the bot?_  
A: You can add more scripts to the bot by adding them to the EXTERNAL_SCRIPTS definitions: `nano /var/www/rocket.chat/docker-compose.yml`  
  
Q: _What else can the bot do?_  
A: Find out more about hubot scripts here: https://github.com/RocketChat/hubot-rocketchat and here:https://github.com/hubot-scripts  
  
Some of the available scripts for example: hubot-help, hubot-isup, hubot-4chan, hubot-strawpoll, hubot-seen, hubot-weather, hubot-hackerman, hubot-links, hubot-greetings, hubot-tell, hubot-geo, hubot-decides, hubot-praise, hubot-hello-ninja, hubot-thank-you, hubot-cool-ascii-faces, hubot-insulter, hubot-reddit  
  
#### TROUBLESHOOTING  
**PROBLEM:**  
_I can't bring up my chat page in the browser using HTTPS!_  
  
**POSSIBLE SOLUTIONS:**  
If you're able to resolve HTTP, but not HTTPS, you need to re-visit sections 4 & 5 of this guide. Make sure you've correctly entered the data in the hosts file, as well as in the nginx sites-enabled default file.  
  
**Check the hosts file:**   
`sudo nano /etc/hosts`  
  
**Check the nginx sites-enabled default file:**    
`sudo nano /etc/nginx/sites-enabled/default`  
  
**Check to make sure the private key isn't empty, or malformed:**  
`nano /etc/nginx/certificate.key`  
    
**Check to make sure the SSL cert isn't empty, or malformed:**  
`sudo nano /etc/nginx/certificate.crt`  

**PROBLEM:**  
I rebooted and waited forever for docker to download everything and start the chat room. NOTHING happened. It's like it didn't even try!  
  
**POSSIBLE SOLUTION:**  
The entire show happens when the init script is called at boot. Commonly if the script tells docker-compose to spin up an instance, and that instance has errors in the docker-compose.yml file, it will fail. The yml file is picky about formatting! If you have too much indent before the entries: fail. Too few: fail. Accidentally sneeze and hit a key: fail.  
  
If you copy the example above exactly, (editing where it says, of course) it should work. The next place to check would be to see what the output is when you tell docker-compose to spin it up manually:  
  
`cd /var/www/rocket.chat`  
`/usr/local/bin/docker-compose up`  
  
Check for errors. If you're in doubt, try editing the docker-compose.yml file again, checking for broken formatting, or illegal characters, etc. If docker-compose doesn't throw an error, and instead launches the job, then the problem is somewhere in your restart script. Go back and check it for errors.  
  
### 11. TODO:  
* Add section for updating & backing up  
  
### 12. KNOWN ISSUES:  
* [FIXED] Issue #978: Avatars not saving, or crashing the server. Work-around: https://github.com/RocketChat/Rocket.Chat/issues/978#issuecomment-148912974  
* If you are saving your avatars inside the container, they will be lost after a "docker pull" update job