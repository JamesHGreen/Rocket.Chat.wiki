Make sure you have docker and docker-compose installed and operational.

Look for the `docker-compose.yml` file at the top level of the source directory.

Open it with an editor and modify:

*  `ROOT_URL` to match your domain name or IP address

Run:

````
docker-compose up
````

Optionally, if you want to save your messages and configuration information between runs, edit the file again to uncomment the volume mounts.   Make sure you have a `data` subdirectory to mount and store the data.