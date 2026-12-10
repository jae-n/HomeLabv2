### Install (Proxmox VE Helper-Script)

Run this command from the **Proxmox host shell** as `root`. Do not run it inside an existing LXC container.

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/pihole.sh)"
```

The helper script creates a new LXC container and installs Pi-hole inside it.

**Installation choices:**

- Choose **Default** for the recommended settings.
- Choose **Advanced** if you want to customize the container ID, hostname, static IP address, gateway, DNS, or root password.
- Use an IP address outside your router's DHCP allocation range, or create a DHCP reservation on your router.
- The IP address shown in this example is represented by `PIHOLE_IP` in the rest of this README.

**After installation:**

1. Review the script's final output for the container ID and IP address.
2. Open a Proxmox shell and enter the new container:

   ```bash
   pct enter CTID
   ```

   Replace `CTID` with the actual container ID.

3. Set the Pi-hole web interface password:

   ```bash
   pihole setpassword
   ```

4. Open the web interface:

   ```text
   http://PIHOLE_IP/admin/
   ```

**Security note:** This script runs with root privileges on the Proxmox host. Review the script and its source before executing it.

- Helper-script information: https://community-scripts.org/scripts?type=ct&q=pi&preview=pihole
- Script source: https://github.com/community-scripts/ProxmoxVE/blob/main/ct/pihole.sh
