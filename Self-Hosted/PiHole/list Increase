
# Pi-hole (Network Ad Blocker)

Pi-hole runs in its own LXC container on Proxmox VE. It acts as a network-wide DNS sinkhole, blocking advertisements, trackers, and unwanted domains.

Pi-hole works by answering DNS requests for blocked domains with a blocking response instead of their actual destination address.

It only protects devices that use Pi-hole as their DNS resolver.

## Basics

Log in to the Pi-hole container as `root`, or enter it from the Proxmox host using:

```bash
pct enter CTID
```

Replace `CTID` with the actual Pi-hole container ID.

The Linux root login is separate from the Pi-hole web interface password.

### Set the Web Password

```bash
pihole setpassword
```

### Check Pi-hole Status

```bash
pihole status
```

### Find the Container Address

```bash
ip -br addr
```

Web interface:

```text
http://PIHOLE_IP/admin
```

## Test That Blocking Works

Use `nslookup` to query Pi-hole directly:

```bash
nslookup doubleclick.net PIHOLE_IP
```

If the domain is blocked, Pi-hole should return a blocking response, commonly `0.0.0.0`.

You can also check the request in the Pi-hole Query Log.

## Blocklists

In the Pi-hole web interface, navigate to:

**Lists → Add blocklist**

Add each URL as a blocklist, not an allowlist.

After adding or changing lists, update gravity:

```bash
pihole -g
```

### Lists in Use

| List | Purpose | URL |
|---|---|---|
| StevenBlack | Default list covering advertisements and unwanted domains | Already enabled |
| HaGeZi Pro | Advertisements and trackers | `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt` |
| HaGeZi TIF | Threat intelligence, malware, and phishing domains | `https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.txt` |

Previously reported result: approximately 1.7 million unique blocked domains.

The actual number changes as blocklists are updated and overlapping entries are removed.

### Optional Extra Lists

Test each URL before adding it. Lists can overlap heavily, so adding more lists does not necessarily improve protection.

| List | Purpose | URL |
|---|---|---|
| OISD Big | Advertisements, trackers, and unwanted domains | `https://big.oisd.nl` |
| Developer Dan | Advertisements and tracking | `https://www.github.developerdan.com/hosts/lists/ads-and-tracking-extended.txt` |

### Test Links Before Adding Them

Run this from the Pi-hole container:

```bash
for u in \
  https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt \
  https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.txt \
  https://big.oisd.nl \
  https://www.github.developerdan.com/hosts/lists/ads-and-tracking-extended.txt
do
  echo "$u"
  curl -sIL "$u" | grep -m1 HTTP
done
```

Expect a successful HTTP response, normally `200`.

A redirect may also be normal. If a URL returns an error, check the project's current documentation before adding it.

### Previously Encountered Broken Links

| Link | Result |
|---|---|
| `cdn.jsdelivr.net/gh/hagezi/...` | 403 Forbidden |
| `raw.githubusercontent.com/hagezi/.../domains/*.txt` | 404 Not Found |

The `adblock/` URLs above were used instead for the HaGeZi lists.

Pi-hole v6 supports ABP-style blocklists, but compatibility and the URL's current contents should always be checked.

### If a List Fails

Run:

```bash
pihole -g
```

Review the output for each list.

Common results:

- `Retrieval successful`: The list downloaded successfully.
- `Forbidden`: The server denied access.
- `Not found`: The URL may be incorrect or outdated.
- Connection or DNS errors: Check the container's internet and DNS connectivity.

If a list fails, test it with `curl` and retrieve the current URL from the list provider.

## Use Pi-hole on Devices

To use Pi-hole, configure the device's DNS server to:

```text
PIHOLE_IP
```

Leave the secondary DNS server empty if you want to avoid devices using an alternative resolver that bypasses Pi-hole.

**Important:** Some operating systems and devices may automatically use other DNS resolvers. A secondary DNS entry does not always behave as a strict fallback.

### Browser and Device DNS Settings

Some features can bypass Pi-hole:

- Browser Secure DNS / DNS over HTTPS.
- Android Private DNS.
- Apple iCloud Private Relay.
- VPN applications with their own DNS configuration.

Disable or configure these features if you want DNS requests to go through Pi-hole.

### Allow a Blocked Domain

If a website or application stops working:

1. Open the Pi-hole web interface.
2. Navigate to Query Log.
3. Find the blocked domain.
4. Review why it was blocked.
5. Add it to the allowlist only if you trust the domain and need it.

Avoid allowlisting entire domains or wildcard patterns unnecessarily.

### Reserve the Container Address

Reserve the Pi-hole address through the router's DHCP reservation settings so another device does not receive the same address.

Example:

| Device | Address |
|---|---|
| Pi-hole | `PIHOLE_IP` |

## Optional: Use Pi-hole Away From Home (Tailscale)

Tailscale can allow remote devices to use Pi-hole while away from home.

This requires Tailscale to be installed and working inside the Pi-hole container or another suitable DNS-routing setup.

### 1. Enable TUN Access for the LXC Container

The LXC container needs access to the TUN device.

The configuration is managed on the Proxmox host in:

```text
/etc/pve/lxc/CTID.conf
```

The required configuration depends on the container type and Proxmox setup. Review the Tailscale LXC instructions before adding device permissions.

Restarting the container may be necessary after changing its configuration.

### 2. Install and Connect Tailscale

Install Tailscale inside the container using its official installation instructions:

https://tailscale.com/kb/

Authenticate the container and confirm that it receives a Tailscale IP address.

Check the address:

```bash
tailscale ip -4
```

### 3. Configure Tailscale DNS

Open the Tailscale admin console.

Navigate to:

**DNS → Global nameservers**

Add the Pi-hole container's Tailscale IP address as a nameserver.

Enable **Override local DNS** if you want connected devices to use Pi-hole instead of their normal DNS resolvers.

Test name resolution from a remote Tailscale-connected device.

### 4. Configure Pi-hole Interface Settings

In the Pi-hole web interface, navigate to:

**Settings → DNS → Interface settings**

Select the interface mode appropriate for your Tailscale setup.

`Permit all origins` may be required when DNS requests arrive through a different network interface, but it increases exposure if the container is reachable from untrusted networks.

Only use it when firewall rules and network access restrictions protect the DNS service.

### 5. Tailscale Key Expiry

Review the Tailscale device's key-expiry settings in the admin console.

Disabling key expiry can prevent unexpected disconnections, but it also means a compromised device may retain access longer. Use this setting only when appropriate and protect the device.

## Useful Commands

| Purpose | Command |
|---|---|
| Set web password | `pihole setpassword` |
| Check Pi-hole status | `pihole status` |
| Update blocklists | `pihole -g` |
| Find container address | `ip -br addr` |
| Test DNS resolution | `nslookup example.com PIHOLE_IP` |
| Check listening ports | `ss -tulpn` |
| Check Tailscale address | `tailscale ip -4` |
| Check Tailscale status | `tailscale status` |

## Troubleshooting

| Symptom | Possible Cause and Fix |
|---|---|
| Ads are still appearing | Check whether the device uses Pi-hole as its DNS server. |
| Pi-hole web interface will not load | Verify the container is running and the web interface address is correct. |
| DNS queries fail | Check Pi-hole status, upstream DNS settings, and network connectivity. |
| A website stops working | Inspect Query Log and allowlist only the required domain if appropriate. |
| Blocklists fail to download | Test their URLs using `curl` and check the provider's current list address. |
| Remote DNS does not work | Check Tailscale connectivity, nameserver configuration, and Pi-hole interface settings. |
| Some devices bypass Pi-hole | Check Secure DNS, Private DNS, VPN settings, and alternate DNS configuration. |

## Maintenance Policy

1. Keep Pi-hole updated.
2. Review blocklists periodically.
3. Remove outdated or redundant lists.
4. Check Query Log when troubleshooting DNS problems.
5. Maintain a consistent container address.
6. Back up the LXC container through Proxmox.
7. Verify local and remote DNS resolution after configuration changes.
8. Review Tailscale access and DNS settings regularly.

**Objective:** Provide network-wide DNS filtering for advertisements, trackers, and unwanted domains while keeping DNS management under your control.
