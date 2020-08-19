## Install Docker 

### Ubuntu
Please refer to https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04 

On Ubuntu you also need to install docker-compose separately:
`apt  install docker-compose` 

### Mac
Please refer to https://docs.docker.com/docker-for-mac/install/

### Windows 
Please refer to https://docs.docker.com/docker-for-windows/install/

## Basic Usage 

To get a better understanding of how docker is working I recommend the following training: https://training.play-with-docker.com/dev-stage1/

Before using the components with the help of docker we need to build the images. For that, we are using `docker-compose`. There are three ways to do that:

1. We can build the images on the machine.
2. We can pull the images from the Docker HUB. 
3. We can combine the building and pulling.

Inside the docker setup we have six Images: 

* backend
* frontend
* influxdb
* hyrise_1
* hyrise_2
* watchtower (updates images by pulling newer versions from the repository)

The hyrise images are based on the same base image. 

### Building Images

With `docker-compose build` we can build all images at once.  
We can use for example `docker-compose build backend frontend` to only build the backend and frontend images. If no *dockerfile* exists for the image docker-compose will try to pull it from docker HUB.

### Pulling images 

With `docker-compose pull` we can pull all images at once.  
We can use for example `docker-compose pull hyrise_1 influxdb` to only pull the hyrise_1 and influxdb images.

### docker-compose up

With `docker-compose up` we can start container based on the images. If the images do not exist they will be built or pulled. If you just want to start the backend, frontend, and influx you can use `docker-compose up backend frontend influx`.Use the `-d` flag if you want to start the container in the background. 

## Scenario 

The following are some setup scenarios.

### Set up cockpit within no deployment scenario

In this scenario, watchtower is not needed. So we can use: 

`docker-compose build backend influxdb frontend hyrise_1 hyrise_2`

We can start the containers with:

`docker-compose up backend influxdb frontend hyrise_1 hyrise_2`

The Frontend will be reachable via http://127.0.0.1.
To add a hyrise running in a container we can register it over the frontend for example with the host `hyrise_1` and port `5432`. The host of the hyrise is defined over its name. Moreover `hyrise_2` is running on port 6432. Container can just communicate to each other over their names.  

### Set up the cockpit with no deployment scenario and no hyrise

In this scenario, watchtower is not needed. So we can use: 

`docker-compose build backend influxdb frontend`

We can start the containers with:

`docker-compose up backend influxdb frontend`

The Frontend will be reachable via http://127.0.0.1.
Since the hyrise is not running in the docker setup we can add it in the frontend the normal way. So if the hyrise is running on `vm-taka-tuka.de` on port `1234` the host in the frontend will be `vm-taka-tuka.de` and port `1234`. 

### Deployment setup

In this scenario, watchtower is needed. So we can use: 

`docker-compose up -d`

The Frontend will be reachable via http://127.0.0.1.
Watchertower will update the images every 30 minutes. 