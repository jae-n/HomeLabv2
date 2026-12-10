# Nginx Proxy Manager (NPM) on Proxmox

Notes for setting up Nginx Proxy Manager as an LXC container on Proxmox so self-hosted applications can be accessed by domain name (such as `vault.example.com`) instead of remembering IP addresses and ports.

Based on the video: *Nginx Proxy Manager Complete Guide - Proxmox Homelab Setup 2026* by Barmine Tech.

**Documentation note:** `example.com` is a placeholder for my domain. Private IP addresses, credentials, API tokens, and keys are not included.

## What a reverse proxy does

A reverse proxy receives incoming requests and forwards them to the appropriate application.

```text
vault.example.com
       |
       v
Nginx Proxy Manager
       |
       v
VAULTWARDEN_IP:8000
```

### Benefits

- Access applications using domain names instead of IP addresses and ports.
- Use one wildcard certificate for multiple subdomains.
- Provide HTTPS for browser connections.
- Make self-hosted applications easier for household users to access.

## 1. Install NPM (Proxmox Helper-Script)

1. Open the Proxmox VE Helper-Scripts website.
2. Find the Nginx Proxy Manager installation script.
3. Open the Proxmox host shell as `root`.
4. Review the script before executing it.
5. Run the installation command provided by the helper-script website.
6. Choose the **Default** installation unless custom settings are needed.

After installation, use the address printed by the installer to access NPM on port `81`.

```text
http://NPM_IP:81
```

**Security note:** The helper script runs with root privileges on the Proxmox host. Review its source before running it.

## 2. First Login

On first startup, NPM requests account information, including a name, email address, and password.

1. Sign in using the initial credentials provided by the installation.
2. Update the account information if prompted.
3. Set a strong, unique password.
4. Enable two-factor authentication if supported by your installed version.
5. Keep the administration interface accessible only through the LAN or Tailscale.

## 3. Cloudflare DNS Records

In Cloudflare, open your domain and navigate to **DNS → Records**.

For a conventional private-network setup, configure records that resolve to the NPM address on your private network.

Example:

| Type | Name | Content | Proxy status |
|---|---|---|---|
| A | `example.com` | `NPM_IP` | DNS only |
| CNAME | `*` | `example.com` | DNS only |

Replace `NPM_IP` with the appropriate address for your DNS setup.

**Important:**

- Use DNS only (grey cloud).
- Do not enter `http://` or a port number in the DNS record.
- A DNS record pointing to a private or Tailscale address does not make the service publicly reachable.
- Public DNS records can reveal the configured address. Use private DNS or split DNS if you do not want internal service addresses published publicly.
- Devices must use DNS that resolves the hostname to the correct NPM address.

DNS changes can take time to propagate, depending on caching and TTL.

### DNS tests

```bash
nslookup vault.example.com
```

To query a particular DNS resolver:

```bash
nslookup vault.example.com 1.1.1.1
```

## 4. Wildcard SSL Certificate (Let's Encrypt DNS Challenge)

A wildcard certificate can cover the root domain and its subdomains.

```text
example.com
*.example.com
```

### Create a Cloudflare API token

1. Open Cloudflare profile settings.
2. Navigate to **API Tokens**.
3. Create a token with the required DNS permissions:
   - Zone → DNS → Edit
   - Restrict access to the intended domain.
4. Copy the token securely.

### Configure the certificate in NPM

1. Open **Certificates → Add Certificate**.
2. Select **Let's Encrypt**.
3. Choose the DNS challenge option.
4. Add both domain names:

   ```text
   example.com
   *.example.com
   ```

5. Select Cloudflare as the DNS provider.
6. Enter the Cloudflare API token.
7. Configure the DNS propagation delay if necessary.
8. Save and wait for certificate issuance.

The certificate should appear in the NPM certificate list with its expiration date.

**Security:** Never commit Cloudflare API tokens or certificate private keys to GitHub.

## 5. Add a Proxy Host

Navigate to:

**Hosts → Proxy Hosts → Add Proxy Host**

Configure the hostname and backend application.

| Setting | Description |
|---|---|
| Domain Names | The subdomain, such as `vault.example.com` |
| Scheme | HTTP or HTTPS, matching the backend |
| Forward Hostname / IP | The application's private IP address |
| Forward Port | The application's listening port |
| Access List | Choose according to the intended access restrictions |
| Block Common Exploits | Enable |
| Websockets Support | Enable only when required by the application |
| Cache Assets | Leave disabled unless caching is needed |

### SSL configuration

1. Open the SSL tab.
2. Select the wildcard certificate.
3. Enable **Force SSL**.
4. Enable HTTP/2 if available.
5. Save the proxy host.

**Important:** HTTPS between the browser and NPM does not automatically mean the connection between NPM and the backend is HTTPS. Configure the backend scheme according to the service's actual configuration.

## 6. Example Proxy Hosts

The following table shows example applications and their backend destinations.

| Hostname | Scheme | Backend port |
|---|---|---:|
| `homepage.example.com` | HTTP | 3000 |
| `truenas.example.com` | HTTPS | 443 |
| `vault.example.com` | HTTPS | 8000 |
| `proxmox.example.com` | HTTPS | 8006 |
| `pihole.example.com` | HTTP | 80 |

Replace the example hostnames and backend addresses with the actual values in your environment.

### Important configuration notes

- Keep NPM administration port `81` private. Do not create a normal proxy host for it.
- Proxmox console access may require WebSockets support.
- Enable WebSockets for other services only when their functionality requires it.
- Pi-hole's web interface is normally accessed through `/admin/`:

  ```text
  https://pihole.example.com/admin/
  ```

- Verify backend connectivity before troubleshooting the proxy configuration.

## 7. Other NPM Features

| Feature | Description |
|---|---|
| Redirection Hosts | Redirects one URL to another. |
| Streams | Forwards TCP or UDP traffic to another machine and port. |
| 404 Hosts | Provides a response for unmatched hostnames. |
| Access Lists | Restricts access using usernames, passwords, IP addresses, or subnets. |
| Users | Allows multiple NPM accounts. |
| Audit Log | Records administrative changes. |
| Settings | Configures general NPM behavior. |

### Access Lists

Access Lists can add another layer of protection to proxy hosts.

1. Navigate to **Access Lists → Add Access List**.
2. Add the required username and password or allowed IP addresses.
3. Open the appropriate proxy host.
4. Select the Access List.
5. Save and test access.

An Access List is separate from network-level security. Use firewall rules and Tailscale to control network access as well.

## 8. Security Notes

- Keep the NPM administration interface on port `81` private.
- Do not expose Proxmox, TrueNAS, Vaultwarden, or other administrative services directly to the public internet.
- Use strong, unique passwords.
- Enable two-factor authentication where available.
- Protect Cloudflare API tokens and certificate private keys.
- Restrict access through Tailscale and firewall rules.
- Reserve the IP addresses of NPM and backend applications.
- Back up NPM configuration and its database before upgrades.
- Keep Proxmox, NPM, and backend applications updated.

## 9. Troubleshooting

| Symptom | Possible cause and solution |
|---|---|
| Name does not resolve | Check DNS records, hostname spelling, and DNS configuration. |
| Cloudflare returns its own IP addresses | Check that the record is set to DNS only. |
| 502 Bad Gateway | Verify backend IP, port, scheme, and service status. |
| 504 Gateway Timeout | Check connectivity between NPM and the backend. |
| Certificate warning | Verify the selected certificate and hostname coverage. |
| Console or shell does not open | Check whether WebSockets support is enabled where required. |
| Name works on one device but not another | Check the second device's DNS configuration and Tailscale connection. |

### Useful connectivity test

Run this from the NPM container, replacing the placeholders:

```bash
curl -I http://BACKEND_IP:BACKEND_PORT
```

For an HTTPS backend with a self-signed certificate, this can help diagnose connectivity:

```bash
curl -kI https://BACKEND_IP:BACKEND_PORT
```

`-k` disables certificate verification. Use it only for troubleshooting, not as a permanent security solution.

## 10. Private Access Over Tailscale

Tailscale allows remote access to homelab services without exposing their private administration interfaces directly to the internet.

### Configure Tailscale in the NPM LXC

On the Proxmox host, back up the container configuration:

```bash
cp /etc/pve/lxc/101.conf /etc/pve/lxc/101.conf.bak
```

Open the configuration:

```bash
nano /etc/pve/lxc/101.conf
```

Add the following TUN device settings:

```ini
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

Save the file and restart the container:

```bash
pct reboot 101
```

Enter the NPM container:

```bash
pct enter 101
```

Install Tailscale using its official installation instructions:

https://tailscale.com/kb/1031/install-linux

Bring Tailscale online:

```bash
tailscale up
```

Check its Tailscale IPv4 address:

```bash
tailscale ip -4
```

Exit the container:

```bash
exit
```

### Configure DNS

For private access, configure your private DNS so the service hostnames resolve to the NPM container's Tailscale address.

Alternatively, use an appropriate split-DNS configuration.

Make sure:

- The client device is connected to Tailscale.
- The client can resolve the service hostname to the NPM Tailscale address.
- Firewall rules permit the required traffic.
- NPM can reach the backend applications over the private network.

### Test private access

With Tailscale connected:

```text
https://vault.example.com
```

Test from a device that is not connected to Tailscale. The service should not be reachable through an alternative public route.

**Tailscale security note:** Avoid disabling key expiry unless there is a specific operational reason. If you disable it, understand the additional security implications and protect the device accordingly.

### Useful Tailscale command

From the Proxmox host:

```bash
pct exec 101 -- tailscale ip -4
```

The `--` separates Proxmox container command options from the command being executed inside the container.

## 11. Never Commit to GitHub

Never upload:

- Cloudflare API tokens.
- Tailscale authentication keys.
- Tunnel tokens.
- NPM passwords.
- Private keys.
- `.env` files containing secrets.
- Unprotected NPM configuration exports.
- Database backups containing sensitive information.

Store backups securely and restrict access to them.

---

*Part of my Proxmox Home Lab documentation.*
