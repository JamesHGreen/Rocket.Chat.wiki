## 1. Install Dependencies

### Ubuntu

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

### Amazon Linux

On a clean install of Amazon Linux, run this as root:

```shell
# SYSTEM CONFIGURATION
echo '[mongodb-org-3.0]' > /etc/yum.repos.d/mongodb-org-3.0.repo
echo 'name=MongoDB Repository' >> /etc/yum.repos.d/mongodb-org-3.0.repo
echo 'baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.0/x86_64/' >> /etc/yum.repos.d/mongodb-org-3.0.repo
echo 'gpgcheck=0' >> /etc/yum.repos.d/mongodb-org-3.0.repo
echo 'enabled=1' >> /etc/yum.repos.d/mongodb-org-3.0.repo

yum clean all
yum install -y nodejs npm git mongodb-org curl --enablerepo=epel

npm install nave -g
nave usemain 0.10.40

curl https://install.meteor.com/ | sh

npm install pm2 -g
pm2 startup amazon

```

### Edit Hosts File

Change your hostnames to point at the internal network address using your editor of choice. In this case we'll use `nano`. **Beware** if you are using a different IP than 127.0.0.1 you have to adjust the ``bind_ip`` value in the mongodb configuration as well.

`nano /etc/hosts`, and change:
`192.168.0.144 my_hostname.com my_hostname`
to
`127.0.0.1 my_hostname.com my_hostname`

Set your hostname with hostnamectl:
`hostnamectl set-hostname my_hostname`

## 2. Setup MongoDB Replica Set

Be careful and pay attention to the distinction between mongodb.conf and mongod.conf:

**Mongo 2.4 or earlier:** Append `replSet=001-rs` into mongod.conf file 

```
echo replSet=001-rs >> /etc/mongodb.conf
service mongodb restart
mongo
```

**Mongo 2.6+:** using YAML syntax add this section into /etc/mongod.conf:

```
replication:
      replSetName:  "001-rs"
```

**Mongo 3.0.6:** (Solution for [issue 1026](https://github.com/RocketChat/Rocket.Chat/issues/1026)) Append `replicaSet=001-rs` into mongod.conf file:

```
echo replSet=001-rs >> /etc/mongod.conf
service mongod restart
mongo
```

If this last part fails you must ensure your hostname has been properly set!

**All versions:** Once you've edited mongod.conf, On the MongoDB shell do:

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

**Note:** If running behind a reverse Nginx SSL proxy, see [[Section 6|Deploy-Rocket.Chat-without-docker#6-running-behind-an-nginx-ssl-reverse-proxy]] first for important information on setting the  ```ROOT_URL``` value below as it needs to be adjusted _before_ deployment.

Then to deploy Rocket.Chat:

```shell
HOST=your_hostname.com
MONGO_URL=mongodb://localhost:27017/rocketchat
MONGO_OPLOG_URL=mongodb://localhost:27017/local
ROOT_URL=http://$HOST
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
echo "      \"ROOT_URL\": \"$ROOT_URL:$PORT\","             >> pm2-rocket-chat.json
echo "      \"PORT\": \"$PORT\""                            >> pm2-rocket-chat.json
echo '    }'                                                >> pm2-rocket-chat.json
echo '  }]'                                                 >> pm2-rocket-chat.json
echo '}'                                                    >> pm2-rocket-chat.json

pm2 start pm2-rocket-chat.json
pm2 save
```

## 4. Register the Administrator user

Open http://your_hostname.com:3000 in your browser and register.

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

**Note:** These instructions were written for Ubuntu.  For Amazon Linux, the conf file for the proxy goes in `/etc/nginx/conf.d/` and needs to have a discrete name ending in `.conf` and Nginx is installed using `yum -y install nginx`.

Run this as root:

```shell
apt-get install nginx
```

Add your private key to ```/etc/nginx/certificate.key```

Lock down permissions: ```chmod 400 /etc/nginx/certificate.key```

Add your certificate to ```/etc/nginx/certificate.crt```

Edit ```/etc/nginx/sites-enabled/default``` and be sure to use your actual hostname in lieu of the sample hostname "your_hostname.com" below.

```
# Upstreams
upstream backend {
    server 127.0.0.1:3000;
}

# HTTPS Server
server {
    listen 443;
    server_name your_hostname.com;

    error_log /var/log/nginx/rocketchat.access.log;

    ssl on;
    ssl_certificate /etc/nginx/certificate.crt;
    ssl_certificate_key /etc/nginx/certificate.key;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # don’t use SSLv3 ref: POODLE

    location / {
        proxy_pass http://backend;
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

Restart Nginx: ```service nginx restart```

## 7. Running behind an Apache SSL Reverse Proxy

**Note:** You must use the outside https address for the value at ```ROOT_URL``` in [[Section 3|Deploy-Rocket.Chat-without-docker#3-download-rocketchat]] above.  This includes the "https://" and leave off the port number.  So instead of ```ROOT_URL=http://localhost:3000``` use something like ```https://your_hostname.com```

Run this as root:

```shell
apt-get update
apt-get install apache2
a2enmod proxy_http
a2enmod proxy
a2enmod ssl
a2enmod proxy_wstunnel
```

Add your private key to ```/etc/ssl/private/chat.domain.com.key```

Lock down permissions: ```chmod 400 /etc/ssl/private/chat.domain.com.key```

Add your certificate to ```/etc/ssl/certs/chat.domain.com.crt```

Add your intermediate to ```/etc/ssl/certs/intermediate.ca.pem```

Edit ```/etc/apache2/sites-enabled/rocketchat.conf``` and be sure to use your actual hostname in lieu of the sample hostname "your_hostname.com" below.

```
<VirtualHost *:443>

ServerAdmin it@domain.com
ServerName chat.domain.com
ProxyPreserveHost On
ErrorLog /var/log/chat.domain.com_error.log
TransferLog /var/log/chat.domain.com_access.log
LogLevel info
SSLEngine On
SSLCertificateFile /etc/ssl/certs/chat.domain.com.crt
SSLCertificateKeyFile /etc/ssl/private/chat.domain.com.key
SSLCertificateChainFile /etc/ssl/certs/intermediate.ca.pem

<Location />
        Order allow,deny
        Allow from all
        ProxyPass http://localhost:3000/
        ProxyPassReverse http://localhost:3000/
</Location>

</VirtualHost>
```

Restart Apache: ```service apache2 restart```