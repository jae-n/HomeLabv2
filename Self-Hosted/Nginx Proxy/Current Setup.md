# Nginx Proxy Manager (NPM) on Proxmox

Nginx Proxy Manager (NPM) runs as an LXC container on Proxmox. It allows self-hosted applications to be accessed by domain name (such as `vault.example.com`) instead of remembering individual IP addresses and ports.

Based on the video *Nginx Proxy Manager Complete Guide - Proxmox Homelab Setup 2026* by Barmine Tech.

**Documentation note:** `example.com` is a placeholder for my domain. No real IP addresses, credentials, tokens, or keys are stored here.

## Current setup

| Component | Details |
|---|---|
| Proxmox host | Hosts the homelab services in LXC containers |
| Nginx Proxy Manager | Runs in an LXC container, installed using the Proxmox VE Helper-Script |
| NPM version | v2.16.0 (v2.17.1 listed as available when documented) |
| NPM administration | Port `81`, accessible privately through LAN or Tailscale |
| Domain | `example.com`, managed through Cloudflare |
| Certificate | Let's Encrypt wildcard certificate covering `example.com` and `*.example.com` |
| Certificate validation | Cloudflare DNS challenge |
| DNS records | Root A record and wildcard CNAME, both set to **DNS only** |
| Access | Private; hostnames resolve to NPM's Tailscale address and require Tailscale connectivity |

## How it works

```text
Device connected to Tailscale
          |
          v
vault.example.com
          |
          v
Nginx Proxy Manager
          |
          v
Vaultwarden container
```

NPM receives the request, matches the requested hostname, and forwards it to the appropriate application and port.

### Benefits

- Access services using memorable domain names.
- Use one wildcard certificate for multiple subdomains.
- Avoid browser certificate warnings when HTTPS is configured correctly.
- Give household users easier access to self-hosted applications.
- Keep services private through Tailscale rather than exposing them directly to the internet.

## Current proxy hosts

The following proxy hosts are configured in NPM. All seven were showing **Online** when documented.

| Hostname | Forward scheme | Forward port |
|---|---|---:|
| `homepage.example.com` | HTTP | 3000 |
| `pihole.example.com` | HTTP | 80 |
| `proxmox.example.com` | HTTPS | 8006 |
| `truenas.example.com` | HTTPS | 443 |
| `uptime.example.com` | HTTP | 3001 |
| `vault.example.com` | HTTPS | 8000 |

**Important:** The forward scheme and port must match the actual backend service configuration. HTTPS connections to backends may also require appropriate certificate settings.

## NPM administration

The NPM administration interface uses port `81`.

```text
http://NPM_IP:81
```

- Keep the administration interface private.
- Access it through the LAN or Tailscale.
- Do not create a publicly accessible proxy host pointing to port `81`.
- Do not expose the NPM administration port directly to the internet.

## Security and access

Although the proxy hosts show **Public** under NPM Access List, that setting does not mean they are safely protected from internet access.

The intended access model is private:

- Cloudflare DNS records are configured as DNS only.
- Hostnames resolve to the NPM Tailscale address.
- Tailscale must be connected to access the services.
- Firewall rules should prevent unauthorized access to NPM and backend services.
- Do not expose Proxmox, TrueNAS, Vaultwarden, or NPM administration directly to the public internet.

**Important:** DNS configuration alone is not an access-control mechanism. Verify that services cannot be reached through an alternative public route.

## Certificate configuration

The wildcard certificate is issued by Let's Encrypt using a Cloudflare DNS challenge.

It covers:

```text
example.com
*.example.com
```

This allows the same certificate to be selected for multiple NPM proxy hosts without requesting a separate certificate for every subdomain.

## Maintenance

- Back up NPM configuration and its database before upgrading.
- Review NPM release notes before updating.
- Keep Proxmox, NPM, and backend applications updated.
- Verify that proxy hosts still work after updates.
- Periodically check that administration and backend ports remain private.

---

*Home lab documentation.*
