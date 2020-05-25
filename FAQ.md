# Why are there different docker-compose*.yml?

These Compose files are used in combination with `docker-compose` to manage multiple Docker container in a defined way with little effort. You can learn more about [Compose Compose](https://docs.docker.com/compose/) and [Compose files](https://docs.docker.com/compose/compose-file/) 

* docker-compose.yml
This is the default file, that we use to spawn the development setup. It will build Docker images from the local Dockerfiles and local source code.
This file will be picked up if `docker-compose` is used without the specification of another Compose file `-f {DOCKER-COMPOSE-FILE}`.

* docker-compose.deployment.yml
This file is used for fast and easy deployment. The referenced images wont be build but pulled from our Docker Repositories.
You can is like `docker-compose -f docker-compose.deployment.yml up -d` 

* docker-compose.ci.yml
This file is used for CI purpose, usually you should not need to edit or call it.

# Something weird happened and now my pipenv is broken?!
This can happen for different reasons, an update of the Python used in this very Environment is the most common for us.
The fastest way to deal with it, is to reinitialize the Environment like so:
1. Remove the broken environment
`pipenv rm`

2. Initialize a new environment
`pipenv sync --dev` 