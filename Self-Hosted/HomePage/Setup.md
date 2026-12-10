# Proxmox Home Lab Dashboard – Homepage

A centralized dashboard for accessing and monitoring self-hosted services running on Proxmox VE. Built with [Homepage](https://gethomepage.dev). Services are accessed through Nginx Proxy Manager, with remote access provided by Tailscale.

## Dashboard

Homepage runs in an LXC container on Proxmox.

- **Dashboard URL:** `https://homepage.example.com`
- **Platform:** Proxmox VE (`proxmox-host`)
- **Container:** Homepage LXC container
- **Dashboard software:** [Homepage](https://github.com/gethomepage/homepage)

## Services

Dashboard tiles use domain names routed through Nginx Proxy Manager (NPM), rather than hardcoded LAN IP addresses.

### Homelab

- **Proxmox** (`https://proxmox.example.com`) – Virtualization management.
- **TrueNAS** (`https://truenas.example.com`) – Network-attached storage.
- **Nginx Proxy Manager** (`https://nginx.example.com`) – Reverse proxy and SSL certificate management.
- **Vaultwarden** (`https://vault.example.com`) – Self-hosted password manager.
- **Pi-hole** (`http://pihole.example.com/admin`) – Network-wide DNS and ad blocking.
- **Uptime Kuma** (`https://uptime.example.com`) – Service monitoring and alerts.

Remote access is handled through Tailscale rather than a separate dashboard section. Internal service names can resolve through Pi-hole DNS when connected remotely through the subnet router.

## Name Resolution

Service hostnames should resolve to the reverse proxy's local LAN address when accessed from inside the network.

This can be configured using:

- **Pi-hole Local DNS:** Create DNS records pointing service hostnames to the reverse proxy's local LAN address.
- **`/etc/hosts`:** Add local hostname mappings on individual systems when needed.

Uptime Kuma can also use a hosts-file entry to avoid DNS resolution issues when the router does not support NAT loopback (hairpin NAT).

Use placeholder addresses and example domains in public documentation. Do not publish actual network addresses or private hostnames.

## Remote Access via Tailscale

Remote access outside the home network is provided through a **Tailscale Subnet Router** running on a Proxmox host.

A subnet router allows authorized Tailscale devices to access services on the home LAN without exposing individual service ports directly to the public internet.

### 1. Homepage Allowed Hosts

Homepage validates incoming hostnames. Configure the allowed dashboard hostname in its environment file.

Example environment file:

```env
HOMEPAGE_ALLOWED_HOSTS=localhost:3000,homepage.example.com
```

Replace `homepage.example.com` with the hostname used for your dashboard.

Do not commit private environment files or credentials to GitHub.

### 2. Configure the Proxmox Subnet Router

Enable IPv4 forwarding on the Proxmox host:

```bash
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Advertise the local subnet through Tailscale:

```bash
tailscale set --advertise-routes=<YOUR_LAN_SUBNET>
```

Replace `<YOUR_LAN_SUBNET>` with your actual LAN subnet, such as a network in CIDR notation.

Additional steps:

- Approve the advertised subnet route in the **Tailscale Admin Console** under the machine's route settings.
- **Android:** Enable Tailscale and allow subnet routes in the application settings.
- **Linux:** Enable route acceptance:

  ```bash
  sudo tailscale set --accept-routes=true
  ```

Only advertise routes that remote devices should be allowed to access. Apply appropriate access controls through Tailscale policies.

## Customization

Homepage configuration files are stored in its configuration directory.

Common files include:

| File | Purpose |
|---|---|
| `settings.yaml` | Dashboard appearance and general settings |
| `services.yaml` | Service tiles and service integrations |
| `widgets.yaml` | Dashboard widgets and system metrics |
| `bookmarks.yaml` | Quick links and bookmarks |
| `docker.yaml` | Docker integration configuration |

### Appearance (`settings.yaml`)

Example customization options:

- Dark theme.
- Teal color palette.
- Frosted-glass card styling (`cardBlur: md`).
- Custom wallpaper.
- Quick-launch search shortcut (`/`).
- Hidden version information.

### Top-Bar Metrics (`widgets.yaml`)

Possible dashboard widgets include:

- CPU usage.
- Memory usage.
- Root disk usage.
- CPU temperature.
- System uptime.
- Date and time.
- Local weather through Open-Meteo.

### Service Metrics (`services.yaml`)

Service tiles can display additional information through supported integrations and widgets.

Some integrations require API keys or authentication tokens. Store these securely in environment variables or another appropriate secret-management method. Never commit API keys or tokens to a public repository.

## Editing and Backup

Use the Proxmox host shell to edit Homepage configuration files inside its LXC container.

Replace `<CONTAINER_ID>` with the actual Homepage container ID.

```bash
# Edit configuration files
pct exec <CONTAINER_ID> -- nano /opt/homepage/config/settings.yaml
pct exec <CONTAINER_ID> -- nano /opt/homepage/config/services.yaml
pct exec <CONTAINER_ID> -- nano /opt/homepage/config/widgets.yaml

# Back up configuration before making changes
pct exec <CONTAINER_ID> -- cp -a /opt/homepage/config /opt/homepage/config-backup

# Restart Homepage after configuration changes
pct exec <CONTAINER_ID> -- systemctl restart homepage
```

**Configuration notes:**

- YAML requires spaces for indentation. Do not use tabs.
- Back up configuration files before making changes.
- If a configuration change breaks a dashboard tile or widget, restore the previous configuration.
- Keep backup copies containing private configuration or credentials out of the public repository.

## Security

- Do not expose Proxmox, TrueNAS, or the Nginx Proxy Manager administration interface directly to the public internet.
- Use Tailscale for remote administrative access or configure appropriate access restrictions.
- Do not expose internal service ports through router port forwarding unless there is a specific, secured requirement.
- Keep Homepage's allowed-host configuration restricted to the hostnames you actually use.
- Do not commit real domains, private IP addresses, API keys, tokens, passwords, environment files, or private configuration backups.
- Review dashboard widgets and integrations for credentials before publishing configuration files.

## Resources

- [Homepage Documentation](https://gethomepage.dev)
- [Homepage GitHub Repository](https://github.com/gethomepage/homepage)
- [Tailscale Documentation](https://tailscale.com/kb)

---

**Project Goal:** Build a clean, organized dashboard for accessing and monitoring self-hosted homelab services from one centralized interface.
