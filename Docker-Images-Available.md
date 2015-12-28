Rocket.Chat is a rapidly-moving FOSS project. We maintain THREE Docker images for the diverse needs of our global users community:

### Official Image

In the *Official Docker Images Repository*, we have Rocket.Chat's Official image.  This repository is maintained and controlled by Docker:
 
https://docs.docker.com/docker-hub/official_repos/

Official image - stable, reviewed by Docker committee

`docker pull rocket.chat`

### Latest master build image

This is an image that is maintained at Rocket.Chat's own docker repository.  It is updated from our `master` (stable) branch.

Latest - stable, tested, latest available off our master branch 

`docker pull rocketchat/rocket.chat:latest`

For a description of our current branching strategy, see:

https://github.com/RocketChat/Rocket.Chat/wiki/Branches-and-Releases

### Breeding-edge untested develop build image

This is an image that is maintained at Rocket.Chat's own docker repository.  It is updated from our `develop` (untested) branch.

Develop - absolute latest, untested, for those who needs to work with latest code 

`docker pull rocketchat/rocket.chat:develop`