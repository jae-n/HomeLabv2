# Homelab Infrastructure

A self-hosted homelab built around **Proxmox VE**, with virtual machines, Linux containers, network services, private applications, automation, monitoring, and remote access.

The goal is to build a centralized home infrastructure platform for storage, backups, personal services, media, development, security experimentation, and automation while keeping services manageable and isolated.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Hardware](#hardware)
- [Network Architecture](#network-architecture)
- [Virtualization and Services](#virtualization-and-services)
- [Remote Access](#remote-access)
- [Automation and Monitoring](#automation-and-monitoring)
- [Storage and Backups](#storage-and-backups)
- [Security](#security)
- [Maintenance](#maintenance)
- [Current Status](#current-status)
- [Future Plans](#future-plans)

---

## Overview

The homelab uses a Proxmox VE host as its central virtualization platform. Applications are separated into individual Linux containers or virtual machines where practical.

A Raspberry Pi provides additional services independently of the main Proxmox host. Network infrastructure connects the devices, while DNS, reverse proxying, monitoring, and remote-access services make the environment easier to manage.

### Main objectives

- Run self-hosted applications and services.
- Centralize storage and file management.
- Provide secure remote access to the home network.
- Host personal websites and applications.
- Monitor service availability and system health.
- Experiment with Linux, networking, virtualization, and cybersecurity.
- Automate routine maintenance and notifications.
- Build an expandable infrastructure that can grow over time.

## Architecture

### High-level infrastructure diagram

```mermaid
flowchart TB
    Internet((Internet))
    Cloudflare[Cloudflare DNS]
    Router[AT&T Gateway / Router]
    Switch[Network Switch]

    Internet --> Cloudflare
    Internet --> Router
    Cloudflare --> Router
    Router --> Switch

    Switch --> Proxmox
    Switch --> RaspberryPi

    subgraph Proxmox["Proxmox VE - Main Host"]
        direction TB

        VM["TrueNAS VM"]

        subgraph Containers["Linux Containers (LXC)"]
            DNS["Pi-hole"]
            Proxy["Nginx Proxy Manager"]
            Monitor["Uptime Kuma"]
            Dashboard["Homepage"]
            VPN["WireGuard"]
            Hermes["Hermes Agent"]
            Vault["Vaultwarden"]
        end

        ProxmoxMgmt["Proxmox Management"]
    end

    subgraph Pi["Raspberry Pi"]
        Navidrome["Navidrome"]
        Explo["Explo"]
        Slskd["slskd"]
        OtherPi["Additional Pi Services"]
    end

    Switch --> Proxmox
    Switch --> RaspberryPi

    Proxy --> DNS
    Proxy --> Dashboard
    Proxy --> Monitor
    Proxy --> Vault

    DNS --> Clients["Network Clients"]
    VPN --> Clients
```

*This is a logical overview, not a complete network configuration. Some services may communicate directly rather than through the reverse proxy. The diagram does not imply that every service is publicly accessible.*

### Service architecture

| Layer | Responsibility | Main components |
|---|---|---|
| Physical | Compute and connectivity | Mini PC, Raspberry Pi, router, switch |
| Hypervisor | Virtualization | Proxmox VE |
| Virtual machines | Dedicated operating environments | TrueNAS |
| Containers | Isolated applications | Pi-hole, NPM, Uptime Kuma, Homepage, Hermes |
| Storage | File and data management | TrueNAS |
| Networking | DNS and traffic management | Pi-hole, NPM |
| Remote access | Private connectivity | Tailscale, WireGuard |
| Monitoring | Availability and alerts | Uptime Kuma, ntfy |
| Automation | Scheduled tasks and agents | Hermes, Python scripts |

---

## Hardware

### Main virtualization host

| Component | Description |
|---|---|
| Device | HP EliteDesk Mini |
| Hypervisor | Proxmox VE |
| Memory | 16 GB (original configuration) |
| Storage | 256 GB SSD (original configuration) |
| Primary role | Virtual machines and Linux containers |

*Hardware specifications should be updated if the host is upgraded.*

### Additional hardware

| Component | Role |
|---|---|
| Raspberry Pi | Independent services and applications |
| AT&T gateway/router | Internet connectivity and routing |
| TP-Link network switch | Wired network connectivity |
| Future NAS storage | Expandable centralized storage |
| Future rack and UPS | Organization and power protection |

---

## Network Architecture

The network uses a private LAN behind the home router.

### Network responsibilities

- **Router:** Provides internet access and local network connectivity.
- **Switch:** Connects the Proxmox host, Raspberry Pi, and other wired devices.
- **Pi-hole:** Provides network-wide DNS filtering and local DNS records.
- **Nginx Proxy Manager:** Routes configured hostnames to internal applications.
- **Cloudflare:** Provides domain DNS management.
- **Tailscale / WireGuard:** Provide remote-access options.

### Example logical traffic flow

```mermaid
flowchart LR
    Client["Browser / Client"]
    DNS["DNS Resolution"]
    CF["Cloudflare DNS"]
    NPM["Nginx Proxy Manager"]
    App["Internal Application"]

    Client --> DNS
    DNS --> CF
    CF --> NPM
    NPM --> App
```

This represents one possible hostname-based access path. Private services may instead resolve through Pi-hole and be accessed directly over the LAN or a private VPN.

### Example private network layout

| Component | Address |
|---|---|
| Router | `<ROUTER_IP>` |
| Proxmox host | `<PROXMOX_IP>` |
| Raspberry Pi | `<RASPBERRY_PI_IP>` |
| TrueNAS | `<TRUENAS_IP>` |
| Application containers | `<SERVICE_IP>` |

Actual IP addresses, hostnames, domains, and network identifiers are intentionally omitted.

---

## Virtualization and Services

Proxmox is the central management platform. Services are separated into virtual machines and LXC containers to make them easier to maintain.

### Proxmox VE

**Role:** Main hypervisor.

Responsibilities:
- Manage virtual machines and LXC containers.
- Allocate CPU, memory, and storage.
- Manage virtual networking.
- Monitor host resources.
- Perform host-level maintenance and updates.

### TrueNAS

**Role:** Storage management.

- Runs as a virtual machine on Proxmox.
- Intended to provide centralized network storage.
- Planned foundation for personal files, media, and backups.

Storage configuration, disk passthrough, and backup arrangements should be documented separately once finalized.

### Pi-hole

**Role:** Network DNS and filtering.

- Network-wide DNS filtering.
- Local DNS records for internal services.
- Helps resolve private service hostnames.
- Reduces reliance on manually maintaining host entries on individual devices.

### Nginx Proxy Manager

**Role:** Reverse proxy.

- Routes configured hostnames to internal applications.
- Manages reverse proxy hosts.
- Handles HTTPS certificates for configured domains.
- Provides a central entry point for supported web applications.

### Homepage

**Role:** Homelab dashboard.

- Central dashboard for accessing services.
- Displays service links and system information.
- Uses YAML configuration files.
- Can integrate resource widgets and service status information.

### Uptime Kuma

**Role:** Service monitoring.

- Checks whether configured services are reachable.
- Provides a central monitoring dashboard.
- Supports notification integrations.
- Runs separately from the services it monitors so an application failure does not automatically take down the monitoring service.

### Vaultwarden

**Role:** Self-hosted password management.

- Runs in a dedicated LXC environment.
- Uses the Vaultwarden server application.
- Intended to provide private password-manager access.

HTTPS and secure reverse-proxy configuration are required before normal browser access. Do not expose an HTTP-only deployment publicly.

### WireGuard

**Role:** VPN connectivity.

- Provides encrypted remote network access.
- Allows access to selected internal resources.
- Complements other remote-access options.

### Hermes Agent

**Role:** Job-search automation.

- Runs in its own Proxmox LXC container.
- Uses Hermes Agent and the `career-ops-hermes` project.
- Searches for relevant software engineering roles.
- Generates tailored resume PDFs.
- Sends job and resume notifications through ntfy.
- Uses private Tailscale access for resume downloads.
- Uses scheduled jobs for recurring searches and cleanup.

The system does not automatically apply for jobs. Generated resumes and applications require manual review.

### Raspberry Pi services

The Raspberry Pi provides services outside the main Proxmox host.

| Service | Purpose |
|---|---|
| Navidrome | Self-hosted music streaming |
| Explo | Music discovery and listening integration |
| slskd | Music sharing and download management |

Navidrome uses a music directory mounted into its container. Explo is integrated with Navidrome.

Additional Raspberry Pi services may be added as hardware and storage capacity allow.

---

## Remote Access

Remote access is designed around private connectivity rather than exposing every application directly to the internet.

### Tailscale

- Private device-to-device connectivity.
- Remote access to selected homelab services.
- Can provide subnet routing for access to the home LAN.
- Used for private resume downloads from the Hermes environment.

### WireGuard

- VPN-based remote access.
- Provides encrypted connectivity to the home network.
- Can be used independently of the reverse proxy.

### Cloudflare and Nginx Proxy Manager

- Cloudflare manages public DNS records for configured domains.
- Nginx Proxy Manager routes configured hostnames to internal services.
- HTTPS is used for supported web applications.
- Public access should be restricted to applications that actually need it.

**Important:** A reverse proxy and HTTPS certificate do not automatically make an application private. Administrative interfaces and sensitive applications should use private access or additional access controls.

---

## Automation and Monitoring

### Uptime Kuma

Monitors configured services and reports availability problems.

### ntfy

Used for push notifications from automation and monitoring workflows.

### Hermes scheduled jobs

The job-search environment runs scheduled tasks for:
- Daily job searches.
- Resume generation and notifications.
- Old generated PDF cleanup.
- Usage and budget monitoring.

### Weather Change Alerts

A Python script uses Open-Meteo forecast data and compares it with previously recorded weather.

It sends an ntfy notification when configured weather conditions change meaningfully, such as:
- Rain becoming likely.
- A significant temperature drop.
- Temperatures falling below a configured threshold.

The script uses rule-based comparisons rather than AI-generated forecasts.

---

## Storage and Backups

TrueNAS is intended to become the primary centralized storage platform.

### Planned storage uses

- Personal files and documents.
- Media libraries.
- Device backups.
- Homelab configuration backups.
- Shared files.
- Future private cloud services.

### Backup principles

- Keep important data separate from application installations.
- Back up Proxmox configuration and important VM/LXC data.
- Maintain copies of application configuration files.
- Test restoration procedures rather than assuming backups work.
- Keep at least one backup separate from the primary storage system.

**Important:** A TrueNAS VM running on the same physical Proxmox host is not, by itself, a complete backup strategy. Hardware failure can affect both environments.

---

## Security

Security is a core part of the homelab design.

### Network security

- Avoid exposing unnecessary application ports to the public internet.
- Do not directly expose Proxmox management interfaces.
- Keep TrueNAS administration private.
- Use VPN or private network access for sensitive services.
- Use HTTPS for browser-accessible applications.
- Restrict reverse-proxy access where appropriate.

### Application security

- Use strong, unique passwords.
- Enable multi-factor authentication when supported.
- Keep applications and operating systems updated.
- Limit administrative access.
- Use separate containers for services where practical.
- Review application logs and monitor availability.

### Repository security

This repository is intended to document infrastructure without publishing private configuration.

Do not commit:
- Passwords or API tokens.
- Private SSH keys or VPN keys.
- `.env` files containing credentials.
- Actual private IP assignments if you do not want them public.
- Private domains or internal hostnames.
- Tailscale device identifiers or authentication keys.
- Personal documents, resume PDFs, or application data.
- Database files, backups, or private logs.

Use placeholders in examples and keep secrets in local configuration files excluded from Git.

Remember that `.gitignore` does not remove a secret that has already been committed. Review Git history before publishing.

---

## Maintenance

### Proxmox host updates

Proxmox host updates are handled separately from application and container updates.

The host should be updated during a maintenance window, with important data and configurations backed up beforehand.

### Application maintenance

Each service should have its own documented update and recovery procedure.

Recommended maintenance checklist:

- Check Proxmox host status.
- Review available system updates.
- Check VM and container health.
- Review Uptime Kuma alerts.
- Verify storage capacity.
- Confirm backup jobs completed.
- Review application logs when problems occur.
- Test important services after maintenance.

### Documentation

Each service should have its own README covering:

1. Purpose and architecture.
2. Installation method.
3. Configuration files.
4. Network requirements.
5. Update procedure.
6. Backup and restore procedure.
7. Troubleshooting.
8. Security considerations.

---

## Current Status

The following table distinguishes established components from work that is still being developed.

| Component | Status |
|---|---|
| Proxmox VE host | Running |
| TrueNAS VM | Running |
| Pi-hole | Running |
| Nginx Proxy Manager | Running |
| Homepage | Configured |
| Uptime Kuma | Configured |
| Raspberry Pi | Running |
| Navidrome | Running |
| Explo | Integrated with Navidrome |
| slskd | Deployed |
| Tailscale | Configured |
| WireGuard | Deployed |
| Hermes Agent | Running |
| Weather Change Alerts | Script developed |
| Vaultwarden | Deployment configured; HTTPS integration required |
| Expanded NAS storage | Planned |
| UPS and rack expansion | Planned |

*Update this table whenever a service changes state. Running, configured, and planned are intentionally different statuses.*

---

## Future Plans

### Storage and backups
- Expand TrueNAS storage capacity.
- Build a reliable backup strategy.
- Add separate backup storage.
- Evaluate snapshots and replication.

### Infrastructure
- Expand the homelab into a compact rack.
- Add a UPS for graceful shutdown and power protection.
- Improve network organization and cable management.
- Evaluate faster networking and PoE capabilities.
- Consider additional memory and compute capacity.

### Applications
- Expand private cloud and file synchronization.
- Improve media library management.
- Explore a self-hosted photo-management solution.
- Add local AI and coding tools.
- Host additional personal applications and websites.

### Security and experimentation
- Build isolated cybersecurity lab environments.
- Practice network monitoring and troubleshooting.
- Experiment with Linux administration and automation.
- Improve service isolation, access controls, and backup recovery.

---

## Design Philosophy

This homelab is built around a few principles:

1. **Self-hosting:** Run useful services locally instead of depending entirely on third-party platforms.
2. **Isolation:** Separate applications into dedicated environments where practical.
3. **Security:** Keep sensitive services private and minimize public exposure.
4. **Automation:** Automate repetitive maintenance and notification tasks.
5. **Reliability:** Monitor services and maintain recoverable backups.
6. **Documentation:** Keep installation steps, configurations, and architecture documented.
7. **Expandability:** Build a foundation that supports additional hardware and services over time.

The homelab is an evolving infrastructure project. Its architecture and documentation will change as services are added, hardware is upgraded, and security and reliability improve.
