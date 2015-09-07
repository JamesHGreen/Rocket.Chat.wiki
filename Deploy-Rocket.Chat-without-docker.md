## 1. Install Dependencies

On a clean install of Ubuntu Linux, run this as root:

```shell
# SYSTEM CONFIGURATION
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
apt-get update
apt-get install -y git nodejs npm mongodb-org curl

ln -s /usr/bin/nodejs /usr/bin/node

npm install nave -g
nave usemain 0.10.40

curl https://install.meteor.com/ | sh

npm install pm2 -g
pm2 startup

```

Change your hostnames to point at the internal network address using your editor of choice. In this case we'll use `nano`.
```
nano /etc/hosts
change 192.168.0.144 rocketchat.home rocketchat
to 127.0.0.1 rocketchat.home rocketchat
```

## 2. Setup MongoDB Replica Set

Append `replSet=001-rs` into mongod.conf file


```
echo replSet=001-rs >> /etc/mongod.conf
service mongod restart
mongo
```

On the MongoDB shell

```
rs.initiate()
```

The result should look like this

```
{
	"info2" : "no configuration explicitly specified -- making one",
	"me" : "localhost:27017",
	"info" : "Config now saved locally.  Should come online in about a minute.",
	"ok" : 1
}
```

After a few seconds, your print should turn into `001-rs:PRIMARY> `

Type `exit` to exit ;)

## 3. Download Rocket.Chat

Then to deploy Rocket.Chat:

```shell
HOST=http://your_hostname.com
MONGO_URL=mongodb://localhost:27017/rocketchat
MONGO_OPLOG_URL=mongodb://localhost:27017/local
ROOT_URL=http://localhost:3000
PORT=3000

mkdir -p /var/www/
mkdir -p /var/log/rocket.chat
cd /var/www/
wget https://github.com/RocketChat/Rocket.Chat/archive/master.tar.gz
tar -xvzf master.tar.gz
mv Rocket.Chat-master rocket.chat

cd ./rocket.chat
meteor build --server "$HOST" --directory .

cd ./bundle/programs/server
npm install

cd ../..

rm -f pm2-rocket-chat.json
echo '{'                                                     > pm2-rocket-chat.json
echo '  "apps": [{'                                         >> pm2-rocket-chat.json
echo '    "name": "rocket.chat",'                           >> pm2-rocket-chat.json
echo '    "script": "/var/www/rocket.chat/bundle/main.js",' >> pm2-rocket-chat.json
echo '    "out_file": "/var/log/rocket.chat/app.log",'      >> pm2-rocket-chat.json
echo '    "error_file": "/var/log/rocket.chat/err.log",'    >> pm2-rocket-chat.json
echo "    \"port\": \"$PORT\","                             >> pm2-rocket-chat.json
echo '    "env": {'                                         >> pm2-rocket-chat.json
echo "      \"MONGO_URL\": \"$MONGO_URL\","                 >> pm2-rocket-chat.json
echo "      \"MONGO_OPLOG_URL\": \"$MONGO_OPLOG_URL\","     >> pm2-rocket-chat.json
echo "      \"ROOT_URL\": \"$ROOT_URL\","                   >> pm2-rocket-chat.json
echo "      \"PORT\": \"$PORT\""                            >> pm2-rocket-chat.json
echo '    }'                                                >> pm2-rocket-chat.json
echo '  }]'                                                 >> pm2-rocket-chat.json
echo '}'                                                    >> pm2-rocket-chat.json

pm2 start pm2-rocket-chat.json
pm2 save
```

## 4. Register the Administrator user

Open http://your_hostname.com in your browser and register.

The first users to register will be promoted to administrator.

## 5. Update an existing installation with the latest code

To update an already installed instance, do the follow:

```shell
HOST=http://your_hostname.com
cd /var/www/

rm -rf rocket.chat Rocket.Chat-master

wget https://github.com/RocketChat/Rocket.Chat/archive/master.tar.gz -O master.tar.gz
tar -xvzf master.tar.gz

mv Rocket.Chat-master rocket.chat

cd ./rocket.chat
meteor build --server "$HOST" --directory .

cd ./bundle/programs/server
npm install

pm2 restart rocket.chat
```
## 6. Running behind an Nginx SSL Reverse Proxy

**Note:** You must use the outside https address for the value at ```ROOT_URL``` in [[Section 3|Deploy-Rocket.Chat-without-docker#3-download-rocketchat]] above.  This includes the "https://" and leave off the port number.  So instead of ```ROOT_URL=http://localhost:3000``` use something like ```https://your_hostname.com```

Run this as root:

```shell
apt-get install nginx
```

Add your private key to ```/etc/nginx/certificate.key```

Lock down permissions: ```chmod 400 /etc/nginx/certificate.key```

Add your certificate to ```/etc/nginx/certificate.crt```

Edit ```/etc/nginx/sites-enabled/default``` and be sure to use your actual hostname in lieu of the sample hostname below.

```
server  {

    listen 443;
    server_name your_hostname.com;

    ssl_certificate           /etc/nginx/certificate.crt;
    ssl_certificate_key       /etc/nginx/certificate.key;

    ssl on;
    ssl_session_cache  builtin:1000  shared:SSL:10m;
    ssl_protocols  TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers HIGH:!aNULL:!eNULL:!EXPORT:!CAMELLIA:!DES:!MD5:!PSK:!RC4;
    ssl_prefer_server_ciphers on;

    access_log            /var/log/nginx/rocketchat.access.log;

    location / {

      proxy_set_header        Host $host;
      proxy_set_header        X-Real-IP $remote_addr;
      proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header        X-Forwarded-Proto $scheme;

      # Fix the “It appears that your reverse proxy set up is broken" error.
      proxy_pass          http://localhost:3000;
      proxy_read_timeout  90;

      proxy_redirect      http://localhost:3000 https://<hostname>.catalyticds.com;
    }
  }
```

Restart Nginx: ```service nginx restart```