Make sure you have docker and docker-compose installed and operational.

Note: as stated by Docker, docker-compose is [not yet recommended for production use](https://docs.docker.com/compose/production/) at this time.

Look for the `docker-compose.yml` file at the top level of the [Rocket.Chat Git repo](https://github.com/RocketChat/Rocket.Chat).  This is the ONLY file you will need from the repo.  You can create this file on your own machine by copy and pasting the content.

Open it with an editor and modify:

*  `ROOT_URL` to match your domain name or IP address

Start the mongodb server by:

````
docker-compose up -d db
````

Mongo supports 24 x 7 operations and live backup.  You should not need to restart it too frequently.  See  [mongodb documentations](https://docs.mongodb.org/manual/) for proper operation and management of a mongo server.

Once you're sure that mongodb is up and running:

````
docker-compose up -d rocketchat
````

Optionally, if you want to manage your messages and configuration information, edit the file again to uncomment the volume mounts.   Make sure you have a `data` subdirectory to mount and store the data.