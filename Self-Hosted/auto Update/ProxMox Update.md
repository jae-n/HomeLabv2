# Proxmox Host Updates & Maintenance

## Overview

This document covers the update strategy, automatic update configuration, network configuration, troubleshooting, and maintenance procedures for a Proxmox VE host.

The goal is to keep the Proxmox server secure and stable while maintaining control over kernel, virtualization, networking, and storage updates.

## 1. Update Strategy

| Component | Update Method | Frequency |
|---|---|---|
| Proxmox VE host | Automatic eligible updates + manual review | Daily / Weekly review |
| Package lists | Automatic refresh | Daily |
| Security updates | Unattended upgrades when eligible | Daily |
| Kernel updates | Automatic if eligible; manual review | As available |
| Major Proxmox updates | Manual review | As needed |
| System reboot | Manual | When required |

**Important:** The host can be configured for daily unattended upgrades. Not every available Proxmox, kernel, or third-party package update is necessarily eligible for automatic installation.

Major upgrades, potentially disruptive changes, and reboots remain under manual control.

## 2. Configure Automatic Updates

Automatic updates are handled by the Debian `unattended-upgrades` package.

Run these commands directly on the Proxmox host as `root`.

### Step 1: Refresh package lists and install the package

```bash
apt update
apt install unattended-upgrades
```

### Step 2: Enable automatic updates

```bash
dpkg-reconfigure --priority=low unattended-upgrades
```

Select **Yes** when prompted to enable automatic updates.

### Step 3: Enable the service

```bash
systemctl enable --now unattended-upgrades
```

Check its status:

```bash
systemctl status unattended-upgrades
```

### Step 4: Verify automatic update configuration

Configuration file:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Expected configuration:

```ini
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Both values set to `1` enable daily package-list refreshes and unattended upgrade runs.

### Step 5: Verify daily scheduling

```bash
systemctl list-timers apt-daily.timer apt-daily-upgrade.timer
```

| Timer | Purpose |
|---|---|
| `apt-daily.timer` | Refreshes package lists |
| `apt-daily-upgrade.timer` | Runs unattended upgrades |

These timers run according to systemd scheduling. Exact execution times can vary.

### Verify installed update history

Check unattended-upgrades logs:

```bash
cat /var/log/unattended-upgrades/unattended-upgrades.log
```

Check package history:

```bash
cat /var/log/apt/history.log
```

## 3. Automatic Update Limitations

- Only packages eligible under the unattended-upgrades configuration are installed automatically.
- Not every Proxmox VE, kernel, or third-party update is necessarily included.
- The configured APT package origins determine which updates are eligible.
- Automatic updates do not guarantee an automatic reboot.
- Kernel updates may require a manual reboot before the new kernel becomes active.
- Major upgrades and potentially disruptive changes should be reviewed manually.
- Backups should be maintained before significant system changes.

### Manual Update Commands

For reviewing available updates:

Refresh package lists:

```bash
apt update
```

List available updates:

```bash
apt list --upgradable
```

Preview proposed upgrades:

```bash
apt upgrade --dry-run
```

Install upgrades manually when appropriate:

```bash
apt upgrade
```

Check Proxmox version:

```bash
pveversion -v
```

**Important:** Review the proposed package changes before confirming upgrades, especially on a production virtualization host. Avoid treating a routine package upgrade as a major Proxmox release upgrade.

## 4. Network Configuration

### Network Overview

| Setting | Value |
|---|---|
| Proxmox IP | `PROXMOX_HOST_IP` |
| Network bridge | `VM_BRIDGE` |
| Physical interface | `PHYSICAL_INTERFACE` |
| Default gateway | `GATEWAY_IP` |
| Router | `LOCAL_ROUTER` |

These are placeholders, not actual network configuration values.

### Configuration File

Location:

```bash
/etc/network/interfaces
```

Example bridge configuration:

```ini
auto vmbr0
iface vmbr0 inet static
        address <PROXMOX_IP>/<SUBNET_PREFIX>
        gateway <GATEWAY_IP>
        bridge-ports <PHYSICAL_INTERFACE>
        bridge-stp off
        bridge-fd 0

source /etc/network/interfaces.d/*
```

This is a generalized example. Replace placeholders with values matching your actual network.

### Inspect Network Configuration

```bash
ip -br addr
ip route
cat /etc/network/interfaces
```

### Test Router Connectivity

Replace the placeholder with your actual gateway address:

```bash
ping -c 4 <GATEWAY_IP>
```

### Test Internet Connectivity

```bash
ping -c 4 1.1.1.1
```

### Test DNS Resolution

```bash
ping -c 4 deb.debian.org
```

### Apply Network Configuration Changes

After editing `/etc/network/interfaces`:

```bash
ifreload -a
```

This command uses the ifupdown2 networking tools commonly used by Proxmox VE.

**Warning:** Keep local console access available when changing Proxmox networking. Incorrect bridge, gateway, or interface settings can disconnect management access and running workloads.

## 5. Network Troubleshooting Record

### December 8, 2026 — Gateway Connectivity Issue

During installation of `unattended-upgrades`, APT initially returned repository connectivity errors.

Example error:

```text
Temporary failure resolving package repositories
```

Initial connectivity testing showed that the Proxmox host could not reach its configured default gateway.

The underlying issue was an incorrect gateway configuration rather than a DNS-specific problem.

### Diagnosis

1. Inspected `/etc/network/interfaces`.
2. Checked the default route using `ip route`.
3. Tested gateway reachability.
4. Identified the incorrect gateway configuration.

### Resolution

Corrected the default gateway in `/etc/network/interfaces`.

Applied the updated configuration:

```bash
ifreload -a
```

### Verification

Tested external connectivity:

```bash
ping -c 4 1.1.1.1
```

Tested DNS resolution:

```bash
ping -c 4 deb.debian.org
```

Both connectivity tests succeeded after the configuration correction.

**Status:** Resolved. Internet connectivity and DNS resolution were restored.

## 6. Automatic Update Verification Record

### December 8, 2026

Verified the automatic update configuration on the Proxmox host.

| Check | Result |
|---|---|
| `unattended-upgrades` installed | Confirmed |
| Service enabled | Confirmed |
| Service active | Confirmed |
| Automatic package-list updates | Enabled |
| Automatic unattended upgrades | Enabled |
| Daily APT timers | Confirmed |
| Automatic reboot | Not configured as a guarantee |

Configuration verified:

```ini
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Both APT timers were present:

- `apt-daily.timer`
- `apt-daily-upgrade.timer`

**Status:** Daily automatic update scheduling confirmed at the time of verification.

Note that successful scheduling does not guarantee that every available package is eligible for automatic installation.

## 7. Useful Maintenance Commands

| Purpose | Command |
|---|---|
| Refresh package lists | `apt update` |
| List available updates | `apt list --upgradable` |
| Preview updates | `apt upgrade --dry-run` |
| Install updates manually | `apt upgrade` |
| Check Proxmox version | `pveversion -v` |
| Check unattended-upgrades | `systemctl status unattended-upgrades` |
| Check automatic update settings | `cat /etc/apt/apt.conf.d/20auto-upgrades` |
| Check daily timers | `systemctl list-timers apt-daily.timer apt-daily-upgrade.timer` |
| Inspect network interfaces | `ip -br addr` |
| Check default gateway | `ip route` |
| Test router | `ping -c 4 <GATEWAY_IP>` |
| Test internet | `ping -c 4 1.1.1.1` |
| Test DNS | `ping -c 4 deb.debian.org` |
| Review unattended-upgrades logs | `cat /var/log/unattended-upgrades/unattended-upgrades.log` |

## 8. Maintenance Policy

1. Allow daily automatic package checks and eligible unattended upgrades.
2. Review available Proxmox updates weekly.
3. Review proposed package changes before major manual upgrades.
4. Verify backups before significant system changes.
5. Schedule maintenance during low-usage periods.
6. Avoid automatic host reboots.
7. Reboot manually when required by updates.
8. Verify Proxmox services, networking, VMs, and containers after maintenance.

**Objective:** Maintain a secure and stable Proxmox virtualization host through daily automated eligible updates, regular manual reviews, and controlled maintenance.
