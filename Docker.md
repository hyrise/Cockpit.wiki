Docker can be used to quickly setup the whole Cockpit or to run a local development environment without the need to access or change something on the server.
All components are available as Docker images:

The necessary Docker-Images are prepared and available from public Docker-Repositories.
* [CockpitFrontend](https://hub.docker.com/r/udopigorsch/cockpit-frontend)
* [Cockpit-Backend](https://hub.docker.com/r/udopigorsch/cockpit-backend)
* [Cockpit-Generator](https://hub.docker.com/r/udopigorsch/cockpit-generator)
* [Cockpit-Manager](https://hub.docker.com/r/udopigorsch/cockpit-manager)
* [Hyrise](https://hub.docker.com/r/udopigorsch/hyrise)

# Quick Setup
1. Install Docker and Docker-Compose
* [Docker Install documentation](https://docs.docker.com/install/)
* [Docker-Compose Install documentation ](https://docs.docker.com/compose/install/)

2. Open `./hyrisecockpit/frontend/config.ts` and change `const backendURL` to look like this:

`const backendUrl = "http://127.0.0.1:8000/";`

3. Bring up your stack
`docker-compose -f docker-compose.deployment.yml up -d`

4. Open the Admin UI
When your docker container are running, you can connect to it on port `5000` for the admin interface.
[http://127.0.0.1:8000](http://127.0.0.1:8000)

If you have any problems, feedback or requests let [@cH3n7i](https://github.com/cH3n7i) know.