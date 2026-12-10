# Proxmox LXC Container Updates & Automation

A guide to automating routine operating system updates for Proxmox LXC containers using the [Proxmox Community Helper Scripts](https://github.com/community-scripts/ProxmoxVE).

This guide covers manual container updates, automated OS maintenance, application-specific updates, update history, and generating reports across multiple LXC containers.

> These are personal setup notes, not official documentation. Community Helper Scripts and their installation methods can change. Verify the current instructions before installing or running scripts.

## Overview

Keeping LXC containers updated is important for security, stability, and reliability. When managing multiple containers in Proxmox, manually updating each one can become time-consuming.

This guide covers how to:

- Manually update individual LXC containers.
- Update the underlying Linux operating system.
- Automate OS updates using a Cron job.
- Run updates across all LXC containers manually.
- Update application-specific services.
- Check update history and recently upgraded packages.
- Generate an update report across all LXC containers.
- Establish a maintenance schedule.

## Prerequisites

- A working Proxmox VE installation.
- One or more LXC containers.
- Root access to the Proxmox host.
- Internet connectivity.
- Basic familiarity with Linux commands.

## 1. Manually Update an Individual LXC Container

Connect to your container through the Proxmox console or SSH.

### Update the Linux operating system

For Debian and Ubuntu-based containers:

```bash
apt update
apt upgrade -y
```

These commands:

- `apt update` refreshes the package repository information.
- `apt upgrade -y` installs available package updates without asking for confirmation.

**Important:** Updating the Linux operating system does not necessarily update applications or services installed inside the container.

Review important updates and take backups before upgrading critical services.

## 2. Update Applications Installed Through Community Helper Scripts

Some Proxmox Community Helper Script containers include application-specific update commands.

For example, Vaultwarden may support:

```bash
update
```

The command updates the application or service installed inside the container, depending on its implementation.

**Important considerations:**

- Not every container supports the `update` command.
- Application update commands vary between containers.
- Do not assume that `update` is a universal Linux command.
- Check the individual container's documentation before executing it.

## 3. Automate LXC Operating System Updates

The [Proxmox Community Helper Scripts](https://community-scripts.github.io/ProxmoxVE/) project provides tools for managing and updating LXC containers.

An LXC updater can schedule routine operating system updates automatically.

### Install the LXC updater

Visit the Community Helper Scripts project:

https://community-scripts.github.io/ProxmoxVE/

Find the LXC updater and follow its current installation instructions.

In the configuration demonstrated in the original tutorial:

1. Choose **Add** to install the scheduled task.
2. Confirm the installation.
3. The installer configures a Cron job.
4. The demonstrated schedule runs weekly.

The exact schedule and supported features depend on the updater version and its configuration. Verify the installed Cron job rather than assuming the schedule.

### Inspect the Cron configuration

The root user's Cron configuration on Debian-based Proxmox systems is commonly stored at:

```bash
/var/spool/cron/crontabs/root
```

List scheduled tasks:

```bash
crontab -l
```

Edit the root user's Cron jobs:

```bash
crontab -e
```

**Important:** The scheduled updater handles operating system package updates according to its implementation. It does not necessarily update every application or service installed inside your containers.

## 4. Manually Update All LXC Containers

If you prefer to control when updates happen, use the Community Helper Scripts manual LXC updater.

The manual updater allows you to initiate updates across supported containers when maintenance is appropriate.

This is useful if you:

- Prefer to review updates before applying them.
- Want to avoid unexpected maintenance during business hours.
- Need to coordinate updates with running services.
- Prefer to perform maintenance during scheduled downtime.

Refer to the Community Helper Scripts documentation for the current manual updater instructions.

## 5. Application-Specific Updates

Some applications have their own update commands.

### Pi-hole

Update Pi-hole using:

```bash
pihole -up
```

This runs Pi-hole's application-specific update process.

### Vaultwarden

Some Community Helper Script installations support:

```bash
update
```

This depends on the container's implementation.

### Other Community Helper Script Containers

Many containers provide an application-specific command such as:

```bash
update
```

However, support and behavior vary.

Always verify the command using the documentation for the installed application.

**Remember:** Application updates and Linux operating system updates are separate maintenance tasks.

## 6. Checking Update History and Recently Updated Packages

After running automated or manual updates, you may want to verify what was actually updated inside your LXC containers.

### Check APT Update History

Run inside a Debian or Ubuntu-based LXC container:

```bash
cat /var/log/apt/history.log
```

This displays information such as:

- Date and time updates started and finished.
- Packages installed.
- Packages upgraded.
- Packages removed.

For a cleaner summary:

```bash
grep -E "Start-Date|End-Date|Upgrade:|Install:|Remove:" /var/log/apt/history.log
```

### Check Recently Upgraded Packages

To see package version changes:

```bash
grep " upgrade " /var/log/dpkg.log
```

To display the 30 most recent package upgrades:

```bash
grep " upgrade " /var/log/dpkg.log | tail -30
```

This displays package names along with their previous and new versions.

### Check Automatic Update Logs on Proxmox

If you're using the Community Helper Scripts LXC updater, you can inspect Cron activity from the Proxmox host.

On systems that log Cron activity to syslog:

```bash
grep CRON /var/log/syslog
```

To narrow down the results:

```bash
grep -iE "lxc|update|cron" /var/log/syslog
```

You can also inspect the Cron service journal:

```bash
journalctl -u cron
```

**Important:** Cron logs show scheduled task execution, not necessarily every package successfully updated. Check the individual container's APT and DPKG logs to verify package changes.

Log locations and availability depend on the system's logging configuration.

### Check Which Packages Still Need Updates

Inside an LXC container:

```bash
apt update
apt list --upgradable
```

This refreshes package information and lists packages with available updates without installing them.

## 7. Check Update History Across All LXC Containers

Instead of logging into every container individually, you can run the following script directly from the Proxmox host.

This script checks recent Linux package update activity across running LXC containers.

### Create the update report script

Create a new file on the Proxmox host:

```bash
nano lxc-update-report.sh
```

Add the following:

```bash
#!/bin/bash

echo "========================================"
echo "       PROXMOX LXC UPDATE REPORT"
echo "========================================"
echo "Report Date: $(date)"
echo ""

for CT in $(pct list | awk 'NR>1 {print $1}'); do

    echo "========================================"
    echo "Container ID: $CT"
    echo "========================================"

    if ! pct status "$CT" | grep -q "status: running"; then
        echo "Container is not running. Skipping."
        echo ""
        continue
    fi

    pct exec "$CT" -- bash -c '

        echo "Recent Package Updates:"
        grep " upgrade " /var/log/dpkg.log 2>/dev/null | tail -15

        echo ""
        echo "Recent APT Activity:"
        grep -E "Start-Date|End-Date|Upgrade:|Install:" \
        /var/log/apt/history.log 2>/dev/null | tail -15

    '

    echo ""

done

echo "========================================"
echo "          REPORT COMPLETE"
echo "========================================"
```

### Make the script executable

```bash
chmod +x lxc-update-report.sh
```

### Run the report

```bash
./lxc-update-report.sh
```

### Save the report to a file

You can also save the output for future reference:

```bash
./lxc-update-report.sh | tee lxc-update-report.txt
```

This creates a text file containing the report.

### Script Limitations

- The script runs on the Proxmox host, not inside an individual container.
- It only checks running containers.
- It assumes the containers have Bash available.
- It checks Debian/Ubuntu-style APT and DPKG logs.
- It does not track every application-specific update performed through commands such as `update` or `pihole -up`.
- Package history may be rotated or deleted over time.
- Containers using other Linux distributions may require different logging commands.
- The report checks update history; it does not perform updates.

## 8. Recommended Maintenance Schedule

A combination of automated operating system updates and manually managed application updates provides better control over maintenance.

| Maintenance Task | Recommended Frequency |
|---|---|
| Linux OS updates | Weekly |
| Application updates | Monthly or as needed |
| Security updates | As soon as practical |
| Proxmox host updates | Monthly or as needed |
| Container update history review | Weekly |
| VM and container backups | Before major updates |
| Review update failures | Weekly |

These are suggested maintenance intervals, not requirements. Critical security updates may need attention sooner.

## 9. Important Considerations

Before enabling automated updates, consider the following:

**Backups:** Take backups before major updates.

**Service availability:** Updates may require service or container restarts.

**Application compatibility:** Application updates can introduce breaking changes.

**Network dependencies:** Updating VPN, DNS, or networking containers may temporarily interrupt connectivity.

**Storage:** Ensure sufficient storage space is available.

**Testing:** Consider testing updates on non-critical containers first.

**Maintenance windows:** Schedule updates during periods of low usage for important services.

## 10. Useful Commands

| Command | Description |
|---|---|
| `apt update` | Refresh package repositories |
| `apt upgrade -y` | Install available package updates |
| `pihole -up` | Update Pi-hole |
| `update` | Run a supported application-specific updater |
| `crontab -l` | List scheduled Cron jobs |
| `crontab -e` | Edit scheduled Cron jobs |
| `cat /var/log/apt/history.log` | View APT update history |
| `grep " upgrade " /var/log/dpkg.log` | View upgraded packages |
| `apt list --upgradable` | View pending package updates |
| `pct list` | List Proxmox containers |
| `pct status <ID>` | Check container status |
| `pct enter <ID>` | Enter an LXC container |
| `./lxc-update-report.sh` | Generate an LXC update report |

## 11. Resources

- [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview)
- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Proxmox Community Helper Scripts](https://github.com/community-scripts/ProxmoxVE)
- [Community Helper Scripts Website](https://community-scripts.github.io/ProxmoxVE/)

## 12. Final Thoughts

Automating LXC operating system updates can save significant time when managing multiple containers in Proxmox.

However, remember that operating system updates and application updates are two separate processes.

A good approach is to automate routine OS updates while manually scheduling application updates and major maintenance.

Regularly reviewing update history also helps identify failed updates, unexpected package changes, and containers that may have been overlooked.

Keep your containers updated, backed up, and secure!
