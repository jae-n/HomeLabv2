# Vaultwarden on Proxmox

Notes for running Vaultwarden, a self-hosted, Bitwarden-compatible password manager, inside an LXC container on Proxmox VE.

Based on this video by Barmine Tech:

https://www.youtube.com/watch?v=cym-wN9yACU

**Network placeholders used in this guide:**

- `example.com` — Example domain.
- `VAULTWARDEN_IP` — Vaultwarden container address.
- `NPM_IP` — Nginx Proxy Manager address.
- `CTID` — Vaultwarden LXC container ID.

Replace these placeholders with your actual configuration when following the instructions. Do not publish private network details unnecessarily.

## What It Is

[Bitwarden](https://bitwarden.com/) is a password manager that stores logins, passwords, cards, identities, and secure notes.

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) is a lightweight, community-developed, self-hosted implementation of the Bitwarden server API.

It allows you to host your own password manager and maintain control over your vault data.

Features include:

- Password and login storage.
- Secure notes and identity information.
- Password generation.
- Multi-factor authentication, depending on client and feature compatibility.
- Browser extensions and mobile applications.
- Vault synchronization between supported clients.

Vaultwarden is community-maintained and is not the official Bitwarden server. Keep it updated and verify feature compatibility with your clients.

## Where to Host It

| Option | Notes |
|---|---|
| Public VPS | Accessible from anywhere, but exposed to internet traffic and attacks. |
| Home server with public access | Requires public DNS and reverse-proxy access, usually involving port forwarding. |
| Home server, internal only | Accessible locally or remotely through a VPN such as Tailscale. |

**This setup is intended to be internal only.**

A password vault contains sensitive information, including account credentials and potentially financial details. Avoid exposing Vaultwarden directly to the public internet.

Remote access should use a private VPN connection.

## Prerequisite: HTTPS

Vaultwarden's web vault requires a secure browser context, normally HTTPS, for features such as account creation and browser-based cryptography.

You need a reverse proxy with a valid SSL certificate.

This setup uses:

- Vaultwarden as the backend service.
- Nginx Proxy Manager (NPM) as the reverse proxy.
- A domain name for accessing the vault.
- HTTPS through an SSL certificate.

See the Nginx Proxy Manager README for reverse-proxy and certificate configuration.

## 1. Install Vaultwarden

### Using Proxmox VE Helper-Scripts

This setup uses the community Proxmox VE Helper-Scripts project.

1. Open the [Proxmox VE Helper-Scripts website](https://community-scripts.github.io/ProxmoxVE/).
2. Open View Scripts and search for Vaultwarden.
3. Review the installation page, default specifications, project link, and script source.
4. Copy the installation command.
5. Open the Proxmox node and select Shell.
6. Paste the command and execute it.
7. Confirm that you want to create a Vaultwarden container.
8. Select Default settings or Advanced settings to customize the container ID, hostname, resources, and operating system.
9. Wait for the installation to complete.

The installation may take several minutes.

The script should provide information about the container, including its address and service port.

**Important security note:** Helper scripts execute with elevated privileges on the Proxmox host. Review the script source before running it and make sure you trust the project.

The exact container configuration and port can vary with script versions. Use the values reported by your installation rather than assuming they are identical to this guide.

## 2. Reserve the Container Address

Reserve a consistent address for Vaultwarden through your router's DHCP reservation settings or configure a suitable static address.

Example:

| Address | Device |
|---|---|
| `VAULTWARDEN_IP` | Vaultwarden |
| `NPM_IP` | Nginx Proxy Manager |

This prevents the reverse proxy from losing its connection when the container's address changes.

### Check the container from Proxmox

List containers:

```bash
pct list
```

Check the Vaultwarden container's network interfaces:

```bash
pct exec CTID -- ip -br addr
```

Replace `CTID` with the actual Vaultwarden container ID.

## 3. Configure Nginx Proxy Manager

Open the Nginx Proxy Manager web interface:

```text
http://NPM_IP:81
```

Navigate to:

**Hosts → Proxy Hosts → Add Proxy Host**

Example configuration:

| Setting | Value |
|---|---|
| Domain Names | `vault.example.com` |
| Scheme | `http` or `https`, matching the actual backend |
| Forward Hostname / IP | `VAULTWARDEN_IP` |
| Forward Port | Actual Vaultwarden service port |
| Cache Assets | Optional |
| Websockets Support | On |
| Block Common Exploits | On |

### SSL Configuration

Under the SSL tab:

- Select the appropriate SSL certificate.
- Enable Force SSL.
- Save the proxy host.

Open:

```text
https://vault.example.com
```

You should see the Vaultwarden login page.

**Important:** The connection between NPM and Vaultwarden must use the protocol actually supported by the backend. Do not switch between HTTP and HTTPS arbitrarily.

If the proxy fails, verify the service port and backend protocol first.

## 4. Create Your Account

Vaultwarden does not have default user credentials.

If account registration is enabled:

1. Open the HTTPS domain.
2. Select Create Account.
3. Enter your email address.
4. Choose an account name.
5. Create a strong master password.
6. Complete registration.
7. Log in to your vault.

Example:

```text
https://vault.example.com
```

Do not use the container's HTTP address to create an account through the web vault.

### Master Password

Your master password protects access to your encrypted vault.

Use a long, unique password that you can remember.

The server does not have a way to recover your original master password or decrypt your vault simply by resetting your account password. Keep a secure recovery plan for your important credentials.

### Disable Public Registration

After creating your account, disable open registration unless you specifically need additional users.

The exact method depends on how Vaultwarden was installed.

For Docker deployments, the relevant environment setting is:

```env
SIGNUPS_ALLOWED=false
```

For an LXC helper-script installation, check how its service and configuration are managed before changing settings.

Restart the service only after making the appropriate configuration change.

## 5. Import Existing Passwords (Optional)

You can import passwords from another password manager.

1. Open your existing password manager.
2. Export your passwords to a supported format, such as JSON or CSV.
3. Log in to Vaultwarden.
4. Navigate to Tools → Import Data.
5. Select the appropriate import format.
6. Upload the exported file.
7. Verify that your passwords imported correctly.

**Security warning:** Exported password files are usually plaintext and can expose every credential in your vault.

Delete the temporary export after confirming the import. Do not upload it to GitHub, cloud storage without appropriate encryption, or an unsecured shared folder.

## 6. Browser Extension and Phone App

Vaultwarden is compatible with supported Bitwarden clients.

### Browser Extension

1. Install the official Bitwarden browser extension from your browser's extension store.
2. Open the extension.
3. Select the settings option on the login screen.
4. Choose the self-hosted server option.
5. Enter your server URL:

```text
https://vault.example.com
```

6. Save the configuration.
7. Log in with your Vaultwarden account.

### Phone Application

1. Install the official Bitwarden application on Android or iPhone.
2. Open the application.
3. Locate the server or self-hosted configuration option.
4. Enter:

```text
https://vault.example.com
```

5. Save the server URL.
6. Log in.

### Remote Access

If the domain only resolves through your private network or Tailscale:

- Enable Tailscale on your device.
- Verify that the domain resolves.
- Open the HTTPS address.
- Log in normally.

## 7. Using Vaultwarden

Vaultwarden can store:

- Website logins.
- Passwords.
- Payment cards.
- Identity information.
- Secure notes.

With the browser extension installed, you can:

- Save new credentials.
- Autofill login information.
- Generate strong passwords.
- Synchronize your vault between supported devices.

Some Bitwarden features depend on the client version and server compatibility. Verify individual features before relying on them.

## 8. Security Settings Worth Checking

### Preferences

Review:

- Dark mode.
- Language.
- Vault timeout.
- Lock behavior.
- Automatic locking preferences.

### Security

Configure:

- Two-factor authentication.
- A strong, unique master password.
- Secure device access.
- Recovery information where supported.

Use an authenticator application or supported security key where available.

### Admin Interface

If the Vaultwarden admin interface is enabled:

- Use a strong, unique admin token.
- Restrict access to the admin interface.
- Do not expose it publicly.
- Avoid sharing the admin token or committing it to GitHub.

## 9. Back Up the Vault

Backups are essential because Vaultwarden stores sensitive information.

### Export the Vault

1. Log in to Vaultwarden.
2. Navigate to Tools → Export Vault.
3. Choose an appropriate export format.
4. Store the exported file in a secure location.

**Important:** A JSON vault export can contain passwords and other sensitive information in plaintext.

Encrypt the export before storing it. Keep the encryption key separate from the backup.

### Proxmox Container Backup

Also back up the Vaultwarden LXC container through Proxmox.

Recommended practices:

- Schedule regular container backups.
- Store backups on separate storage when possible.
- Keep at least one backup outside the Proxmox host.
- Protect backups with encryption and access controls.
- Test restoring a backup periodically.

A container backup should include the Vaultwarden data directory and any required configuration.

Do not assume a backup is valid until you have tested restoring it.

## 10. Security Notes

- Keep Vaultwarden internal whenever possible.
- Do not directly port-forward Vaultwarden to the public internet.
- Use Tailscale or another VPN for remote access.
- Use HTTPS through Nginx Proxy Manager.
- Enable two-factor authentication where supported.
- Protect Proxmox, NPM, Cloudflare, and Tailscale accounts with strong authentication.
- Disable public account registration when it is no longer needed.
- Keep Vaultwarden and its underlying container updated.
- Back up the vault and container regularly.
- Never commit exported vaults, passwords, API tokens, admin tokens, or `.env` files to GitHub.
- Protect the Vaultwarden admin interface.

## Troubleshooting

| Symptom | Possible Cause and Fix |
|---|---|
| Red error: HTTPS required | Open the HTTPS domain instead of the container's HTTP address. |
| Page will not load through proxy | Verify the container address, backend port, and backend protocol. |
| 502 Bad Gateway | NPM cannot reach Vaultwarden. Check whether the container is running and the service is listening on the expected port. |
| 504 Gateway Timeout | Check container availability, network connectivity, and whether NPM can reach the backend. |
| Domain does not resolve | Check DNS records, private DNS configuration, and Tailscale connectivity. |
| Extension or app will not log in | Verify the self-hosted server URL and confirm that it uses your HTTPS domain. |
| Certificate warning | Verify that the correct certificate is selected in NPM and that it is valid for the domain. |
| Account creation fails | Check HTTPS and whether account registration is enabled. |
| Vault synchronization fails | Check Vaultwarden logs, service status, and reverse-proxy configuration. |

### Useful Commands

Run these commands from the Proxmox host as root.

List containers:

```bash
pct list
```

Check a container's status:

```bash
pct status CTID
```

Enter the container:

```bash
pct enter CTID
```

Check network interfaces inside the container:

```bash
ip -br addr
```

Check listening ports inside the container:

```bash
ss -tulpn
```

Check container logs from the Proxmox host:

```bash
pct enter CTID
```

Then inspect the service logs using the service manager or deployment method used by your installation.

---

## Maintenance Policy

1. Keep Vaultwarden updated.
2. Review security updates regularly.
3. Maintain encrypted vault exports.
4. Schedule Proxmox container backups.
5. Keep backups separate from the main server.
6. Verify HTTPS and reverse-proxy connectivity.
7. Periodically test restoring the vault and container.
8. Review account registration and admin access settings.

**Objective:** Maintain a private, secure, and recoverable password-management service using Vaultwarden on Proxmox.
