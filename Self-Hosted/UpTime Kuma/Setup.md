# Uptime Kuma Setup

Monitoring for a Proxmox homelab. Uptime Kuma checks whether self-hosted services are available and can send notifications when a monitor fails.

## Where It Runs

- Runs in its own LXC container on Proxmox, separate from the services it monitors. This helps monitoring remain available if another service container goes down.
- Accessed through Nginx Proxy Manager using a domain such as `https://uptime.example.com`.
- Uptime Kuma listens on port `3001` internally.
- Nginx Proxy Manager forwards requests to the Uptime Kuma container on port `3001`.
- Enable **Websockets Support** and configure an SSL certificate in Nginx Proxy Manager.
- Do not expose port `3001` directly to the public internet. Do not configure router port forwarding for this port.
- If the dashboard is publicly reachable through the reverse proxy, use an appropriate authentication or access-control policy. Tailscale or a LAN-only access policy can provide additional protection.

## Install (Proxmox Community Script)

Run this from the **Proxmox host shell**, not inside an LXC container. The script creates a new LXC container and installs Uptime Kuma.

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/uptimekuma.sh)"
```

- Choose default settings or advanced settings to configure the container ID, hostname, disk, RAM, and network.
- When installation finishes, the script displays information about the new container.
- The script runs with root privileges on the Proxmox host. Review the script before executing it and only run scripts you trust.

Community Scripts project: https://github.com/community-scripts/ProxmoxVE

For future application updates, follow the current Uptime Kuma documentation and the recommended update procedure for your installation.

## First Run

1. Open the Uptime Kuma web interface.
2. On version 2 and later, select a database. Choose **SQLite** for a typical homelab deployment. It is built in and does not require a separate database server. Version 1 uses SQLite automatically.
3. Create the administrator account:
   - **Username:** Choose a unique username. Avoid common names such as `admin`.
   - **Password:** Use a long, unique password or passphrase and save it in your password manager.
4. Log in and open **Settings → Security**.
5. Enable **two-factor authentication** if supported by your installed version.
6. Never reuse the administrator password or commit credentials to GitHub.

## Database and Backups

Uptime Kuma stores monitors, history, and settings in its data directory. With SQLite, the database file is named:

```text
kuma.db
```

Back up the complete Uptime Kuma data directory rather than only the database file. This preserves the database and other application data needed to restore the service.

Use a consistent backup method rather than copying a live SQLite database in a way that could produce an inconsistent backup.

## Monitors

Create monitors using **Add New Monitor**.

For basic service availability checks:

- **Monitor Type:** HTTP(s)
- **Heartbeat Interval:** 60 seconds

Example monitor targets:

| Name | Target |
|---|---|
| Proxmox | `https://proxmox.example.com` |
| TrueNAS | `https://truenas.example.com` |
| Nginx Proxy Manager | `https://nginx.example.com` |
| Vaultwarden | `https://vault.example.com` |
| Pi-hole | `http://pihole.example.com/admin` |
| Homepage | `https://homepage.example.com` |

These are example hostnames. Replace them with your own service addresses when configuring your monitors.

**Ignore TLS/SSL Errors** should remain disabled by default so certificate problems appear as monitor failures. If a service uses a self-signed certificate and shows as down for that reason, enable this option for that monitor only.

## Fix Domain Name Timeouts

If monitors time out when using domain names, the names may be resolving to your public IP address instead of the reverse proxy's local LAN address.

This can happen when the router does not support NAT loopback (also called hairpin NAT).

One solution is to configure local hostname resolution inside the Uptime Kuma container.

### Option 1: Edit `/etc/hosts`

1. Open the console for the Uptime Kuma LXC container through the Proxmox web interface, or connect through SSH.
2. Open the hosts file:

   ```bash
   nano /etc/hosts
   ```

3. Add a line mapping the reverse proxy's local LAN address to the hostnames used by your monitors:

   ```text
   <PROXY_LAN_ADDRESS> app.example.com status.example.com
   ```

   Replace `<PROXY_LAN_ADDRESS>` with the local LAN address of Nginx Proxy Manager or your reverse proxy.

   Do not include `https://` or `http://`. Separate multiple hostnames with spaces.

4. Add your custom entry outside the Proxmox-managed section of `/etc/hosts`. Do not modify or remove the Proxmox-managed block.
5. Save and exit:
   - `Ctrl + O` to save.
   - `Enter` to confirm.
   - `Ctrl + X` to exit.
6. Verify hostname resolution:

   ```bash
   getent hosts app.example.com
   ```

   The output should show the reverse proxy's local LAN address.

### Option 2: Pi-hole Local DNS

Pi-hole Local DNS entries for the same hostnames also work.

Point each hostname to the reverse proxy's local LAN address. This approach applies to devices using Pi-hole for DNS, not just the Uptime Kuma container.

## To Do

- [ ] Set up ntfy notifications under **Settings → Notifications**, using a long, randomly generated topic name.
- [ ] Add a Push monitor for scheduled job heartbeats.
- [ ] Test notifications by pausing a monitor or temporarily configuring an incorrect target.
- [ ] Review access controls and keep the management interface protected.
- [ ] Back up the Uptime Kuma data directory.
- [ ] Verify that port `3001` is not exposed through router port forwarding.

## Security Notes

- Do not expose port `3001` directly to the public internet.
- Use HTTPS through the reverse proxy.
- Restrict dashboard access with Tailscale, a LAN-only policy, or appropriate authentication.
- Use a unique administrator password.
- Enable two-factor authentication when available.
- Keep Uptime Kuma and its underlying container updated.
- Treat Push monitor URLs, notification URLs, and ntfy topics as secrets.
- Never commit passwords, API keys, private IP addresses, personal domains, credentials, or private configuration files to a public repository.
