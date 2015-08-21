#Development Installation
##Prerequisites:
`Git`
`Meteor`
###Now just clone and start the app:

    git clone https://github.com/RocketChat/Rocket.Chat.git
    cd Rocket.Chat
    meteor

###Using docker:

    git clone https://github.com/RocketChat/Rocket.Chat.git
    cd Rocket.Chat
    docker run -it -p 3000:3000 -v "$(pwd)":/app danieldent/meteor

###Using node with compiled version
More prerequisites: **Node and MongoDB**
http://stackoverflow.com/questions/31737086/how-to-install-github-rocket-chat-files-on-server


### Ubuntu Install Guide
run as _root_:
```shell
# SYSTEM CONFIGURATION
apt-get update
apt-get install -y nodejs npm mongodb unzip

ln -s /usr/bin/nodejs /usr/bin/node
ln -s /usr/bin/nodejs /usr/sbin/node

npm install nave -g
npm install pm2 -g
nave usemain 0.10.40

curl https://install.meteor.com/ | sh

pm2 startup

mkdir -p /var/www/
mkdir -p /var/log/rocket.chat
```

```shell
# DEPLOY
HOST=http://your_hostname.com
MONGO_URL=mongodb://localhost:27017/rocketchat
MONGO_OPLOG_URL=mongodb://localhost:27017/local
ROOT_URL=http://localhost:3000
PORT=3000

cd /var/www/
wget https://github.com/RocketChat/Rocket.Chat/archive/master.zip
unzip master.zip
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