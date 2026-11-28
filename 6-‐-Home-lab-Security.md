# 1 - SSH Security

Default sshd configuration:
* permitrootlogin without-password
* pubkeyauthentication yes
* passwordauthentication yes
* permitemptypasswords no

### 1.1: Generate an SSH Key
Creating a SHA256 public/private ssh key for my desktop to access the server securely

My desktop is Win11; Generate a key in Powershell using `ssh-keygen -t ed25519`.

### 1.2: Installing your Public Key
On your Windows PowerShell terminal, run the following, replacing `USER`, `SERVER-IP`, and `id_ed25519.pub` with your username, Debian server IP, and your saved pubkey file name:

`type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh USER@SERVER-IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"`

### 1.3: Key Authentication Test
Open a new PowerShell window on Windows and connect, forcing the connection to use your SSH key:

`ssh -i $env:USERPROFILE\.ssh\PRIVATEKEY -o IdentitiesOnly=yes USER@SERVER-IP`

Make sure to replace  the variable names. If you set a key passphrase, you may be prompted for it. You should not be prompted for your Debian account password.

### 2: Creating a Hardened SSH Configuration
I used this command to create the config: `sudo nano /etc/ssh/sshd_config.d/99-homelab-hardening.conf`

I used a dedicated configuration file instead of modifying the main sshd_config.

**Why?**
- Keeps our security settings separate from Debian's default configuration.
- Easier to identify and modify our settings later.
- Easier to revert if something breaks.
- Keeps configuration modular.

The 99- is a naming convention for organization and ordering. It does not guarantee overriding earlier settings because OpenSSH generally uses the first value encountered for many configuration directives.

I then entered these configurations:

* PasswordAuthentication no
* KbdInteractiveAuthentication no
* PermitRootLogin no
* PubkeyAuthentication yes

Then we test the config using `sudo sshd -t` to validate the changes to prevent malformed configurations to critical services.

* If it returns nothing, the syntax check passed.
* If it reports an error, we correct it before applying the configuration.

After the syntax check passes, reload sshd using `sudo systemctl reload ssh`

**Why reload instead of restart?**

systemctl is Debian's interface for managing services through systemd.
- reload tells the service to reload its configuration without unnecessarily terminating the service.
- restart stops and starts the service again.

A reload is sufficient for these SSH configuration changes.

Next, we verify the current active ssh configuration.

Using this command we can check the active ssh configuration, and filter it down to the changes we just made:

`sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication'`

This is because the file we edited is not necessarily the configuration SSH actually uses. Other configuration files, defaults, or directives may affect the final result.

`sshd -T` outputs the effective configuration, and grep filters it to the settings we're interested in.

It returns with:
* permitrootlogin no
* pubkeyauthentication yes
* passwordauthentication no
* kbdinteractiveauthentication no

# 2 - Firewall 
SSH hardening controls who can authenticate. A firewall controls which network traffic can reach services in the first place.

Right now, the server runs SSH, Immich, Uptime Kuma and Docker. Even if these services aren't deliberately exposed to the internet, applications listening on network interfaces may be reachable by other devices on the server's LAN.

We'll configure a host firewall, but there's an important complication: Docker can bypass or interact unexpectedly with UFW's firewall rules. Docker manages its own networking rules, including port publishing. So we need to understand what is exposed before we blindly enable a firewall.

### 2.1 - Inspecting network exposure
Before installing or configuring firewall rules, identify what is listening.

Run on Debian:
`sudo ss -tulpn`

What this command does:
- ss — displays socket information.
- -t — TCP sockets.
- -u — UDP sockets.
- -l — listening sockets.
- -p — shows associated processes.
- -n — displays numeric addresses and ports instead of resolving names.
This tells us which services are listening for incoming connections.

We can then use `sudo docker ps --format "table {{.Names}}\t{{.Ports}}"` to display Docker's published ports, which is particularly important because Docker networking doesn't always follow UFW's normal filtering behavior.

### 2.2 - Inspecting Docker firewall rules

Docker manages its own iptables rules to handle container networking, port forwarding, and traffic filtering. This can cause traffic to bypass UFW's normal filtering rules, meaning ports published by Docker containers may still be accessible even when UFW blocks them.

We can inspect Docker's firewall rules to better understand how traffic is being handled.

Run on Debian:

    sudo iptables -L DOCKER -n -v

What this command does:
- iptables — manages and displays IPv4 firewall rules.
- -L — lists rules within a specified chain.
- DOCKER — specifies the Docker-managed chain being inspected.
- -n — displays addresses and ports numerically.
- -v — provides more detailed rule information, including packet counts.

Docker also creates a DOCKER-USER chain, which allows administrators to add firewall rules that apply to Docker network traffic.

Inspect the chain:

    sudo iptables -L DOCKER-USER -n -v

If the chain is empty, Docker hasn't necessarily left traffic unprotected. It means there are currently no additional rules configured within that chain.

We can also inspect IPv6 Docker rules:

    sudo ip6tables -L DOCKER-USER -n -v

### 2.3 - Installing and configuring UFW

UFW (Uncomplicated Firewall) provides a simplified interface for managing Linux firewall rules. Rather than manually managing iptables rules, UFW allows us to define which traffic is allowed or denied through straightforward commands.

Install UFW:

    sudo apt install ufw

Before enabling the firewall, we need to configure the rules necessary to maintain remote access and allow intended services.

### 2.4 - Configuring firewall rules

By default, we want to deny unsolicited incoming connections while allowing outgoing traffic.

Set the default policies:

    sudo ufw default deny incoming
    sudo ufw default allow outgoing

Because the server is managed over SSH, we need to explicitly allow SSH traffic before enabling the firewall.

Allow SSH:

    sudo ufw allow OpenSSH

This rule allows incoming connections using the SSH service profile, typically TCP port 22.

If SSH is configured to use a different port, that port needs to be allowed instead.

### 2.5 - Enabling the firewall

Once the required rules have been configured, we can enable UFW.

    sudo ufw enable

UFW may warn that enabling the firewall could disrupt existing SSH connections. Since we have already configured the SSH rule, we can proceed.

Check the firewall status:

    sudo ufw status verbose

This displays the current firewall state, default policies, and configured rules.

### 2.6 - Verifying firewall configuration

After enabling UFW, we can verify that the rules are applied correctly.

    sudo ufw status numbered

This displays firewall rules with their associated rule numbers, making it easier to review or remove specific rules later.

We can also review the underlying firewall rules:

    sudo iptables -S

    sudo ip6tables -S

These commands display the active IPv4 and IPv6 firewall rules, respectively.

However, Docker may still publish container ports in ways that bypass UFW's normal filtering. Enabling UFW alone does not guarantee that Docker-published ports are restricted.

We need to account for Docker's networking separately before relying on UFW to control access to containerized services.

### 2.7 - Docker and UFW considerations

Docker's port publishing functionality can interact with UFW in ways that bypass its normal filtering behavior. For example, a container published using `-p 8080:80` may be accessible from other devices even if UFW denies incoming traffic to port 8080.

This is because Docker modifies firewall rules directly to handle published ports.

Before exposing services outside the local network, we need to understand how Docker's port publishing and firewall rules interact.

For now, we will avoid publicly exposing services until we have configured and verified the necessary firewall protections.

