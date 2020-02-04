Docker can be used to run a local development environment without the need to access or change something on the server.
The following components are available as Docker container:
• Backend
• Cockpit - Database Manager
• Cockpit - Workflow Generator

The necessary Docker-Images are prepared and available from a private Docker-Repository.
To gain access, create a Docker ID ([Docker Hub](https://hub.docker.com)) and give [@cH3n7i](https://github.com/cH3n7i) your Docker ID.
The given ID will be added as Collaborator.

To use Docker, you will need to install it first (e.g. from [the Docker Website](https://www.docker.com/)).

To start your Docker environment, navigate to ./Cockpit/docker and run 
`sudo docker-compose up`

Three container will spin up and deal with all dependencies.
Each container will tell you, when it's ready and you will see the address they're available at (e.g. the Backend is usually reachable at 127.0.0.1:8000)

If you have any problems, feedback or requests let [@cH3n7i](https://github.com/cH3n7i) know.