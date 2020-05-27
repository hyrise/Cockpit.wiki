1. Install Docker and Docker-Compose

    [Docker Install documentation](https://docs.docker.com/install/)  
    [Docker-Compose Install documentation ](https://docs.docker.com/compose/install/)

2. Bring up your stack

    ```bash
    docker-compose -f docker-compose.deployment.yml up -d
    ```

3. Open the Admin UI

    When your docker container is running, you can connect to it on port `5000` for the admin interface.  
    [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

Docker can be used to quickly set up the whole Cockpit or to run a local development environment without the need to access or change something on the server.

All components are available as Docker images, the necessary Docker-Images are prepared and available from public Docker-Repositories:

- [`cockpit-frontend`](https://hub.docker.com/r/udopigorsch/cockpit-frontend)
- [`cockpit-frontend`](https://hub.docker.com/r/udopigorsch/cockpit-backend)
- [`cockpit-frontend`](https://hub.docker.com/r/udopigorsch/cockpit-generator)
- [`cockpit-frontend`](https://hub.docker.com/r/udopigorsch/cockpit-manager)
- [Hyrise](https://hub.docker.com/r/udopigorsch/hyrise)

---

If you have any problems, feedback, or requests let [@cH3n7i](https://github.com/cH3n7i) know.