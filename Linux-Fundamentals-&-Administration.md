## Package Management

Debian uses APT (Advanced Package Tool) to manage software packages, allowing users to install, update, remove, and maintain software directly from configured repositories.

APT simplifies software management by automatically handling dependencies, meaning it can locate and install the additional packages required for a program to function properly. Packages are typically downloaded from Debian's repositories, which contain software that has been packaged, maintained, and distributed for the operating system.

# Linux Command Reference

This page serves as a reference for basic Linux commands used for typical system administration and day-to-day operating system usage in Debian. Commands are organized by function to make them easier to find and reference as needed.

## Filesystem Navigation

- `pwd` — Displays the current working directory.
- `ls` — Lists files and directories in the current or specified directory.
  - `ls -l` — Displays files in long listing format.
  - `ls -a` — Displays hidden files and directories.
  - `ls -lh` — Displays file sizes in human-readable format.
  - `ls -lah` — Combines long listing, hidden files, and human-readable sizes.
- `cd` — Changes the current working directory.
  - `cd /path` — Navigates to a specified directory.
  - `cd ..` — Moves up one directory.
  - `cd ~` — Navigates to the current user's home directory.
  - `cd -` — Returns to the previous working directory.

## File & Directory Manipulation

- `mkdir` — Creates directories.
  - `mkdir folder` — Creates a directory.
  - `mkdir -p path/to/folder` — Creates nested directories as needed.
- `rmdir` — Removes empty directories.
- `touch` — Creates an empty file or updates an existing file's timestamps.
- `cp` — Copies files and directories.
  - `cp file destination` — Copies a file.
  - `cp -r directory destination` — Copies a directory and its contents.
  - `cp -i file destination` — Prompts before overwriting.
- `mv` — Moves or renames files and directories.
- `rm` — Removes files and directories.
  - `rm file` — Removes a file.
  - `rm -r directory` — Recursively removes a directory and its contents.
  - `rm -i file` — Prompts before removal.
- `ln` — Creates links between files.
  - `ln file link` — Creates a hard link.
  - `ln -s target link` — Creates a symbolic link.
- `file` — Identifies a file's type.
- `stat` — Displays detailed file metadata.
- `basename` — Extracts the filename from a path.
- `dirname` — Extracts the directory portion of a path.

## Viewing & Reading Files

- `cat` — Displays file contents.
- `less` — Views files interactively, allowing scrolling and searching.
- `more` — Displays file contents one page at a time.
- `head` — Displays the beginning of a file.
  - `head -n 20 file` — Displays the first 20 lines.
- `tail` — Displays the end of a file.
  - `tail -n 20 file` — Displays the last 20 lines.
  - `tail -f file` — Continuously displays new lines as they are appended.
- `wc` — Counts lines, words, and characters.
  - `wc -l file` — Counts lines.
- `nl` — Displays file contents with numbered lines.
- `od` — Displays file contents in octal or other formats.

## Text Editing & Processing

- `nano` — Opens a simple terminal-based text editor.
- `grep` — Searches for matching text within files.
  - `grep "text" file` — Searches for a specific string.
  - `grep -i "text" file` — Ignores case.
  - `grep -r "text" directory` — Recursively searches directories.
- `sort` — Sorts lines of text.
- `uniq` — Removes or identifies adjacent duplicate lines.
- `cut` — Extracts specific fields or characters from text.
- `tr` — Translates or removes characters.
- `sed` — Processes and modifies text, including substitutions.
- `awk` — Processes and extracts structured text data.
- `diff` — Compares the contents of files.
- `tee` — Writes input to both a file and standard output.
- `xargs` — Converts input into arguments for another command.
- `paste` — Combines lines or columns from files.
- `join` — Combines files based on matching fields.
- `printf` — Formats and prints text.
- `echo` — Prints text to the terminal.

## File Searching

- `find` — Searches for files and directories based on criteria.
  - `find /path -name "file"` — Searches by filename.
  - `find /path -type f` — Searches for files.
  - `find /path -type d` — Searches for directories.
- `which` — Locates an executable in the user's PATH.
- `whereis` — Locates binary files, source files, and manual pages for a command.
- `command -v` — Identifies how a command is resolved by the shell.

## Permissions & Ownership

- `chmod` — Changes file and directory permissions.
  - `chmod 755 file` — Sets read, write, and execute permissions for the owner; read and execute for others.
  - `chmod 644 file` — Sets read and write permissions for the owner; read-only for others.
- `chown` — Changes file or directory ownership.
  - `chown user file` — Changes file ownership.
  - `chown user:group file` — Changes ownership and group.
  - `chown -R user:group directory` — Recursively changes ownership.
- `chgrp` — Changes group ownership.
- `umask` — Controls default permissions assigned to newly created files and directories.

## Users & Groups

- `whoami` — Displays the current username.
- `id` — Displays user and group IDs.
- `who` — Displays currently logged-in users.
- `w` — Displays logged-in users and their activity.
- `users` — Displays currently logged-in usernames.
- `groups` — Displays the groups associated with a user.
- `passwd` — Changes a user's password.
- `su` — Switches to another user.
- `sudo` — Executes commands with elevated privileges when authorized.
- `useradd` — Creates a user account.
- `usermod` — Modifies an existing user account.
- `userdel` — Deletes a user account.
- `groupadd` — Creates a group.
- `groupmod` — Modifies a group.
- `groupdel` — Deletes a group.
- `adduser` — Debian utility for creating and managing user accounts.
- `addgroup` — Debian utility for creating and managing groups.
- `deluser` — Debian utility for removing user accounts.
- `delgroup` — Debian utility for removing groups.

## Package Management

- `apt` — Debian's high-level package management tool.
  - `apt update` — Refreshes package index information from configured repositories.
  - `apt upgrade` — Upgrades installed packages.
  - `apt install package` — Installs a package.
  - `apt remove package` — Removes a package while retaining certain configuration files.
  - `apt purge package` — Removes a package and its system configuration files.
  - `apt autoremove` — Removes packages that are no longer needed as dependencies.
  - `apt search package` — Searches for packages.
  - `apt show package` — Displays package information.
- `apt-get` — Lower-level APT interface commonly used in scripts and automation.
- `apt-cache` — Queries package metadata and package cache information.
- `dpkg` — Manages Debian packages at the package database level.
  - `dpkg -l` — Lists installed packages.
  - `dpkg -i file.deb` — Installs a local Debian package.
  - `dpkg -r package` — Removes a package.
  - `dpkg -L package` — Lists files installed by a package.
  - `dpkg -S file` — Identifies which package owns a file.

## Processes & System Resources

- `ps` — Displays running processes.
  - `ps aux` — Displays a detailed listing of running processes.
- `top` — Interactive view of running processes and system resource usage.
- `pgrep` — Searches for processes by name or other criteria.
- `pidof` — Identifies process IDs associated with a program.
- `kill` — Sends a signal to a process.
- `killall` — Sends a signal to processes matching a name.
- `nice` — Starts a process with a specified scheduling priority.
- `renice` — Changes the scheduling priority of a running process.
- `free` — Displays memory usage.
  - `free -h` — Displays memory usage in human-readable format.
- `uptime` — Displays system uptime and load averages.
- `vmstat` — Displays virtual memory and system performance statistics.
- `watch` — Repeatedly executes a command and displays its output.
- `time` — Measures the execution time of a command.

## System Services & systemd

- `systemctl` — Manages system services and systemd units.
  - `systemctl status service` — Displays service status.
  - `systemctl start service` — Starts a service.
  - `systemctl stop service` — Stops a service.
  - `systemctl restart service` — Restarts a service.
  - `systemctl reload service` — Reloads service configuration when supported.
  - `systemctl enable service` — Enables a service to start automatically at boot.
  - `systemctl disable service` — Prevents a service from starting automatically at boot.
  - `systemctl enable --now service` — Enables and starts a service.
  - `systemctl list-units` — Lists loaded systemd units.
  - `systemctl list-units --type=service` — Lists loaded service units.
- `journalctl` — Reads logs collected by systemd's journal.
  - `journalctl -b` — Displays logs from the current boot.
  - `journalctl -u service` — Displays logs for a specific service.
  - `journalctl -f` — Follows new log entries.
  - `journalctl -p err` — Displays error-priority messages.
- `service` — Legacy service management interface, commonly used for compatibility.

## System Information

- `uname` — Displays kernel and system information.
  - `uname -a` — Displays detailed kernel and system information.
- `hostname` — Displays or sets the system hostname.
- `hostnamectl` — Displays or manages system hostname and related information.
- `date` — Displays or sets the system date and time.
- `timedatectl` — Displays or manages system time and timezone settings.
- `lscpu` — Displays CPU information.
- `lsblk` — Displays block devices and storage layout.
- `lspci` — Displays PCI hardware information.
- `lsusb` — Displays USB device information.
- `lsmem` — Displays memory ranges and information.
- `dmesg` — Displays kernel ring buffer messages.
- `sysctl` — Displays or modifies kernel parameters.
- `env` — Displays environment variables.
- `printenv` — Displays environment variables.
- `history` — Displays previously executed shell commands.

## Storage & Filesystems

- `df` — Displays filesystem disk space usage.
  - `df -h` — Displays disk space in human-readable format.
- `du` — Displays disk usage of files and directories.
  - `du -sh directory` — Displays the total size of a directory.
- `lsblk` — Displays block devices and their relationships.
- `blkid` — Displays filesystem identifiers and attributes.
- `mount` — Mounts a filesystem.
- `umount` — Unmounts a filesystem.
- `findmnt` — Displays mounted filesystems and mount information.
- `fdisk` — Manages disk partition tables.
- `parted` — Manages disk partitions.
- `mkfs` — Creates a filesystem.
- `fsck` — Checks and repairs filesystems when appropriate.
- `mkswap` — Creates a swap area.
- `swapon` — Enables swap.
- `swapoff` — Disables swap.
- `fstrim` — Discards unused blocks on supported storage devices.
- `sync` — Flushes pending filesystem data to storage.

## Networking

- `ip` — Displays and manages network interfaces, addresses, and routes.
  - `ip addr` — Displays network interface addresses.
  - `ip link` — Displays network interfaces.
  - `ip route` — Displays routing information.
- `ping` — Tests network reachability using ICMP.
- `ss` — Displays socket and network connection information.
  - `ss -tuln` — Displays listening TCP and UDP sockets.
  - `ss -tulpn` — Displays listening sockets and associated processes when permissions allow.
- `curl` — Transfers data to or from URLs and is commonly used to test HTTP services.
- `wget` — Downloads files from network locations.
- `ip neigh` — Displays neighbor and ARP-related information.
- `resolvectl` — Displays DNS resolution information when systemd-resolved is in use.

## SSH & Remote Access

- `ssh` — Connects to remote systems using Secure Shell.
- `scp` — Copies files between systems using SSH.
- `sftp` — Transfers files interactively using SSH.
- `ssh-keygen` — Generates SSH key pairs.
- `ssh-agent` — Manages SSH identities for authentication.
- `ssh-add` — Adds SSH keys to an SSH agent.

## Archives & Compression

- `tar` — Creates and extracts archives.
  - `tar -cvf archive.tar directory` — Creates an uncompressed archive.
  - `tar -xvf archive.tar` — Extracts an archive.
  - `tar -czvf archive.tar.gz directory` — Creates a gzip-compressed archive.
  - `tar -xzvf archive.tar.gz` — Extracts a gzip-compressed archive.
- `gzip` — Compresses files using gzip.
- `gunzip` — Decompresses gzip files.

## Shell & Command Utilities

- `clear` — Clears the terminal screen.
- `exit` — Exits the current shell.
- `logout` — Logs out of a login shell.
- `alias` — Creates command aliases.
- `unalias` — Removes command aliases.
- `source` — Executes commands from a file within the current shell.
- `export` — Sets environment variables for the current shell and child processes.
- `set` — Displays or modifies shell options and variables.
- `unset` — Removes shell variables or functions.
- `man` — Opens a command's manual page.
- `help` — Displays help for shell built-in commands.
- `reset` — Resets terminal state.
- `history` — Displays command history.
- `Ctrl+C` — Interrupts the foreground command.
- `Ctrl+D` — Sends end-of-input or exits the shell when appropriate.
- `Ctrl+Z` — Suspends a foreground process.
- `Tab` — Autocompletes commands, filenames, and paths.

## Input, Output & Pipes

- `>` — Redirects output to a file, overwriting its contents.
- `>>` — Appends output to a file.
- `<` — Redirects a file as command input.
- `2>` — Redirects standard error to a file.
- `2>>` — Appends standard error to a file.
- `&>` — Redirects standard output and standard error to a file in Bash.
- `|` — Pipes the output of one command into another.
- `&&` — Executes the next command only if the previous command succeeds.
- `||` — Executes the next command only if the previous command fails.
- `;` — Executes commands sequentially regardless of the previous command's result.

## Scheduling & Background Tasks

- `crontab` — Manages scheduled tasks using cron.
- `sleep` — Delays execution for a specified period.
- `nohup` — Runs a command that can continue after a terminal session closes.
- `jobs` — Displays jobs associated with the current shell.
- `bg` — Resumes a suspended job in the background.
- `fg` — Resumes or brings a job to the foreground.

## Shutdown & Reboot

- `shutdown` — Shuts down or restarts the system.
  - `shutdown -h now` — Shuts down immediately.
  - `shutdown -r now` — Restarts immediately.
  - `shutdown -h +10` — Schedules shutdown in 10 minutes.
- `reboot` — Restarts the system.
- `poweroff` — Powers off the system.
- `halt` — Stops the system.
- `systemctl reboot` — Restarts the system using systemd.
- `systemctl poweroff` — Powers off the system using systemd.

## Commands Requiring Additional Packages

The following commands are commonly useful but may not be available on a minimal Debian installation. They can be installed through APT when needed.

### Filesystem & File Searching

- `tree` — Displays directory structures in a tree format.
- `locate` — Searches a database of file paths.
- `updatedb` — Updates the file database used by locate.

### Text Editing & Processing

- `vim` — Advanced terminal-based text editor.
- `xxd` — Displays file contents in hexadecimal format.

### Permissions & Access Control

- `getfacl` — Displays access control lists.
- `setfacl` — Modifies access control lists.

### Processes & System Resources

- `htop` — Interactive process monitor.
- `lsof` — Lists open files and associated processes.
- `iotop` — Displays disk I/O activity by process.

### Networking & Troubleshooting

- `traceroute` — Displays the route packets take to a destination.
- `tracepath` — Traces the path to a network destination.
- `dig` — Performs DNS queries.
- `nslookup` — Queries DNS servers.
- `host` — Performs DNS lookups.
- `nmcli` — Manages NetworkManager connections.
- `ethtool` — Displays and manages Ethernet device settings.
- `arp` — Displays or manages ARP information.
- `netstat` — Displays network connections and statistics (legacy utility).
- `ifconfig` — Displays or configures network interfaces (legacy utility).
- `route` — Displays or manages routing information (legacy utility).
- `nc` — Netcat utility for network connections and testing.
- `tcpdump` — Captures and analyzes network traffic.
- `nmap` — Scans networks and hosts for ports and services.

### Archives & Compression

- `zip` — Creates ZIP archives.
- `unzip` — Extracts ZIP archives.
- `xz` — Compresses or decompresses files using XZ.
- `zstd` — Compresses or decompresses files using Zstandard.

### Scheduling & Background Tasks

- `cron` — Background service responsible for executing scheduled tasks.
- `at` — Schedules a command for a specific future time.

### Documentation & Utilities

- `info` — Opens GNU documentation when available.
- `apropos` — Searches manual page descriptions for a keyword.
- `whatis` — Displays a brief description of a command.
- `man -k` — Searches manual page descriptions.

## Notes

- Commands may vary in availability depending on the installed packages and the configuration of the system.
- Some commands listed in the additional packages section may already be installed.
- Commands such as `rm`, `chmod`, `chown`, `mkfs`, `fdisk`, `fsck`, and recursive deletion operations should be used carefully, as incorrect usage can result in data loss or system damage.
- `ip` is the modern replacement for many older networking utilities such as `ifconfig` and `route`.
- `ss` is generally preferred over `netstat` on modern Linux systems.
- `systemctl` and `journalctl` are important tools for managing and troubleshooting Debian systems using systemd.