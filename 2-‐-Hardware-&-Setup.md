# Hardware

This homelab is initially being deployed on an older Acer Predator Helios 300 laptop repurposed as a dedicated server.

Device: Acer Predator Helios 300

CPU: Intel Core i7-8750H

GPU: NVIDIA GeForce GTX 1060

RAM: 16GB

Role: Self-hosted services and infrastructure lab

The laptop is being repurposed to provide a dedicated environment for deploying, configuring, and managing self-hosted applications and infrastructure services.

# Operating System Installation
**OS Selection**

I chose Debian 13.8.0 as the operating system for this homelab. Debian provides a stable Linux environment suitable for server administration, self-hosted services, containerization, and infrastructure management.

The installation was performed using the Debian Netinst ISO, written to a 32GB USB drive using Rufus. The existing operating system was overwritten during installation.

## Installation Process

The installation process was relatively straightforward, even as a first-time Debian user. One of the initial challenges was identifying the correct network interface during the installation process to establish network connectivity.

I opted to use the graphical installer while configuring the system as a CLI-only server.

During the software selection phase, I made the following selections:

🔴Unchecked: Debian desktop environment 

🔴Unchecked: GNOME

🟢Checked: SSH server

🟢Checked: Standard system utilities

This gives you a minimal server installation without a graphical desktop environment, while retaining the standard system administration tools and SSH capability.


