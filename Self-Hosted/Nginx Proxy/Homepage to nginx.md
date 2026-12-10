# Add Homepage to Nginx Proxy Manager (NPM)

Instructions for connecting the Homepage dashboard to Nginx Proxy Manager on Proxmox so it can be accessed through a domain name with HTTPS instead of using its local IP address and port.

## 1. Setup

| Component | Details |
|---|---|
| Proxmox Host | Proxmox VE |
| Homepage LXC | `106` |
| Homepage IP | `HOMEPAGE_IP` |
| Homepage Port | `3000` |
| NPM LXC | `101` |
| NPM IP | `NPM_IP` |
| NPM Admin Port | `81` |
| Domain | `example.com` |

Homepage is available locally at:

```text
http://HOMEPAGE_IP:3000
```

Replace `HOMEPAGE_IP`, `NPM_IP`, and `example.com` with the actual values in your environment.

## 2. Create a Proxy Host in NPM

Open the Nginx Proxy Manager administration interface from your LAN or Tailscale connection:

```text
http://NPM_IP:81
```

Navigate to:

**Hosts → Proxy Hosts → Add Proxy Host**

Configure the following settings:

| Setting | Value |
|---|---|
| Domain Names | `homepage.example.com` |
| Scheme | `http` |
| Forward Hostname / IP | `HOMEPAGE_IP` |
| Forward Port | `3000` |
| Access List | Publicly Accessible |
| Block Common Exploits | ON |
| Websockets Support | OFF |

Click **Save**.

**Important:** Use HTTP between NPM and Homepage because Homepage is serving HTTP locally. NPM handles HTTPS for browser connections.

The NPM Access List setting of Publicly Accessible does not provide access restrictions. Keep the service private using your Tailscale and firewall configuration.

## 3. Configure SSL

Open the SSL tab and select the existing Let's Encrypt wildcard certificate.

The certificate should cover:

```text
example.com
*.example.com
```

Configure:

| Setting | Value |
|---|---|
| SSL Certificate | Wildcard certificate |
| Force SSL | ON |
| HTTP/2 Support | ON |
| HSTS Enabled | OFF |
| HSTS Sub-domains | OFF |

Click **Save**.

## 4. Configure Homepage Allowed Hosts

Homepage validates incoming hostnames to help prevent unauthorized access.

Add the new domain to `HOMEPAGE_ALLOWED_HOSTS`.

Run the following commands from the **Proxmox host shell** as `root`.

First, create the systemd drop-in directory if it does not already exist:

```bash
pct exec 106 -- mkdir -p /etc/systemd/system/homepage.service.d
```

Open the override file:

```bash
pct exec 106 -- nano /etc/systemd/system/homepage.service.d/override.conf
```

Add:

```ini
[Service]
Environment="HOMEPAGE_ALLOWED_HOSTS=HOMEPAGE_IP:3000,homepage.example.com"
```

Replace `HOMEPAGE_IP` with the actual Homepage IP address.

This allows access using both the direct local address and the domain name.

```text
http://HOMEPAGE_IP:3000
https://homepage.example.com
```

Save the file:

1. Press `Ctrl+O`.
2. Press `Enter`.
3. Press `Ctrl+X`.

**Note:** This assumes Homepage is installed as a systemd service named `homepage`. If your installation uses Docker or a different service configuration, configure the environment variable in the appropriate location instead. If the service already defines `HOMEPAGE_ALLOWED_HOSTS`, make sure the override contains every hostname you intend to allow.

## 5. Restart Homepage

Run these commands from the Proxmox host shell:

```bash
pct exec 106 -- systemctl daemon-reload
pct exec 106 -- systemctl restart homepage
```

Check the service status:

```bash
pct exec 106 -- systemctl status homepage
```

Check the configured environment variable:

```bash
pct exec 106 -- systemctl show homepage --property=Environment
```

## 6. Test the Connection

Open the HTTPS address in a browser:

```text
https://homepage.example.com
```

Direct local access should continue working:

```text
http://HOMEPAGE_IP:3000
```

Both addresses should load the Homepage dashboard.

## 7. Troubleshooting

| Problem | Possible Solution |
|---|---|
| Host validation failed | Check `HOMEPAGE_ALLOWED_HOSTS` and confirm the hostname matches the address being used. |
| 502 Bad Gateway | Verify the Homepage IP, port, and HTTP scheme in NPM. |
| 504 Gateway Timeout | Check that Homepage is running and reachable from the NPM container. |
| DNS error | Verify DNS records and domain spelling. |
| SSL certificate warning | Check that the wildcard certificate covers the requested hostname and is selected in NPM. |
| Dashboard does not load | Check Homepage service status, logs, and NPM connectivity. |

### Useful Commands

**Restart Homepage:**

```bash
pct exec 106 -- systemctl restart homepage
```

**Check Homepage status:**

```bash
pct exec 106 -- systemctl status homepage
```

**Check Homepage logs:**

```bash
pct exec 106 -- journalctl -u homepage -n 50 --no-pager
```

**Check allowed hosts:**

```bash
pct exec 106 -- systemctl show homepage --property=Environment
```

**Test Homepage locally from the Proxmox host:**

```bash
curl -I http://HOMEPAGE_IP:3000
```

## 8. Final Result

Homepage is accessible through a domain name with HTTPS while retaining direct local IP access.

**Homepage URL:**

```text
https://homepage.example.com
```

**Local URL:**

```text
http://HOMEPAGE_IP:3000
```

Access is intended to remain private through Tailscale.

---

*Part of my Proxmox Home Lab documentation.*
