## Tailscale – Remote Access

Tailscale provides secure remote access to self-hosted applications and devices without requiring public port forwarding.

### Features
- Secure remote access to self-hosted services.
- Connect to your home network from outside your home.
- Access Proxmox, TrueNAS, Homepage, Pi-hole, and other services.
- Private device-to-device networking.
- No need to expose application ports publicly.

### Proxmox Subnet Router Setup

Tailscale is installed on the Proxmox host and can be configured to provide remote access to your home network.

**Run these commands on the Proxmox host shell as `root`, not inside an LXC container or VM.**

Enable IPv4 forwarding:

```bash
cat > /etc/sysctl.d/99-tailscale.conf <<'EOF'
net.ipv4.ip_forward = 1
EOF

sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Advertise the home network subnet:

```bash
tailscale set --advertise-routes=YOUR_HOME_SUBNET
```

Then:

1. Open the [Tailscale Admin Console](https://login.tailscale.com/admin/machines).
2. Find the Proxmox host.
3. Open its route settings.
4. Approve the advertised subnet route.
5. Connect another device to your Tailscale network and test access to your home services.

**Important Notes**
- Replace `YOUR_HOME_SUBNET` with your actual home network subnet.
- The advertised subnet route must be approved before other Tailscale devices can use it.
- Proxmox firewall rules and other network firewall settings can still block access.
- Review Tailscale access controls to restrict which users and devices can reach your home network.
- Subnet routing provides access to your home LAN; it does not configure Proxmox as an internet exit node.

### Useful Links
- [Tailscale Official Website](https://tailscale.com/)
- [Tailscale Documentation](https://tailscale.com/docs/)
- [Proxmox Integration Guide](https://tailscale.com/docs/integrations/proxmox)
- [Subnet Router Setup](https://tailscale.com/docs/features/subnet-routers/how-to/setup)
