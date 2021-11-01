# FAQ
Troubleshooting Issues with Docker. If you don't see a solution here revisit the [Docker section](https://github.com/Shift3/standards-and-practices/tree/main/best-practices/development-tools/docker#docker) of the standards and best practices repository, it might have visited the topic.

## `docker-compose` not a recognized command

## How to start the project
To `docker-compose.yml` file is what contains the instructions for Docker to create your local container. In your terminal, be sure to be in the same directory as `docker-compose.yml`. Once there run: 
```
docker-compose up
```

## Docker will not start
Please ensure you have our laptop script installed: https://github.com/Shift3/laptop. If you continue to have issues, feel free to reach out via the [bwtc-technical-discussions](https://bitwiseindustries.slack.com/archives/CN462BE5D) slack channel.

## Changes to the Docker file not being seen or new packages not being seen

## PostgreSQL still contains data after I run `docker-compose down`
```
docker-compose down -v
```
This is a destructive command!

## Docker is taking up a lot of disk space

## How to tear down Docker

### Additional resources
[docker-compose cli](https://docs.docker.com/compose/reference/) documentation.