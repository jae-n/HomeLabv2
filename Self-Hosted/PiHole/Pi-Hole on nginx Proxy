# Nginx Proxy Manager (NPM)

Nginx Proxy Manager runs as the reverse proxy for the homelab. It allows services hosted on Proxmox to be accessed through domain names with HTTPS certificates.

Instead of accessing each service using an IP address and port, services can be reached through their assigned domain names.

## Admin Interface

Access the Nginx Proxy Manager administration interface directly through the local network or VPN:

```text
http://NPM_IP:81
```

**Security:** Keep the NPM administration interface private. Do not expose port `81` to the public internet or create a publicly accessible proxy host pointing to the admin interface.

## 1. Hosts

The following services are configured through Nginx Proxy Manager.

| Domain | Forward Destination | Purpose |
|---|---|---|
| `truenas.example.com` | `https://TRUENAS_IP:443` | TrueNAS administration |
| `vault.example.com` | `http://VAULTWARDEN_IP:8000` | Vaultwarden password manager |
| `proxmox.example.com` | `https://PROXMOX_IP:8006` | Proxmox administration |
| `pihole.example.com` | `http://PIHOLE_IP:80` | Pi-hole administration |

The backend protocol and port must match the actual service configuration.

**Important:** Proxmox, TrueNAS, Vaultwarden, and Pi-hole administration interfaces should remain accessible only through trusted local or VPN connections.

## 2. Settings Per Host

When creating a Proxy Host, review these settings.

| Setting | Configuration |
|---|---|
| Domain Names | Assigned service domain |
| Scheme | Match the backend service |
| Forward Hostname / IP | Internal service address |
| Forward Port | Actual service port |
| Websockets Support | Enable when required |
| Block Common Exploits | On |
| Cache Assets | Off unless needed |

### SSL Configuration

Under the SSL tab:

- Select the appropriate Let's Encrypt certificate.
- Enable Force SSL.
- Enable HTTP/2 Support when available.
- Save the configuration.

A wildcard certificate can cover multiple subdomains when it has been issued for the correct domain.

## 3. DNS Configuration

The domain uses a wildcard DNS record:

```text
*.example.com
```

This allows subdomains to resolve without creating an individual wildcard-equivalent record for every service.

Examples:

```text
vault.example.com
pihole.example.com
truenas.example.com
proxmox.example.com
```

**Important:** A wildcard DNS record does not automatically make services private.

For internal-only access:

- Use private DNS resolution or an appropriate VPN-based DNS configuration.
- Avoid publicly exposing administration services.
- Verify that external DNS records and Cloudflare proxy settings do not unintentionally expose private services.

## 4. Add the Pi-hole Host

Pi-hole uses its web interface under `/admin/`, rather than serving its administration page from the root domain.

### Step 1: Create a Proxy Host

In NPM, navigate to:

**Hosts → Proxy Hosts → Add Proxy Host**

Use the following configuration:

| Setting | Value |
|---|---|
| Domain Names | `pihole.example.com` |
| Scheme | `http` |
| Forward Hostname / IP | `PIHOLE_IP` |
| Forward Port | `80` |
| Websockets Support | Enable only if required by the installed Pi-hole version or interface |

Enable Block Common Exploits.

### Step 2: Configure SSL

Under the SSL tab:

- Select the appropriate certificate.
- Enable Force SSL.
- Enable HTTP/2 Support when available.
- Save the proxy host.

### Step 3: Open Pi-hole

Use:

```text
https://pihole.example.com/admin/
```

The bare domain may return a 404 because Pi-hole serves its administration interface under `/admin/`.

### Step 4: Redirect the Root Domain

To redirect the bare domain to the Pi-hole administration page, open the proxy host's Advanced tab and add:

```nginx
location = / {
    return 302 /admin/;
}
```

Save the configuration.

Now visiting:

```text
https://pihole.example.com
```

redirects to:

```text
https://pihole.example.com/admin/
```

### Step 5: Pi-hole Domain Configuration

If Pi-hole rejects the hostname, configure the expected webserver domain.

For Pi-hole v6, run inside the Pi-hole container:

```bash
pihole-FTL --config webserver.domain pihole.example.com
```

Restart Pi-hole FTL:

```bash
systemctl restart pihole-FTL
```

This changes the hostname Pi-hole expects. Confirm the configuration syntax against your installed Pi-hole version before applying it.

## 5. Service-Specific Notes

### TrueNAS

- Backend uses HTTPS.
- Forward to the TrueNAS web interface.
- Enable Websockets Support if required for the interface.
- Verify that the backend certificate and proxy configuration are compatible.

### Vaultwarden

- Uses the reverse proxy for HTTPS access.
- The web vault should be accessed through its HTTPS domain.
- Keep the backend service private.
- Do not expose the Vaultwarden admin interface publicly.

See the Vaultwarden README for installation and configuration details.

### Proxmox

- Backend uses HTTPS on port `8006`.
- Enable Websockets Support for the Proxmox console.
- Keep the Proxmox administration interface private.
- Access remotely through a VPN rather than public internet exposure.

### Pi-hole

- Backend uses HTTP on port `80`.
- Administration page is under `/admin/`.
- Root-domain redirect can be configured through NPM's Advanced tab.

## 6. Troubleshooting

| Symptom | Possible Cause and Fix |
|---|---|
| 502 Bad Gateway | Incorrect backend scheme, IP address, or port. Test connectivity to the backend. |
| 504 Gateway Timeout | Backend is offline, unreachable, or taking too long to respond. Check container status and network connectivity. |
| Certificate warning | Verify that the correct certificate is selected and valid for the requested domain. |
| Proxmox console or shell will not open | Verify that Websockets Support is enabled. |
| Pi-hole domain returns 404 | Open `/admin/` or configure the root redirect. |
| Pi-hole rejects the domain | Check the Pi-hole v6 webserver domain configuration. |
| Domain does not resolve | Check DNS records, local DNS, Cloudflare settings, and VPN connectivity. |
| Service works by IP but not by domain | Check the NPM proxy-host configuration, backend protocol, and certificate. |

### Test Backend Connectivity

From the NPM container, test whether the backend responds.

For an HTTP backend:

```bash
curl -I http://BACKEND_IP:BACKEND_PORT
```

For an HTTPS backend:

```bash
curl -kI https://BACKEND_IP:BACKEND_PORT
```

The `-k` option skips certificate verification for troubleshooting only. It should not be treated as a permanent security configuration.

### Check Container Connectivity

From the Proxmox host:

```bash
pct list
```

Check a container:

```bash
pct status CTID
```

Replace `CTID` with the appropriate container ID.

## 7. Security Notes

- Keep the NPM administration interface on the private network.
- Do not expose port `81` publicly.
- Keep Proxmox and TrueNAS administration interfaces private.
- Use HTTPS for browser access.
- Use strong passwords and two-factor authentication where supported.
- Restrict access to sensitive services through VPN and firewall rules.
- Review Cloudflare DNS and proxy settings before exposing any service.
- Keep Nginx Proxy Manager and its underlying container updated.
- Renew and monitor SSL certificates.
- Back up NPM configuration and certificate data.

## Maintenance Policy

1. Review proxy-host configurations when adding or changing services.
2. Verify backend addresses and ports.
3. Check SSL certificate validity and renewal.
4. Test access from the local network.
5. Test VPN access when away from home.
6. Keep administrative interfaces private.
7. Back up NPM configuration and certificate data.

**Objective:** Provide centralized HTTPS reverse-proxy access to homelab services while keeping administrative interfaces protected from public internet exposure.
