**Purpose:** This page sets out some basic commands for using Docker.

# Intro to Docker
You can learn more about Docker and why it is useful in the official documentation [here](https://docs.docker.com/get-started/).

For an R-specific intro to Docker, please see the ropenscilabs guide [here](https://ropenscilabs.github.io/r-docker-tutorial/02-Launching-Docker.html).

## Using renv with Docker
Instructions for including the [renv]() package in the `Dockerfile` so you do not have to manually write out all the package and versions to install can be found in the official documentation [here](https://rstudio.github.io/renv/articles/docker.html#creating-docker-images-with-renv-1).

## General commands
Below are some useful, common commands to use with docker:

```
# check all Docker images on system
docker images -a

# remove image
docker rmi <IMAGE_ID>

# check dangling images that consume disk-space but aren't useful
docker images -f dangling=true

# remove dangling images
docker image prune

# check currently running Docker containers
docker ps

# check all Docker containers on system
docker ps -a

# stop a running Docker container (need to do this in a separate terminal)
# note: get <CONTAINER ID> from checking your running Docker containers
docker stop <CONTAINER ID>

# delete Docker containers on system
docker rm <CONTAINER ID>
```

Taken from the [Eduonix blog](https://blog.eduonix.com/software-development/learn-stop-kill-clean-docker-containers/) and [DigitalOcean docker cheatsheet](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes#:~:text=Remove%20all%20images,docker%20images%20%2Da).

***

# Building Docker images 

If you wish to build the Docker image yourself, please follow the instructions. In the directory where the `Dockerfile` is, execute the following in your command shell (instructions for iOS):

```shell

# build and run Docker container
docker build -t hkdistrictcouncillors .
docker run -rm -p 3838:3838 hkdistrictcouncillors

# get your IP address
ipconfig getifaddr en0
```

Then, in your web-browser, type in:

```
http://<your_ip_address>:3838/
```

