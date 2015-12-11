### NOTE:  

If you are not a Linux administrator, not familiar with Ubuntu, or you do not know shell or shell scripting, please *DO NOT USE* this guide to deploy a Rocket.Chat server.  There are many other beginners friendly ways to install, operate, and run a Rocket.Chat server -- see all the other deployment alternatives on this wiki. 

With [Sandstorm](https://apps.sandstorm.io/app/vfnwptfn02ty21w715snyyczw0nqxkv3jvawcah10c6z7hj1hnu0),  you can have a server for your family and friends running in 4 seconds.

With [Heroku one click deploy](https://heroku.com/deploy?template=https://github.com/RocketChat/Rocket.Chat/tree/master), you can run and operate a small server instance on their FREE (or low cost) plans.   

In addition, you might want to request for a beta of Rocket.Chat hosting service - you can have a server up and running, professionally managed, without installations, configuration, maintenance and management head-aches.   Just send an email to support@rocket.chat and request for _"Hosting beta"_.

This guide explains how to deploy your own Rocket.Chat instance to a Ubuntu Linux machine for experienced Linux administrators. 

## 1. Install Dependencies

- `Node.js`
- `MongoDB`
- `curl`
- `graphicsmagick`

```shell
# SYSTEM CONFIGURATION
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
apt-get update
apt-get install -y nodejs npm mongodb-org curl graphicsmagick

ln -s /usr/bin/nodejs /usr/bin/node

curl -O https://s3.amazonaws.com/rocketchatbuild/rocket.chat-develop.tgz

```

OR if you want the last stable executable

```
curl -O https://s3.amazonaws.com/rocketchatbuild/rocket.chat-master.tgz
```

then  (replace xxxx with your executable's name)

```
tar zxvf rocket.chat-xxxxxx.tgz
```

this will expand everything into a `bundle` directory.  Next, set environment variables and run the server:

```
cd bundle/programs/server
npm install
cd ../..

ROOT_URL="http:// your-host-name-.com-as-accessed-from-internet/"
MONGO_URL=mongodb://localhost:27017/rocketchat

node main.js
```
You **MUST** set the `ROOT_URL` environment variable to the Internet accessible URL to your server.

This will start the server running.   

NOTE:  If you need to keep the server up and running across reboots, use a task manager such as forever, PM2 or write your own shell management scripts.

## 2. Setup MongoDB Replica Set

Rocket.Chat uses the [MongoDB replica set](http://docs.mongodb.org/manual/replication/) **OPTIONALLY** to improve performance via Meteor Oplog tailing.  To configure the replica set: 

### For older MongoDB versions (2.4 and bellow)

Append `replSet=001-rs` into `mongod.conf` file: 

```shell
$ echo replSet=001-rs >> /etc/mongod.conf
```

And restart Mongo: 

```shell
$ service mongod restart
$ mongo
```

### For new MongoDB versions (2.6 and above)

Using YAML syntax add this section into `mongod.conf`:

```
replication:
      replSetName:  "001-rs"
```

Restart Mongo: 

```shell
$ service mongod restart
$ mongo
```

Start the MongoDB shell and initiate the replica set:

```shell
$ mongo
> rs.initiate()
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

After a few seconds, you should see your prompt turn into `001-rs:PRIMARY> `, this indicates the replica set is being used. Type `exit` to get back to your regular shell. 

After you configured replica set, you **MUST** add the following environment variable before restarting Rocket.Chat server for it to take effect:

```
MONGO_OPLOG_URL=mongodb://localhost:27017/local
```


## 3. Configure Rocket.Chat

Rocket.Chat is installed and needs to be configured. Follow these guides to properly configure everything your instance needs: 

1. [Creating the First Admin](https://github.com/RocketChat/Rocket.Chat/wiki/Creating-the-First-Admin)
2. [Run Rocket.Chat behind a SSL Reverse Proxy](https://github.com/RocketChat/Rocket.Chat/wiki/Run-Rocket.Chat-behind-a-SSL-Reverse-Proxy)

## 4. Update an already installed instance

Do the following:

1. Make sure server is down
1. Change into the directory where you have the `bundle` directory
1. remove the old server executables
```
rm -rf bundle
```
Download and expand the new server executables
```
curl -O https://s3.amazonaws.com/rocketchatbuild/rocket.chat-develop.tgz
tar zxvf rocket.chat-develop.tgz

```
or `rocket.chat-master.tgz` if you are using the stable release on master.

Finally, install the server dependencies and run again:
```
cd bundle/programs/server
npm install
cd ../..

ROOT_URL="http:// your-host-name-.com-as-accessed-from-internet/"
MONGO_URL=mongodb://localhost:27017/rocketchat
node main.js
```
