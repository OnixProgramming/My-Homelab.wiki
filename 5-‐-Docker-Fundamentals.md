### What is a container?

A container is an isolated environment in which an application runs. Containers use the host's Linux kernel while providing isolation for the application's processes, filesystem, and networking.

Containers are useful because they allow applications to run without requiring me to manually install and configure all of their dependencies directly on Debian.

### What is an image?

A Docker image is the template used to create a container.

Images contain the application and the components needed for it to run. When I start a container, Docker uses an image to create that running instance.

### What is a container?

A container is a running instance of an image.

An image can be used to create multiple containers, each with its own configuration and runtime environment.

### What is Docker Compose?

Docker Compose allows me to define and manage containers using a configuration file called `compose.yaml`.

Instead of manually entering a long series of Docker commands every time I deploy an application, I can define the application, networking, storage, and other configuration in a single file.

This will be my primary method of deploying applications in the homelab.

---

## Docker Directory Structure

I created two directories under `/srv` to organize my Docker deployments and application data.

    sudo mkdir -p /srv/docker /srv/data

- `/srv/docker` — Stores Docker Compose files and deployment configurations.
- `/srv/data` — Intended to store persistent application data.

This separation allows me to keep application configurations organized while keeping application data separate from the deployment files.

---

## Basic Docker Commands

### Container management

List currently running containers:

    sudo docker ps

List all containers, including stopped containers:

    sudo docker ps -a

Start an existing container:

    sudo docker start CONTAINER_NAME

Stop a running container:

    sudo docker stop CONTAINER_NAME

Restart a container:

    sudo docker restart CONTAINER_NAME

Remove a stopped container:

    sudo docker rm CONTAINER_NAME

### Image management

List downloaded images:

    sudo docker images

Download an image:

    sudo docker pull IMAGE_NAME

Remove an image:

    sudo docker rmi IMAGE_NAME

### Logs and troubleshooting

View container logs:

    sudo docker logs CONTAINER_NAME

Follow logs in real time:

    sudo docker logs -f CONTAINER_NAME

Inspect a container's configuration and runtime information:

    sudo docker inspect CONTAINER_NAME

Execute a command inside a running container:

    sudo docker exec -it CONTAINER_NAME COMMAND

Example of opening a shell inside a container:

    sudo docker exec -it CONTAINER_NAME sh

Some containers have Bash available instead:

    sudo docker exec -it CONTAINER_NAME bash

---

## Docker Compose

Docker Compose is how I intend to deploy and manage most of the services in my homelab.

Compose files allow me to define how an application is deployed, including:

- Container images
- Port mappings
- Persistent storage
- Environment variables
- Networks
- Restart policies

### Common Docker Compose commands

Run a deployment:

    sudo docker compose up -d

- `up` creates and starts the containers defined in the Compose file.
- `-d` runs the containers in the background.

Stop a deployment:

    sudo docker compose stop

Start a stopped deployment:

    sudo docker compose start

Stop and remove the containers created by the deployment:

    sudo docker compose down

View running containers within the deployment:

    sudo docker compose ps

View logs:

    sudo docker compose logs

Follow logs:

    sudo docker compose logs -f

Restart the deployment:

    sudo docker compose restart

Update the deployment's images and recreate containers:

    sudo docker compose pull
    sudo docker compose up -d

---

## Security Considerations

- Docker commands are currently executed using `sudo`.
- Docker access can effectively grant root-level control over the host. Membership in the Docker group is therefore treated as a privileged access decision.
- Containers are not a substitute for proper system security or isolation.
- Container ports should not be exposed publicly without understanding the associated risks.
- Persistent application data should be backed up independently of the containers.
- Docker images should be obtained from trusted sources.
- Applications should be kept updated.

---

## References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Engine Installation — Debian](https://docs.docker.com/engine/install/debian/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)