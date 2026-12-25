# autossh

Highly customizable AutoSSH docker container.

## Overview

**autossh** is a small lightweight (~15MB) image that attempts to provide a secure way to establish an SSH Tunnel without including your keys in the image itself or linking to the host.

This is an attempt to provide an updated, hardened drop-in replacement for the original autossh container of [jnovack/autossh](https://github.com/jnovack/autossh).

Below the original description:

> There are thousands of *autossh* docker containers, why use this one? I hope you find it easier to use. It is smaller, more customizable, an automated build, easy to use, and I hope you learn something. I tried to follow standards and established conventions where I could to make it easier to understand and copy and paste lines from this project to others to grow your knowledge!

## Description

``autossh`` is a program to start a copy of ssh and monitor it, restarting it as necessary should it die or stop passing traffic.

Before we begin, I want to define some terms.

- *local* - THIS docker container.

- *target* - The endpoint and ultimate destination of the tunnel.

- *remote* - The 'middle-man', or proxy server you are tunnelling through to get to your *target*.

- *source* - The initial endpoint you are starting from that does not have access to the *target* endpoint, but does have access to the *remote* endpoint.

The *local* machine is USUALLY the same as the *target* but since we are using Docker, we have to abstract out the *local* container from the *target* endpoint where we want **autossh** to land. Normally, this is where **autossh** is usually run from.

Typically, the *target* can be on a Home LAN segment without a publicly addressible IP address; whereas the *remote* machine has an address that is reachable by both *target* and *source*. And *source* can only reach *remote*.

```text
target ---> |firewall| >--- remote ---< |firewall| <--- source
10.1.1.101               203.0.113.10            192.168.1.101
```

The *target* (running **autossh**) connects up to the *remote* server and keeps a tunnel alive so that *source* can proxy through *remote* and reach resources on *target*.  Think of it as "long distance port-forwarding".


## Samples

### docker-compose.yml

Tldr: here are some examples used in production workloads. Feel free to adopt to your needs. Please refer to the [Setup section](#setup) for more details.

```yml
version: '3.7'

services:
  ssh-to-docker-host:
    image: ghcr.io/firesoft-de/autossh
    container_name: autossh-ssh-to-docker-host
    environment:
      - SSH_REMOTE_USER=autossh            # User on the remote host to connect as
      - SSH_REMOTE_HOST=your.domain.com    # Hostname or IP to connect to
      - SSH_REMOTE_PORT=2222               # SSH Port on the remote machine
      - SSH_TARGET_PORT=10000              # Destination service port on SSH_TARGET_HOST, reached from the container
      - SSH_TUNNEL_PORT=50123              # Listening port on the remote SSH server for the reverse tunnel (-R)
    restart: always
    volumes:
      - /etc/autossh/id_rsa:/id_rsa:ro
      - /etc/autossh/known_hosts:/known_hosts:ro
    dns:
      - 8.8.8.8
      - 1.1.1.1

```

For this reverse tunnel, connections to port `50123` on the remote SSH server are forwarded to port `10000` on `SSH_TARGET_HOST`. If the service runs on the Docker host, use a host address reachable from the container. With bridge networking, the default `localhost` refers to the container, not the Docker host.

### Example

You are running `docker` on *target*, your home computer.  (Note: Linux Docker hosts automatically create a `docker0` interface with `172.17.0.1` so the containers can route to the host and out to other networks.  A container that starts up could have the IP address `172.17.0.2`, for our example.)  You have a Virtual Private Server (VPS) on the Internet that is accessible to all.  This *local* docker container will make a connection to the *remote* VPS and tunnel *remote* port 2222 to *target* port 22.  Any connection to *remote* port 2222 will actually be to the *target* server on port 22. This is known as a "reverse tunnel".

```text
      TARGET_PORT                  REMOTE_PORT    TUNNEL_PORT
 target <--------------- local ------------> remote <--------------- source
 10.1.1.101           172.17.0.2          203.0.113.10        192.168.1.101
```

> The LOCAL (172.17.0.2) device connects to the REMOTE (203.0.113.10) REMOTE_PORT (:22) to create the tunnel on REMOTE (203.0.113.10) TUNNEL_PORT (:11111).
>
> The SOURCE (192.168.1.101) connects to the REMOTE (203.0.113.10) TUNNEL_PORT (:11111) to get to the TARGET (10.1.1.101) TARGET_PORT (:22).

By default, SSH server applications (such as OpenSSH, Dropbear, etc), only permit connections to forwarded ports from the loopback interface (`127.0.0.1`).

This means, you must be authenticated and connected the *remote* and use it as a "jump point" (for a lack of a better term) before proceeding to connect to the tunnel.

In the example above, from the *source*, you first have to open an SSH connection to the *remote* (`203.0.113.10`), then you can continue to connect to the *target* (`10.1.1.101`) by connecting to `127.0.0.1:TUNNEL_PORT`. It is a two-step process.

To make this a one-step process (connecting from *source* to *target* via *remote*), you must make some security changes on the *remote* (not-advised). Please see the [SSH_BIND_IP](#ssh_bind_ip) section below.

#### Disclaimer

By tunneling *remote* port 2222 to *target* port 22, you may be exposing a home server (and by extension, your home network) to the Internet at large, commonly known as "a bad thing(TM)".  Be sure to use appropriately use firewalls, `fail2ban` scripts, non-root access, key-based authentication only, and other security measures as necessary.

## Setup

To start, you will need to generate an SSH key on the Docker host. This will ensure the key for the container is separate from your normal user key in the event there is ever a need to revoke one or the other.

```text
$ ssh-keygen -t rsa -b 4096 -C "autossh" -f autossh_id_rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/.../autossh_id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/.../autossh_id_rsa.
Your public key has been saved in /home/.../autossh_id_rsa.pub.
The key fingerprint is:
00:11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff autossh
The key's randomart image is:
+-----[ RSA 4096]-----+
|     _.-'''''-._     |
|   .'  _     _  '.   |
|  /   (_)   (_)   \  |
| |  ,           ,  | |
| |  \`.       .`/  | |
|  \  '.`'""'"`.'  /  |
|   '.  `'---'`  .'   |
|     '-._____.-'     |
+---------------------+
```

### Setting up known_hosts


The container enables strict SSH host key checking if the configured `known_hosts` file exists. If `SSH_KNOWN_HOSTS_FILE` is unset, it looks for `/known_hosts` inside the container. If the file is missing, strict checking is disabled. For production, always provide a `known_hosts` file containing the remote server's verified host key.

For example, when you forgot to extend your domain or your IP changes, there is the chance that an attacker can hijack one of them. Without host key verification, your autossh container will trust the attacker’s server.


1. **Get the trusted fingerprint.**
   On the remote SSH server, use its trusted console or an already verified connection. For a server that offers an Ed25519 host key, run:

   ```sh
   ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
   ```

   This is the server's public host key, not your personal key or the container's login key.

2. **Collect and verify the host key.**
   On the Docker host, use the same host and port as `SSH_REMOTE_HOST` and `SSH_REMOTE_PORT`. Replace the example values below:

   ```sh
   ssh-keyscan -p 2222 -t ed25519 ssh.example.com > autossh_known_hosts
   ssh-keygen -lf autossh_known_hosts
   ```

   For a non-default SSH port, the entry starts with `[ssh.example.com]:2222`; for port `22`, it starts with `ssh.example.com`. `ssh-keyscan` does not authenticate the server. Only use the file if the scan succeeds and every fingerprint matches the trusted fingerprint from step 1.

3. **Copy and mount the verified file.**
   On the Docker host, install it in the configuration directory (use administrator privileges if needed):

   ```sh
   mkdir -p /etc/autossh
   install -m 0644 autossh_known_hosts /etc/autossh/known_hosts
   ```

   Mount that **file**, not its directory, read-only at `/known_hosts`, as shown in the [Compose sample](#docker-composeyml). In Unraid, select a persistent host file (for example `/mnt/user/appdata/autossh/known_hosts`), set the container path to `/known_hosts`, and select **Read Only**. Use that host path for the copy instead of `/etc/autossh/known_hosts`.

4. **Restart and check.**
   The logs should show `Using STRICT_HOST_KEY_CHECKING` and a successful connection. If SSH reports a changed host key, verify the new fingerprint independently before replacing the file.

## Command-line Options

What would a docker container be without customization? I have an extensive list of environment variables that can be set.

### Environment Variables

All the envrionment variables are prefaced with `SSH_` NOT because you are required to tunnel SSH, but for ease of grouping.  The only SSH connection that is required is from the LOCAL device to the REMOTE server.

#### SSH_REMOTE_USER

Specify the usename on the *remote* endpoint.  (Default: `root`)

#### SSH_REMOTE_HOST

Specify the address (ip preferred) of the *remote* endpoint. (Default: `localhost`)

#### SSH_REMOTE_PORT

Specify the `ssh` port the *remote* endpoint to connect. (Default: `22`)

#### SSH_TUNNEL_PORT

Specify the port number on the *remote* endpoint which will serve as the tunnel entrance. (Default: random > 32768)  If you do not want a new port every time you restart **firesoft-de/autossh** you may wish to explicitly set this.

This option reverses if you set `SSH_MODE` (see below).

#### SSH_TARGET_HOST

Specify the address (ip preferred) of the *target*.

#### SSH_TARGET_PORT

Specify the port number on the *target* endpoint which will serve as the tunnel exit, or destination service.  Typically this is `ssh` (port: 22), however, you can tunnel other services such as redis (port: 6379), elasticsearch (port: 9200) or good old http (port: 80) and https (port: 443).

#### SSH_STRICT_HOST_IP_CHECK

Set to `false` if you want the IP addresses of hosts to **not** be checked if the `known_hosts` file is provided.  This can help avoid issues for hosts with dynamic IP addresses, but removes some additional protection against DNS spoofing attacks.  Host IP Checking is enabled by default. This does not disable `StrictHostKeyChecking` when `known_hosts` is provided.

#### SSH_KEY_FILE

In the event you wish to store the key in Docker Secrets, you may wish to set this to `/run/secrets/*secret-name*`

#### SSH_KNOWN_HOSTS_FILE

In the event you wish to store the `known_hosts` in Docker Secrets, you may wish to set this to `/run/secrets/*secret-name*`

#### SSH_MODE

Defines how the tunnel will be set up:

- `-R` is default, remote forward mode.
- `-L` means local forward mode.

#### SSH_BIND_IP

You can define which IP address the tunnel will use to bind on *remote* (SSH_MODE of `-R`) or *local* (SSH_MODE of `-L`). The default is `127.0.0.1` only.

##### SSH_MODE of `-R` (default)

> [!WARNING]
> This process involves changing the security on the server and will expose your *target* to additional networks and potentially the Internet.  It is not recommended to do this procedure without taking additional precautions.

Use of this option will NOT have an effect unless you properly configure the `GatewayPorts` variable in your *remote* server's configuration file.  Please see your SSH server documentation for proper set up.

##### SSH_MODE of `-L`

You may want to set this to `0.0.0.0` in order to bind your `SSH_TUNNEL_PORT` to all interfaces on *local* side.

#### SSH_SERVER_ALIVE_INTERVAL

Sets a timeout interval in seconds after which if no data has been received from the server, ssh(1) will send a message through the encrypted channel to request a response from the server.

- `0` turns the option off.
- `10` is default for this image.

Additional details are available from [`ssh_config(5)`](https://linux.die.net/man/5/ssh_config)

#### SSH_SERVER_ALIVE_COUNT_MAX

Sets the threshold of alive messages after which the connection is terminated and reestablished.

- `3` is the default for this image.
- `SSH_SERVER_ALIVE_INTERVAL=0` makes this variable ineffective.

Additional details are available from [`ssh_config(5)`](https://linux.die.net/man/5/ssh_config)

#### SSH_MONITOR_PORT

Enables autossh's built-in tunnel monitor. autossh listens on this port locally and creates a loopback port-forward through the tunnel to verify end-to-end connectivity. If the echo stops, autossh reconnects. Uses two consecutive ports (`SSH_MONITOR_PORT` and `SSH_MONITOR_PORT + 1`); ensure both are available on the container.

- `0` disables the monitor (default).
- When enabled, provides a second health-check layer independent of SSH keepalives.

Additional details are available from [`autossh(1)`](https://linux.die.net/man/1/autossh)

#### SSH_OPTIONS

Sets additional parameters to `ssh` connection. Supports more than one parameter.

Examples:

- SSH_OPTIONS="-o StreamLocalBindUnlink=yes" for recreate socket if it exists
- SSH_OPTIONS="-o StreamLocalBindUnlink=yes -o UseRoaming=no" for multiple parameters

Additional details are available from [`ssh_config(5)`](https://linux.die.net/man/5/ssh_config)

#### Additional Environment variables

- [`autossh(1)`](https://linux.die.net/man/1/autossh)
- [`ssh_config(5)`](https://linux.die.net/man/5/ssh_config)

### Mounts

Mounts are optional, for simple usage.  It is far superior to use [environment variables](#environment-variables) which can be stored in configuration files and transported (and backed up!) easily.

#### /id_rsa

Mount the key you generated within the **Setup** step, or set `SSH_KEY_FILE`.

```sh
-v /path/to/id_rsa:/id_rsa:ro
```

#### /known_hosts

Mount the `known_hosts` file if you want to enable `StrictHostKeyChecking`, or set `SSH_KNOWN_HOSTS_FILE`.

```sh
-v /path/to/known_hosts:/known_hosts:ro
```

## Multi-Arch Images

This image has the following architectures.

- `amd64`
- `armv6` (e.g. Raspberry Pi Zero)
- `armv7` (e.g. Raspberry Pi 2 through 4)
- `arm64v8` (e.g. Amazon EC2 A1 Instances)


## Development

## Publishing to GitHub Container Registry

Push a Git tag in `YYYY-MM-DD` format, such as `2026-12-25`, to publish both `ghcr.io/firesoft-de/autossh:2026-12-25` and `ghcr.io/firesoft-de/autossh:latest`. SemVer Git tags no longer trigger the image build.

You can also run **Build Docker Image** on the default branch to update `latest`. Set the optional `image_date` field to publish a second, dated image tag without creating a Git tag.