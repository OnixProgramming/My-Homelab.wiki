<html>
<body>
<!--StartFragment--><div><div></div><div><div><h1><span><strong>Docker Installation Guide – Debian 13</strong></span></h1><p><span>Fresh Debian 13 Installation</span></p><p><span>This guide covers installing Docker Engine and Docker Compose on a fresh Debian 13 server, configuring the environment, verifying the installation, and understanding the fundamentals behind each step.</span></p><p><span>The installation will use Docker's official Debian repository rather than Debian's potentially older packaged version of Docker.</span></p><h2><span><strong>1. Prerequisites</strong></span></h2><p><span>Before installing Docker, ensure the following:</span></p><ul><li><div><div><p><span>Debian 13 is installed.</span></p></div></div></li><li><div><div><p><span>You have access to a terminal.</span></p></div></div></li><li><div><div><p><span>You have a user account with </span><code><span>sudo</span></code><span> privileges.</span></p></div></div></li><li><div><div><p><span>Your server has an internet connection.</span></p></div></div></li></ul><h3><span><strong>Verify your Debian version</strong></span></h3><p><span>Run:</span></p><div><pre dir="ltr"><code>cat /etc/os-release</code></pre></div><p><span>This displays information about the installed operating system.</span></p><p><span>You should see information indicating Debian 13 (Trixie), including a version identifier such as:</span></p><div><div><pre dir="ltr"><code>PRETTY_NAME="Debian GNU/Linux 13 (trixie)"</code></pre></div></div><p><span>The </span><code><span>/etc/os-release</span></code><span> file is a standardized Linux file containing operating system identification information.</span></p><div></div><h2><span><strong>2. Update the system</strong></span></h2><p><span>Before installing new software, update your package index and install any pending upgrades.</span></p><div><pre dir="ltr"><code>sudo apt update
sudo apt upgrade</code></pre></div><h3><span><strong>Understanding the commands</strong></span></h3><div><div>
Command | Purpose
-- | --
sudo | Executes a command with elevated privileges.
apt | Debian's package management interface.
apt update | Refreshes the local package index from configured repositories.
apt upgrade | Installs available upgrades for installed packages.

</div></div><div></div><h2><span><strong>21. Installation checklist</strong></span></h2><ul><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Debian 13 installed</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>System updated</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Prerequisite packages installed</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Conflicting packages removed or checked</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>APT keyring directory created</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker GPG key downloaded</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker GPG key permissions configured</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker APT repository added</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>APT package index updated</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker Engine installed</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker service verified</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker enabled at boot</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><code><span>hello-world</span></code><span> test completed successfully</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker group configured</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker Compose verified</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker CLI and Engine verified</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><span>Docker environment inspected</span></span></label></div></div></div></li><li><div><div><div><input type="checkbox" disabled=""><label><span><code><span>/srv/docker/</span></code><span> and </span><code><span>/srv/data/</span></code><span> created</span></span></label></div></div></div></li></ul><div></div><h2><span><strong>22. Official documentation</strong></span></h2><ul><li><div><div><p><span><a href="https://docs.docker.com/engine/install/debian/?utm_source=chatgpt.com"><span><span>Docker Engine Installation – Debian</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://docs.docker.com/engine/install/linux-postinstall/?utm_source=chatgpt.com"><span><span>Docker Engine Post-installation Steps</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://docs.docker.com/compose/?utm_source=chatgpt.com"><span><span>Docker Compose Documentation</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://docs.docker.com/engine/network/?utm_source=chatgpt.com"><span><span>Docker Networking</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://docs.docker.com/engine/storage/?utm_source=chatgpt.com"><span><span>Docker Storage</span></span><span></span></a></span></p></div></div></li><li><div><div><p><span><a href="https://docs.docker.com/engine/security/?utm_source=chatgpt.com"><span><span>Docker Security</span></span><span></span></a></span></p></div></div></li></ul><p><span>Installation complete.</span></p><p><span>Docker Engine and Docker Compose are now installed on the Debian server. The environment is ready for us to begin learning container fundamentals, deploying applications and building the rest of the homelab.</span></p><span><span>Installation steps are based on Docker's official Debian installation documentation. The firewall and security cautions are important before publicly exposing any container services.</span></span></div></div></div><div></div><!--EndFragment-->
</body>
</html># **Docker Installation Guide – Debian 13**

Fresh Debian 13 Installation

This guide covers installing Docker Engine and Docker Compose on a fresh Debian 13 server, configuring the environment, verifying the installation, and understanding the fundamentals behind each step.

The installation will use Docker's official Debian repository rather than Debian's potentially older packaged version of Docker.

## **1. Prerequisites**

Before installing Docker, ensure the following:

- Debian 13 is installed.
- You have access to a terminal.
- You have a user account with `sudo` privileges.
- Your server has an internet connection.

### **Verify your Debian version**

Run:

```
cat /etc/os-release
```

This displays information about the installed operating system.

You should see information indicating Debian 13 (Trixie), including a version identifier such as:

```
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
```

The `/etc/os-release` file is a standardized Linux file containing operating system identification information.

## **2. Update the system**

Before installing new software, update your package index and install any pending upgrades.

```
sudo apt update
sudo apt upgrade
```

### **Understanding the commands**

| Command       | Purpose                                                         |
| ------------- | --------------------------------------------------------------- |
| `sudo`        | Executes a command with elevated privileges.                    |
| `apt`         | Debian's package management interface.                          |
| `apt update`  | Refreshes the local package index from configured repositories. |
| `apt upgrade` | Installs available upgrades for installed packages.             |

Important: `apt update` does not actually upgrade your software. It downloads updated package information. `apt upgrade` applies available package updates.

## **3. Install prerequisite packages**

Docker's official repository requires a few tools for repository management and cryptographic verification.

```
sudo apt install ca-certificates curl
```

### **Package explanations**

| Package           | Purpose                                                                    |
| ----------------- | -------------------------------------------------------------------------- |
| `ca-certificates` | Provides trusted certificate authorities used to verify TLS connections.   |
| `curl`            | Transfers data from URLs, including downloading repository keys and files. |

These packages allow Debian to securely retrieve and verify the software repository information.

## **4. Remove conflicting Docker packages**

Debian or other installations may contain packages that conflict with Docker's official packages. On a fresh installation, these are unlikely to be present, but checking is useful.

Run:

```
sudo apt remove docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc
```

### **What this does**

This attempts to remove potentially conflicting packages.

- `docker.io` – Debian-packaged Docker Engine
- `docker-compose` – Older standalone Compose package
- `docker-doc` – Docker documentation package
- `docker-buildx` – Potentially conflicting Buildx package
- `podman-docker` – Podman compatibility layer for Docker commands
- `containerd` – Container runtime that may conflict with Docker's bundled version
- `runc` – Container runtime component

On a fresh installation, it is normal for some or all of these packages to not be installed.

This command does not intentionally delete your personal files or your homelab directories.

## **5. Create the APT keyring directory**

Linux repositories can use cryptographic signing keys to verify the authenticity of package metadata.

First, create the directory where Debian will store repository keys:

```
sudo install -m 0755 -d /etc/apt/keyrings
```

### **Understanding the command**

| Component           | Purpose                                                    |
| ------------------- | ---------------------------------------------------------- |
| `sudo`              | Execute as root                                            |
| `install`           | Copy files or create directories while setting permissions |
| `-m 0755`           | Set permissions to 755                                     |
| `-d`                | Create a directory instead of installing a file            |
| `/etc/apt/keyrings` | Destination directory for repository signing keys          |

### **What are permissions&#x20;**`0755`**?**

Linux permissions control what users can do with files and directories.

`0755` represents:

| Owner   | Group   | Others  |
| ------- | ------- | ------- |
| Read    | Read    | Read    |
| Write   | —       | —       |
| Execute | Execute | Execute |

For a directory, execute permission allows users to access or traverse it.

This makes the directory accessible to users for reading and traversal, while only its owner can modify its contents.

## **6. Download Docker's official GPG key**

Download Docker's signing key into the APT keyring directory.

```
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```

### **Understanding the command**

| Argument                       | Purpose                                          |
| ------------------------------ | ------------------------------------------------ |
| `sudo`                         | Execute with elevated privileges                 |
| `curl`                         | Retrieve content from a URL                      |
| `-f`                           | Fail on HTTP errors                              |
| `-s`                           | Silent mode                                      |
| `-S`                           | Display errors even when silent                  |
| `-L`                           | Follow redirects                                 |
| URL                            | Location of Docker's official signing key        |
| `-o`                           | Write the downloaded content to a specified file |
| `/etc/apt/keyrings/docker.asc` | Destination of the downloaded key                |

### **Why is the key necessary?**

APT repositories can provide packages that contain executable code. Cryptographic signatures allow APT to verify that repository metadata was signed by a trusted key.

The key itself does not make the software safe, but it helps verify the integrity and authenticity of the repository's signed information.

## **7. Set permissions on the signing key**

Run:

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### **Understanding the command**

| Component                      | Purpose                 |
| ------------------------------ | ----------------------- |
| `chmod`                        | Change file permissions |
| `a`                            | All users               |
| `+r`                           | Add read permission     |
| `/etc/apt/keyrings/docker.asc` | Target file             |

APT needs to be able to read the signing key when validating the repository.

## **8. Add Docker's official APT repository**

Debian normally retrieves software from repositories configured on the system.

Instead of relying on Debian's own Docker package, we will add Docker's official repository.

Run:

```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

### **Understanding the command**

This command creates a repository configuration file at:

```
/etc/apt/sources.list.d/docker.sources
```

The file tells APT where to retrieve Docker packages and how to verify the repository.

| Configuration        | Purpose                                          |
| -------------------- | ------------------------------------------------ |
| `Types: deb`         | Specifies binary package repository data         |
| `URIs:`              | Specifies the repository location                |
| `Suites:`            | Specifies the Debian release codename            |
| `Components: stable` | Selects the stable repository channel            |
| `Architectures:`     | Restricts packages to your system architecture   |
| `Signed-By:`         | Specifies the key used to verify this repository |

### **What is&#x20;**`tee`**?**

`tee` reads input and writes it to a file while also displaying it in the terminal.

We use `sudo tee` because the file is located in `/etc`, a system directory requiring elevated permissions.

### **What is&#x20;**`<<EOF`**?**

This is called a here-document.

It allows you to provide multiple lines of input to a command without manually opening an editor.

The shell passes everything between the opening `EOF` and closing `EOF` to `tee`.

### **What is&#x20;**`$(...)`**?**

This is command substitution. The shell executes the command inside the parentheses and inserts its output into the text.

#### **Debian codename**

```
$(. /etc/os-release && echo "$VERSION_CODENAME")
```

- `. /etc/os-release` loads operating system information into the shell.
- `&&` executes the next command only if the first command succeeds.
- `echo "$VERSION_CODENAME"` prints the Debian codename.

For Debian 13, the codename is `trixie`.

#### **System architecture**

```
$(dpkg --print-architecture)
```

This prints the system's Debian package architecture, typically `amd64` on standard x86-64 systems.

The command dynamically inserts the architecture into the repository configuration.

### **Verify the repository configuration**

Run:

```
cat /etc/apt/sources.list.d/docker.sources
```

You should see something similar to:

```
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: trixie
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
```

The architecture and codename may differ depending on your hardware and Debian version.

## **9. Update the APT package index**

Now that Docker's repository has been added, update the package index again.

```
sudo apt update
```

### **What happens?**

APT reads the repository configurations on your system, contacts the configured repositories, and downloads updated package metadata.

This allows your system to recognize Docker's packages.

If successful, you should see Docker's repository listed in the output.

## **10. Install Docker Engine**

Install the official Docker packages:

```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### **Package breakdown**

| Package                 | Purpose                                                                   |
| ----------------------- | ------------------------------------------------------------------------- |
| `docker-ce`             | Docker Community Edition Engine, the daemon that manages containers       |
| `docker-ce-cli`         | Command-line interface used to communicate with Docker                    |
| `containerd.io`         | Container runtime responsible for managing container lifecycle operations |
| `docker-buildx-plugin`  | Advanced image building capabilities                                      |
| `docker-compose-plugin` | Allows managing multi-container applications using `docker compose`       |

### **What is Docker Engine?**

Docker Engine is the core software that manages the containerization environment.

It is composed of components that work together:

- **Docker daemon (**`dockerd`**)** – Manages containers, images, networks and volumes.
- **Docker CLI (**`docker`**)** – The command-line tool used to communicate with the daemon.
- **Container runtime (**`containerd`**)** – Manages container lifecycle operations.
- **Buildx** – Provides image-building functionality.
- **Compose** – Allows you to define and manage multi-container applications.

When prompted to confirm the installation, review the packages and press `Y` if everything looks correct.

## **11. Verify Docker is running**

Docker normally starts automatically after installation.

Check its status:

```
sudo systemctl status docker
```

### **Understanding the command**

| Component   | Purpose                                           |
| ----------- | ------------------------------------------------- |
| `systemctl` | Interacts with systemd, the Linux service manager |
| `status`    | Displays the current state of a service           |
| `docker`    | The service being checked                         |

You should see output indicating:

```
Active: active (running)
```

### **If Docker is not running**

Start the service:

```
sudo systemctl start docker
```

### **Enable Docker to start automatically**

```
sudo systemctl enable docker
```

This ensures Docker starts automatically during system boot.

### **Start and enable in one command**

You can also use:

```
sudo systemctl enable --now docker
```

| Option   | Purpose                                                  |
| -------- | -------------------------------------------------------- |
| `enable` | Configure the service to start automatically during boot |
| `--now`  | Start the service immediately                            |

### **Useful service management commands**

| Command                              | Purpose                              |
| ------------------------------------ | ------------------------------------ |
| `sudo systemctl status docker`       | Check Docker status                  |
| `sudo systemctl start docker`        | Start Docker                         |
| `sudo systemctl stop docker`         | Stop Docker                          |
| `sudo systemctl restart docker`      | Restart Docker                       |
| `sudo systemctl enable docker`       | Enable Docker at boot                |
| `sudo systemctl disable docker`      | Disable automatic startup            |
| `sudo systemctl enable --now docker` | Enable and start Docker              |
| `sudo systemctl is-active docker`    | Check whether the service is active  |
| `sudo systemctl is-enabled docker`   | Check whether the service is enabled |

## **12. Test the Docker installation**

Run the official test container:

```
sudo docker run hello-world
```

### **What is happening?**

This command instructs Docker to:

1. Check whether the `hello-world` image exists locally.
2. Download the image from Docker Hub if it does not already exist.
3. Create a container from the image.
4. Execute the container.
5. Display a confirmation message.
6. Exit the container.

Successful installation

If everything works, you should see output explaining that Docker successfully ran the Hello World container.

### **Understanding the command**

| Component     | Purpose                        |
| ------------- | ------------------------------ |
| `docker`      | Docker command-line interface  |
| `run`         | Creates and starts a container |
| `hello-world` | Name of the image to run       |

This is one of the simplest ways to verify that Docker Engine is functional.

## **13. Configure non-root Docker access**

By default, Docker commands require root privileges or `sudo`.

For example:

```
sudo docker ps
```

We can configure Docker so that your regular user can execute Docker commands without `sudo`.

Security warning: Membership in the Docker group effectively grants root-level privileges on the host. A user who can control Docker can generally mount host filesystems, access sensitive files and execute commands with root privileges inside containers that affect the host. Only add trusted users.

### **Create or verify the Docker group**

```
sudo groupadd docker
```

If the group already exists, Linux will report that it already exists. That is normal.

A more idempotent approach is:

```
sudo groupadd -f docker
```

The `-f` option makes the command tolerate an already-existing group.

### **Add your user to the Docker group**

```
sudo usermod -aG docker "$USER"
```

### **Understanding the command**

| Component | Purpose                                              |
| --------- | ---------------------------------------------------- |
| `usermod` | Modifies a user account                              |
| `-a`      | Append to existing supplementary groups              |
| `-G`      | Specify supplementary groups                         |
| `docker`  | Group to add the user to                             |
| `$USER`   | Environment variable containing the current username |

### **Why&#x20;**`-aG`**&#x20;instead of&#x20;**`-G`**?**

Using `-G` without `-a` can replace the user's existing supplementary group memberships.

Using `-aG` appends the Docker group while preserving the user's existing memberships.

### **Apply the group membership**

The group membership change will generally require a new login session.

The recommended approach is to log out of your SSH session or desktop session and log back in.

Alternatively, in the current terminal:

```
newgrp docker
```

This creates a new shell with the updated group membership.

### **Verify group membership**

```
groups
```

You should see `docker` listed among your groups.

Alternatively:

```
id
```

This provides more detailed information about your user identity and group memberships.

### **Test Docker without sudo**

Run:

```
docker run hello-world
```

If successful, Docker should execute without requiring `sudo`.

## **14. Verify Docker Compose**

Docker Compose is included as a plugin in the installation we performed.

Modern Docker installations use:

```
docker compose
```

Rather than the older standalone syntax:

```
docker-compose
```

### **Check the version**

```
docker compose version
```

You should see the installed Docker Compose version.

### **What is Docker Compose?**

Docker Compose is a tool for defining and managing applications that consist of multiple containers.

Instead of manually creating containers with long commands, Compose allows you to define the application's configuration in a YAML file.

For example, a future Homelab application could use:

- One application container
- One database container
- Persistent storage
- A shared network
- Environment variables
- Restart policies

These components can all be defined in a single `compose.yaml` file.

Compose will then manage the deployment of those containers together.

## **15. Verify the Docker CLI and Engine**

Run:

```
docker version
```

This displays information about both the Docker client and server.

### **Expected components**

| Component      | Purpose                                            |
| -------------- | -------------------------------------------------- |
| Client         | The command-line interface you use                 |
| Server         | The Docker daemon running on the host              |
| API Version    | The interface used for client-server communication |
| Engine Version | The installed Docker Engine version                |

If the client is installed but the server is unavailable, Docker may report a connection error.

This usually indicates that the Docker daemon is not running or that the client cannot communicate with it.

## **16. Inspect the Docker environment**

Once Docker is installed, a few commands can help you understand the environment.

### **List running containers**

```
docker ps
```

Displays currently running containers.

### **List all containers**

```
docker ps -a
```

Displays running and stopped containers.

### **List downloaded images**

```
docker images
```

Displays Docker images stored locally.

### **List Docker networks**

```
docker network ls
```

Displays Docker networks.

### **List Docker volumes**

```
docker volume ls
```

Displays Docker-managed storage volumes.

### **Inspect Docker's system usage**

```
docker system df
```

Displays the amount of disk space Docker is using for images, containers, volumes and build cache.

### **Inspect Docker's configuration**

```
docker info
```

Displays detailed information about the Docker Engine, including:

- Storage driver
- Container count
- Image count
- Docker version
- Operating system
- Kernel version
- CPU and memory information
- Network configuration

## **17. Understand Docker's filesystem locations**

Docker stores its managed data on the host system.

The default location is:

```
/var/lib/docker/
```

Depending on the Docker version and storage configuration, container runtime data may also reside under `/var/lib/containerd/`.

### **Important Docker directories**

| Directory                     | Purpose                                                                 |
| ----------------------------- | ----------------------------------------------------------------------- |
| `/var/lib/docker/`            | Docker-managed data, including images, containers, volumes and metadata |
| `/var/lib/docker/containers/` | Container metadata and logs                                             |
| `/var/lib/docker/image/`      | Image metadata                                                          |
| `/var/lib/docker/volumes/`    | Docker-managed volumes                                                  |
| `/var/lib/docker/network/`    | Docker network metadata                                                 |
| `/etc/docker/`                | System-wide Docker daemon configuration                                 |

Do not manually delete files from Docker's internal directories.

Docker manages its own storage. Manually removing files can damage containers, images, volumes or internal metadata.

### **Homelab directory structure**

We previously began establishing a directory structure for centralized Docker configurations and application data.

Our initial directories were:

```
/srv/
├── docker/
└── data/
```

These directories will eventually serve as our centralized application management structure.

| Directory      | Intended Purpose                                               |
| -------------- | -------------------------------------------------------------- |
| `/srv/docker/` | Application configurations, Compose files and deployment files |
| `/srv/data/`   | Persistent application data, where deliberately configured     |

These directories are separate from Docker's internal storage. We will configure applications to use them through bind mounts where appropriate.

### **Create the directories**

If you haven't already created them:

```
sudo mkdir -p /srv/docker /srv/data
```

### **Understanding the command**

| Component     | Purpose                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------ |
| `mkdir`       | Creates directories                                                                        |
| `-p`          | Creates parent directories if necessary and doesn't error if the directories already exist |
| `/srv/docker` | Directory for application configurations                                                   |
| `/srv/data`   | Directory for application data                                                             |

## **18. Docker security considerations**

Docker is a powerful system and should be treated as part of your server's privileged infrastructure.

### **Docker group privileges**

Users who belong to the Docker group can generally obtain root-level privileges on the host.

Do not add untrusted users to the Docker group.

### **Exposed container ports**

Docker can publish container ports directly to the host.

For example:

```
docker run -p 8080:80 nginx
```

This publishes port 80 inside the container to port 8080 on the host.

Docker-published ports can bypass firewall rules configured through UFW.

Docker's networking and firewall rules can interact in ways that bypass normal UFW filtering. This is particularly important when we begin exposing services publicly.

Before forwarding ports on the router or exposing applications through Caddy, we will properly understand:

- Docker networking
- Host firewall rules
- Port forwarding
- Reverse proxies
- Container isolation
- VPN access
- The `DOCKER-USER` firewall chain
- Public versus private services

### **Avoid exposing administrative interfaces**

Unless deliberately configured and secured, do not publicly expose:

- SSH
- Docker API
- Docker management interfaces
- Databases
- Monitoring dashboards
- Administrative web interfaces

### **Container isolation is not a complete security boundary**

Containers provide isolation, but they share the host's kernel.

A container is not equivalent to a separate physical machine or fully isolated virtual machine. Container configurations, privileges, mounts, networking and vulnerabilities can affect the security of the host.

## **19. Updating Docker**

Docker is installed through APT, allowing us to manage updates through Debian's package manager.

### **Update the package index**

```
sudo apt update
```

### **Check available Docker upgrades**

```
apt list --upgradable
```

### **Upgrade Docker packages**

```
sudo apt upgrade
```

This updates packages that have available upgrades, including Docker if an upgrade is available.

Alternatively, to explicitly upgrade Docker-related packages:

```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

APT will determine whether newer versions are available and install them as appropriate.

### **Verify after upgrading**

```
docker version
```

```
docker compose version
```

```
sudo systemctl status docker
```

## **20. Troubleshooting**

### **Docker daemon is not running**

**Error example:**

```
Cannot connect to the Docker daemon
```

Check the service:

```
sudo systemctl status docker
```

Start it if necessary:

```
sudo systemctl start docker
```

### **Permission denied when running Docker**

**Error example:**

```
permission denied while trying to connect to the Docker daemon socket
```

Check your group memberships:

```
groups
```

If the Docker group is missing:

```
sudo usermod -aG docker "$USER"
```

Log out and log back in.

### **Docker repository errors**

If APT reports errors involving Docker's repository:

Check the repository file:

```
cat /etc/apt/sources.list.d/docker.sources
```

Check the keyring:

```
ls -l /etc/apt/keyrings/docker.asc
```

Refresh the package index:

```
sudo apt update
```

### **Docker container is not running**

List all containers:

```
docker ps -a
```

Inspect a specific container:

```
docker inspect CONTAINER_NAME
```

Replace `CONTAINER_NAME` with the actual container name or ID.

View its logs:

```
docker logs CONTAINER_NAME
```

Follow the logs in real time:

```
docker logs -f CONTAINER_NAME
```

### **Docker service logs**

View the Docker daemon logs:

```
sudo journalctl -u docker
```

View the most recent logs:

```
sudo journalctl -u docker -n 50
```

Follow logs in real time:

```
sudo journalctl -u docker -f
```

| Command      | Purpose                            |
| ------------ | ---------------------------------- |
| `journalctl` | Reads logs from systemd's journal  |
| `-u docker`  | Filters logs to the Docker service |
| `-n 50`      | Displays the last 50 lines         |
| `-f`         | Follows logs as they are generated |

## **21. Installation checklist**

- Debian 13 installed
- System updated
- Prerequisite packages installed
- Conflicting packages removed or checked
- APT keyring directory created
- Docker GPG key downloaded
- Docker GPG key permissions configured
- Docker APT repository added
- APT package index updated
- Docker Engine installed
- Docker service verified
- Docker enabled at boot
- `hello-world` test completed successfully
- Docker group configured
- Docker Compose verified
- Docker CLI and Engine verified
- Docker environment inspected
- `/srv/docker/` and `/srv/data/` created

## **22. Official documentation**

- [[Docker Engine Installation – Debian](https://docs.docker.com/engine/install/debian/?utm_source=chatgpt.com)](https://docs.docker.com/engine/install/debian/?utm_source=chatgpt.com)
- [[Docker Engine Post-installation Steps](https://docs.docker.com/engine/install/linux-postinstall/?utm_source=chatgpt.com)](https://docs.docker.com/engine/install/linux-postinstall/?utm_source=chatgpt.com)
- [[Docker Compose Documentation](https://docs.docker.com/compose/?utm_source=chatgpt.com)](https://docs.docker.com/compose/?utm_source=chatgpt.com)
- [[Docker Networking](https://docs.docker.com/engine/network/?utm_source=chatgpt.com)](https://docs.docker.com/engine/network/?utm_source=chatgpt.com)
- [[Docker Storage](https://docs.docker.com/engine/storage/?utm_source=chatgpt.com)](https://docs.docker.com/engine/storage/?utm_source=chatgpt.com)
- [[Docker Security](https://docs.docker.com/engine/security/?utm_source=chatgpt.com)](https://docs.docker.com/engine/security/?utm_source=chatgpt.com)

Installation complete.

Docker Engine and Docker Compose are now installed on the Debian server. The environment is ready for us to begin learning container fundamentals, deploying applications and building the rest of the homelab.

Installation steps are based on Docker's official Debian installation documentation. The firewall and security cautions are important before publicly exposing any container services.