# Homepage – Homelab Dashboard

Homepage is a self-hosted dashboard running in a Proxmox LXC container. It provides one place to access homelab services, monitor system resources, and view useful information.

## Overview

- Homepage runs in its own Proxmox LXC container.
- Nginx Proxy Manager can provide HTTPS access through a configured hostname.
- Tailscale provides private remote access without requiring public access to internal services.
- Service links are organized into groups.
- Widgets display system resources, date, time, and optional weather information.

## Services Displayed

The dashboard can provide links to services such as:

- Proxmox VE
- TrueNAS
- Nginx Proxy Manager
- Vaultwarden
- Pi-hole
- Uptime Kuma
- Other self-hosted applications

The dashboard is only a convenient interface. It does not replace the authentication or security controls of the services it links to.

## Configuration Directory

Homepage configuration files are stored in:

```text
/opt/homepage/config/
├── settings.yaml
├── services.yaml
├── widgets.yaml
├── bookmarks.yaml
└── docker.yaml
```

The main configuration files are:

| File | Purpose |
|---|---|
| `settings.yaml` | Dashboard appearance, layout, and general settings |
| `services.yaml` | Service groups, links, and service widgets |
| `widgets.yaml` | Dashboard information widgets |
| `bookmarks.yaml` | Optional bookmark groups |
| `docker.yaml` | Optional Docker integration configuration |

## Example Configuration Files

The following examples provide a starting point for recreating a basic homelab dashboard. Replace the example hostnames with your own internal or reverse-proxy hostnames.

### 1. settings.yaml

Controls the dashboard title, theme, colors, layout, and general appearance.

```yaml
title: Homelab Dashboard
description: Self-hosted service dashboard

theme: dark
color: teal

headerStyle: clean
cardBlur: md
hideVersion: true

layout:
  Infrastructure:
    style: row
    columns: 3

  Applications:
    style: row
    columns: 3

  Monitoring:
    style: row
    columns: 3
```

### 2. services.yaml

Defines the service cards displayed on the dashboard.

Each service can have a name, link, description, and icon.

```yaml
- Infrastructure:
    - Proxmox:
        href: https://proxmox.example.com
        description: Virtualization management

    - TrueNAS:
        href: https://truenas.example.com
        description: Network storage management

    - Nginx Proxy Manager:
        href: https://npm.example.com
        description: Reverse proxy management

- Applications:
    - Vaultwarden:
        href: https://vaultwarden.example.com
        description: Password manager

    - Pi-hole:
        href: https://pihole.example.com
        description: Network-wide DNS filtering

- Monitoring:
    - Uptime Kuma:
        href: https://uptime.example.com
        description: Service availability monitoring
```

The example links use reserved `example.com` hostnames. Replace them with hostnames that resolve correctly on your network.

### 3. widgets.yaml

Defines information widgets displayed in the dashboard header.

This example includes CPU usage, memory usage, root disk usage, date, time, and a search bar.

```yaml
- resources:
    cpu: true
    memory: true
    disk: /

- datetime:
    text_size: xl
    format:
      dateStyle: long
      timeStyle: short

- search:
    provider: google
    focus: false
    showSearchSuggestions: true
    target: _blank
```

Optional weather widget using Open-Meteo:

```yaml
- openmeteo:
    label: Weather
    latitude: YOUR_LATITUDE
    longitude: YOUR_LONGITUDE
    cache: 5
```

Replace the latitude and longitude placeholders with the location you want weather information for. Do not publish your home coordinates in a public repository.

## Dashboard Layout

The dashboard is organized into separate sections:

- **Infrastructure:** Proxmox, TrueNAS, and Nginx Proxy Manager.
- **Applications:** Vaultwarden and Pi-hole.
- **Monitoring:** Uptime Kuma and other monitoring services.

The layout can be changed in `settings.yaml` by adjusting the group names, number of columns, and display style.

## Updating Homepage Configuration

Run commands from the Proxmox host shell. Replace `<CONTAINER_ID>` with the ID of your Homepage LXC.

Edit the settings:

```bash
pct exec <CONTAINER_ID> -- nano /opt/homepage/config/settings.yaml
```

Edit the services:

```bash
pct exec <CONTAINER_ID> -- nano /opt/homepage/config/services.yaml
```

Edit the widgets:

```bash
pct exec <CONTAINER_ID> -- nano /opt/homepage/config/widgets.yaml
```

Restart Homepage after making configuration changes:

```bash
pct exec <CONTAINER_ID> -- systemctl restart homepage
```

You can also use the refresh control in Homepage to reload dashboard configuration and clear cached dashboard data.

## Configuration Backup

Back up the configuration directory before making significant changes:

```bash
pct exec <CONTAINER_ID> -- cp -a /opt/homepage/config /opt/homepage/config-backup
```

This creates a local copy of the configuration directory inside the container.

For reliable recovery, also maintain backups outside the container.

## Name Resolution

Dashboard hostnames must resolve correctly from the device accessing Homepage.

There are two common ways to accomplish this:

### Pi-hole Local DNS

Create local DNS records in Pi-hole for the hostnames used by Homepage.

Example:

```text
proxmox.example.com
truenas.example.com
npm.example.com
vaultwarden.example.com
pihole.example.com
uptime.example.com
```

Point each hostname to the appropriate internal reverse-proxy address.

### Local Hosts File

Alternatively, add hostname mappings to the hosts file on a device.

Example format:

```text
<REVERSE_PROXY_LAN_IP> proxmox.example.com
<REVERSE_PROXY_LAN_IP> truenas.example.com
<REVERSE_PROXY_LAN_IP> npm.example.com
```

Use the appropriate address for your network. These are placeholders, not actual network settings.

## Nginx Proxy Manager

Homepage can be accessed through Nginx Proxy Manager using a configured hostname and SSL certificate.

Example:

```text
https://homepage.example.com
```

Configure the proxy host to forward traffic to the Homepage LXC's internal address and listening port.

Do not expose the Homepage application port directly through router port forwarding when using a reverse proxy.

HTTPS protects traffic in transit, but it does not automatically make a dashboard private. Use appropriate authentication or access restrictions if the dashboard is reachable from the public internet.

## Tailscale Remote Access

Tailscale can provide private access to the homelab when away from home.

A Proxmox host configured as a Tailscale subnet router can advertise the home LAN subnet.

Enable IPv4 forwarding on the subnet router:

```bash
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Advertise the LAN subnet:

```bash
tailscale set --advertise-routes=<YOUR_LAN_SUBNET>
```

Approve the advertised subnet route in the Tailscale administration console.

On a Linux client that needs to use the advertised route:

```bash
sudo tailscale set --accept-routes=true
```

Other client platforms may require enabling subnet route acceptance in their Tailscale settings.

DNS must also be configured so that private hostnames resolve when accessing services remotely. Advertising a subnet route alone does not configure DNS.

## Homepage Allowed Hosts

Homepage can restrict which hostnames are accepted by the application.

The `.env` file is located at:

```text
/opt/homepage/.env
```

Example:

```env
HOMEPAGE_ALLOWED_HOSTS=localhost:3000,homepage.example.com
```

Replace the example hostname with the hostname used to access your dashboard. Include any additional hostnames that are actually needed.

Do not commit a real `.env` file containing private configuration or secrets to a public repository.

## Security Considerations

- Do not publish real internal IP addresses, private hostnames, credentials, API keys, or tokens.
- Do not expose Proxmox, TrueNAS, or other administrative interfaces directly to the public internet.
- Use Tailscale or properly configured access controls for private services.
- Use HTTPS through Nginx Proxy Manager where appropriate.
- Keep Homepage and its underlying system updated.
- Back up the Homepage configuration before making major changes.
- Review configuration files before committing them to GitHub.

## References

- [Homepage Documentation](https://gethomepage.dev/)
- [Homepage Settings](https://gethomepage.dev/configs/settings/)
- [Homepage Services Configuration](https://gethomepage.dev/configs/services/)
- [Homepage Information Widgets](https://gethomepage.dev/configs/info-widgets/)
- [Homepage Widget Documentation](https://gethomepage.dev/widgets/)
