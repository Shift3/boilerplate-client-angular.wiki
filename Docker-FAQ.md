# FAQ
Troubleshooting Issues with Docker. If you don't see a solution here revisit the [Docker section](https://github.com/Shift3/standards-and-practices/tree/main/best-practices/development-tools/docker#docker) of the standards and best practices repository, it might have visited the topic.

## `docker-compose` not a recognized command
This is probably some kind of install issue. Follow the instructions at the [laptop repo](https://github.com/Shift3/laptop).

## How to start the project
To `docker-compose.yml` file is what contains the instructions for Docker to create your local container. In your terminal, be sure to be in the same directory as `docker-compose.yml`. Once there run: 
```
docker-compose up
```
However this will display the output to the current terminal. If you don't want this behavior you can run
```
docker-compose up -d
```
this will run the containers in "detached" mode. The container will now be running in the background instead of in the current terminal. 

## Docker will not start
Please ensure you have our laptop script installed: https://github.com/Shift3/laptop.

## Changes to the Docker file not being seen or new packages not being seen
If you've added new packages that Docker isn't seeing or if you've made changes to Docker that it's not being up on you'll need to rebuild the image. Run: 
```
docker-compose up --build
```
This will build images before starting containers.

## How to tear down Docker
If you are not running the containers in detached mode, you can simply `ctrl+c` in your terminal and compose will exit gracefully after a few seconds. If you are running the containers in detached mode, you will need to run 
```
docker-compose down
``` 
in order to stop all of the containers.

## PostgreSQL still contains data after I run `docker-compose down`
```
docker-compose down -v
```
This is a destructive command! This will not only stop all containers but also remove volumes. Data from Postgres and data from other services you might have in your containers will also be deleted. 

## Docker is taking up a lot of disk space
Docker images are the usual culprit here, and should be cleaned up from time to time. The normal way, is to use the prune command. If you run 
```
docker image prune
```
it will then remove any “dangling” images that are not being used.

## Additional resources
[docker-compose cli](https://docs.docker.com/compose/reference/) documentation.
If you continue to have issues, feel free to reach out via the [bwtc-technical-discussions](https://bitwiseindustries.slack.com/archives/CN462BE5D) slack channel.