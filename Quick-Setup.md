1. Install Docker and Docker-Compose

    [Docker Install documentation](https://docs.docker.com/install/)  
    [Docker-Compose Install documentation ](https://docs.docker.com/compose/install/)

2. Bring up your stack

    ```bash
    docker-compose -f docker-compose.deployment.yml up -d
    ```

3. Open the Admin UI

    When your docker container is running, you can connect to it for the admin interface.  
    [http://127.0.0.1](http://127.0.0.1)

---

Docker can be used to quickly set up the whole Cockpit or to run a local development environment without the need to access or change something on the server.

All components are available as Docker images, the necessary Docker-Images are prepared and available from public Docker-Repositories:

- [`cockpit-frontend`](https://hub.docker.com/r/udopigorsch/cockpit-frontend)
- [`cockpit-backend`](https://hub.docker.com/r/udopigorsch/cockpit-backend)
- [`cockpit-generator`](https://hub.docker.com/r/udopigorsch/cockpit-generator)
- [`cockpit-manager`](https://hub.docker.com/r/udopigorsch/cockpit-manager)
- [Hyrise](https://hub.docker.com/r/udopigorsch/hyrise)

---
You can always check the current state of your Container via

`docker ps -a`

To check the creation date and used images run

`docker images`

If you want to manually pull newer images for the Deployment Setup run

`docker-compose -f docker-compose.deployment.yml pull`

Newer images can be updated individually via

`docker pull udopigorsch/cockpit-backend:latest`

`docker pull udopigorsch/cockpit-manager:latest`

`docker pull udopigorsch/cockpit-generator:latest`

`docker pull udopigorsch/cockpit-frontend:latest`

`docker pull udopigorsch/hyrise:bp1920`

---

If you have any problems, feedback, or requests let [@cH3n7i](https://github.com/cH3n7i) know.