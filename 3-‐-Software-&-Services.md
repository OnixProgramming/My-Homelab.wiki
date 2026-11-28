# Homelab Project – Planned Services & Applications

## Core Infrastructure

| Service | Application | Purpose |
|---|---|---|
| Container Management | Docker + Docker Compose | Deploy, manage, isolate and maintain applications in containers. |
| Reverse Proxy | Caddy | Route web traffic, reverse proxy services and automate HTTPS certificates. |
| Remote Access VPN | WireGuard | Secure remote access to the home network and private services without publicly exposing everything. |
| Operating System | Debian 13 | Stable, minimal, CLI-oriented server operating system. |

## Self-Hosted Applications

### Immich
**Purpose:** Photo and video cloud backup.

- Automatic phone photo and video backups
- Browse and organize media
- Locally hosted storage instead of relying on cloud providers
- Web interface for viewing and managing the library

### Uptime Kuma
**Purpose:** Service and device health monitoring.

- Monitor service availability
- HTTP, TCP, ping and other checks
- Detect when applications or devices go offline
- View uptime and downtime history

### Dedicated Game Server
**Purpose:** Game hosting.

- Host multiplayer games
- Learn port forwarding and networking
- Configure server resources and persistent storage
- Selectively expose game ports

## Planned Infrastructure – Later Implementation

| Application / Technology | Purpose | Priority |
|---|---|---|
| Prometheus | Collect detailed system and service metrics | Later |
| Grafana | Visualize CPU, RAM, network, storage and other metrics | Later |
| WireGuard | Private remote access | Planned |
| Additional Docker Services | Expand the self-hosted environment | Progressive |

## Planned Network Exposure

The objective is to deliberately separate what the internet can access from what remains private.

| Service | Intended Access |
|---|---|
| Caddy | Public |
| Selected Web Applications | Public only when deliberately configured through Caddy |
| Game Server | Public only when needed, using specific ports |
| Immich | Initially private, preferably VPN-accessible |
| Uptime Kuma | Private |
| SSH | Private |
| Docker Management | Private |
| Databases | Private |
| WireGuard | Public VPN endpoint |

### Planned Network Architecture

```mermaid
flowchart TD
    A[Internet] --> B[Caddy - TCP 80 / 443]
    A --> C[WireGuard - UDP]
    A --> D[Game Server - Specific Ports]
    B --> E[Selected Web Services]
    C --> F[Private LAN / Services]
    E --> G[Docker Containers]
    F --> G
    G --> H[Private Admin / SSH / Databases]