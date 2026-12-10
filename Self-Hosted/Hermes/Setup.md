# Hermes Agent on Proxmox (LXC) — Setup Notes

Notes from installing [Hermes Agent](https://github.com/NousResearch/hermes-agent) in a Proxmox LXC container using the community-scripts installer, configuring a model provider, and enabling remote access through Tailscale.

> These are personal installation notes, not official documentation. Commands and setup prompts may change between versions. Tested with Hermes Agent v0.23.6.

## What You Need

- A Proxmox VE host with working internet access.
- Root shell access to the Proxmox host.
- A supported Hermes Agent model provider or account.
- Optional: [Tailscale](https://tailscale.com) installed on your host and other devices for remote access.

## 1. Install Hermes Agent

Run this **on the Proxmox host**, not inside your laptop's terminal or another container.

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/hermesagent.sh)"
```

It's good practice to inspect installation scripts before running them as root.

Download the script first:

```bash
curl -fsSL -o hermesagent.sh https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/hermesagent.sh
```

Review it:

```bash
less hermesagent.sh
```

After reviewing, execute it:

```bash
bash hermesagent.sh
```

When installation finishes, find the container ID:

```bash
pct list
```

Enter the container:

```bash
pct enter <ID>
```

## 2. Configure the Model Provider

Inside the container, run:

```bash
hermes-setup
```

Follow the interactive setup prompts.

Configuration options include:

| Setting | Notes |
|---|---|
| Authentication | Choose a supported sign-in method or API key. |
| Model provider | Select a provider supported by Hermes Agent. |
| Model | Select a model available under your provider and account plan. |
| Gateway service | Follow the installer's recommended service configuration. |
| Telemetry | Optional; configure according to your preference. |

After setup, switch to the Hermes user if you are currently root:

```bash
su - hermes
```

Use the dash in `su - hermes` so the user's login environment is loaded.

If your terminal prompt already shows the Hermes user, you do not need to switch accounts again.

Start Hermes:

```bash
hermes
```

### Model Provider Notes

- Available models depend on the selected provider and account plan.
- Free and paid model availability can change.
- Hosted tools and integrations may require additional subscriptions or API credentials.
- For calculations and tasks requiring precision, use scripts or deterministic tools to verify results rather than relying exclusively on generated text.

## 3. Web Dashboard (Optional)

Start the dashboard:

```bash
hermes dashboard --no-open --host 0.0.0.0 --port 9120
```

Important notes:

- Authentication is required when binding the dashboard to `0.0.0.0`.
- Configure a strong, unique dashboard password.
- Dashboard credentials are stored in the Hermes configuration directory.
- The dashboard port must not conflict with another service.
- If you encounter `BACKEND_PORT_IN_USE`, choose another available port.
- Running the dashboard directly in a terminal means it stops when the process exits.
- For persistent operation, consider `tmux` or a properly configured systemd service.

### Remote Access Through Tailscale

For remote access, use an SSH tunnel through a Proxmox host connected to your Tailscale network.

```bash
ssh -L 9120:<container-ip>:9120 root@<proxmox-tailscale-ip>
```

Replace the placeholders with your actual private network addresses.

Then open:

```text
http://localhost:9120
```

Keep the SSH session open while accessing the dashboard.

**Security recommendations:**

- Do not expose the dashboard directly to the public internet.
- Avoid router port forwarding for administrative interfaces.
- Use Tailscale or another trusted private-access solution.
- Keep dashboard authentication enabled.

## 4. Messaging Integrations

Hermes supports messaging integrations through its gateway, including platforms such as WhatsApp and Telegram.

General considerations:

- Follow the official Hermes documentation for configuring messaging integrations.
- Restrict access to authorized users.
- Use the appropriate international phone-number format when configuring phone-based integrations.
- Keep authentication sessions and messaging credentials private.
- Some messaging integrations rely on unofficial connections and may be subject to platform restrictions.
- Consider using a dedicated notification service for automated alerts.

### WhatsApp Considerations

WhatsApp personal-account integrations may rely on unofficial connection methods.

Potential limitations include:

- Linked sessions may expire or become disconnected.
- Re-pairing may be required.
- Platform changes can break unofficial integrations.
- Using unofficial integrations may carry account restrictions.

For automated notifications, consider [ntfy](https://ntfy.sh) or another supported notification service.

Avoid publishing pairing codes, session files, account identifiers, or authentication logs.

### Removing WhatsApp Integration

If you no longer want to use WhatsApp:

1. Remove the WhatsApp integration configuration from your environment settings.
2. Restart the Hermes gateway.
3. Log out the linked session through WhatsApp's Linked Devices settings.
4. Remove the local WhatsApp session data if you no longer need it.

Do not publish environment files or session directories.

## 5. Troubleshooting: DNS and Internet Connectivity

During installation, you may encounter errors such as:

```text
curl: (6) Could not resolve host
```

This can indicate a DNS or network connectivity problem.

In my case, the underlying issue was an incorrect default gateway rather than DNS itself.

### Diagnosis

Check the Proxmox host's routing table:

```bash
ip route
```

Look for the default route:

```text
default via <gateway-ip> dev vmbr0
```

Test connectivity to the configured gateway:

```bash
ping -c 2 <gateway-ip>
```

Inspect the neighbor table:

```bash
ip neigh
```

An `INCOMPLETE` neighbor entry can indicate that the host cannot resolve the gateway's MAC address.

Test external connectivity:

```bash
ping -c 2 1.1.1.1
```

If external IP connectivity works but hostname resolution fails, investigate DNS configuration.

### Temporary Gateway Correction

If you have confirmed that the configured gateway is incorrect, a temporary correction can be applied:

```bash
ip route replace default via <router-ip> dev vmbr0
```

Test connectivity again:

```bash
ping -c 2 1.1.1.1
```

This change is temporary and may be lost after reboot.

### Permanent Configuration

Review the Proxmox network configuration:

```bash
nano /etc/network/interfaces
```

Example network configuration:

```bash
auto vmbr0
iface vmbr0 inet static
    address <proxmox-ip>/<subnet-prefix>
    gateway <router-ip>
    bridge-ports <physical-interface>
    bridge-stp off
    bridge-fd 0
```

Replace the placeholders with values matching your actual network.

Important:

- The gateway must match your actual router.
- The address must be available and correctly assigned.
- The physical interface must match your Proxmox network hardware.
- Your network configuration may differ if you use DHCP, VLANs, bonding, or multiple bridges.

**Warning:** Be careful when changing network settings remotely. Incorrect changes can disconnect your Proxmox host and its containers.

Avoid applying network changes over an unstable remote session. Use the local console or schedule changes when physical access is available.

### Troubleshooting Lessons

- Verify the default gateway before assuming DNS is broken.
- Confirm internet connectivity on the Proxmox host and inside the container.
- Tailscale also requires working network connectivity.
- Verify which machine or container your terminal is connected to before executing commands.
- A temporary routing correction does not replace fixing the persistent network configuration.

## 6. Security Notes

- Never expose the Hermes dashboard directly to the public internet.
- Use strong, unique passwords for dashboard authentication.
- Keep API keys and provider credentials private.
- Never commit `.env` files, authentication tokens, or private configuration files.
- Restrict messaging integrations to authorized users.
- Do not publish WhatsApp session data, pairing codes, or authentication logs.
- Use Tailscale or another private-access solution for remote administration.
- Keep Proxmox, Hermes Agent, and container packages updated.
- Review third-party installation scripts before executing them with root privileges.
- Avoid publishing real network addresses, device identifiers, or private infrastructure diagrams.

### Recommended `.gitignore`

Add a `.gitignore` file to prevent accidentally committing sensitive files.

```gitignore
# Environment variables and credentials
.env
.env.*
!.env.example
*.pem
*.key
*.p12
*.pfx
secrets/
credentials/

# Hermes private configuration
.hermes/
**/.hermes/
config.yaml

# Authentication and session data
session/
sessions/
auth/
tokens/

# Logs
*.log
logs/

# Local backups
*.bak
*.backup
*.old

# Python
__pycache__/
*.py[cod]
.venv/
venv/
```

**Important:** `.gitignore` only prevents untracked matching files from being added. It does not remove files or secrets already committed to Git history.

## 7. Useful Commands

```bash
# Start Hermes interactive chat
hermes

# Check gateway status
hermes gateway status

# Restart the gateway
hermes gateway restart

# Select or change the model
hermes model

# Check provider account information
hermes portal info

# View dashboard options
hermes dashboard --help

# Enter an LXC container from Proxmox
pct enter <ID>

# List Proxmox containers
pct list
```

## 8. References

- [Hermes Agent GitHub](https://github.com/NousResearch/hermes-agent)
- [Hermes Agent Official Documentation](https://hermes-agent.nousresearch.com/docs/)
- [Proxmox VE Community Helper Scripts](https://github.com/community-scripts/ProxmoxVE)
- [Tailscale](https://tailscale.com)
- [ntfy](https://ntfy.sh)
