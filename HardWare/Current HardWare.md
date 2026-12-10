
# Hardware

Hardware used to run my homelab.

**Last updated:** 2026-11-11

## Inventory

| Device | Role | Specs | Address | Notes |
|---|---|---|---|---|
| HP EliteDesk (Mini PC) | Proxmox server | Intel Core i5, 16 GB RAM, storage unknown | `PROXMOX_IP` | Runs 24/7, wired |
| Raspberry Pi 2 | Spare device | 1 GB RAM, 32-bit ARM, 100 Mb Ethernet | TBD | Uses microSD storage |
| TP-Link TL-SG1005D | Network switch | 5-port Gigabit, unmanaged | N/A | No configuration required |
| Creality K2 | 3D printer | Exact model/specifications to be confirmed | TBD | Connected to home network |

## Services on the Server

| ID | Name | Address | Role |
|---|---|---|---|
| Host | Proxmox | `PROXMOX_IP` | Hypervisor, web UI on port 8006 |
| 100 | Vaultwarden | `VAULTWARDEN_IP` | Password manager |
| 101 | Nginx Proxy Manager | `NPM_IP` | Reverse proxy |
| 104 | TrueNAS (VM) | `TRUENAS_IP` | Network storage |
| TBD | Pi-hole | `PIHOLE_IP` | Network-wide DNS filtering |

## Device Details

### HP EliteDesk (Proxmox Server)

| Item | Details |
|---|---|
| Model | HP EliteDesk Mini PC (exact model unknown) |
| CPU | Intel Core i5 |
| RAM | 16 GB |
| Storage | Unknown |
| Network | 1 Gb Ethernet |
| Role | Proxmox VE host |

**Notes:**
- Runs Proxmox VE and hosts virtual machines and LXC containers.
- RAM allocation depends on the needs of each VM and container. Leave sufficient memory for the Proxmox host and other services.
- Check the exact HP model before purchasing RAM or storage upgrades. Supported capacity and memory configuration vary by model.
- A UPS can provide backup power during outages and allow time for a controlled shutdown. Configure automatic shutdown if supported.

### Raspberry Pi 2

| Item | Details |
|---|---|
| Model | Raspberry Pi 2 Model B |
| CPU | Quad-core ARM, 32-bit |
| RAM | 1 GB |
| Storage | microSD |
| Network | 100 Mb Ethernet, no built-in Wi-Fi |
| Role | Spare device |

**Notes:**
- Best suited for lightweight tasks because of its limited processing power and network speed.
- Use a reliable microSD card and a suitable power supply.
- Potential uses include backup DNS, a Tailscale device, or lightweight monitoring.
- Check software compatibility with its 32-bit ARM architecture before installing services.

### TP-Link TL-SG1005D

| Item | Details |
|---|---|
| Model | TP-Link TL-SG1005D |
| Ports | 5 × Gigabit Ethernet |
| Type | Unmanaged switch |
| Role | Connects wired network devices |

**Notes:**
- No configuration or web interface required.
- Does not support managed VLAN configuration.

### Creality K2

| Item | Details |
|---|---|
| Model | Creality K2 |
| Network | Wi-Fi or Ethernet, depending on model |
| Role | 3D printer |

**Notes:**
- Connected to the home network.
- Exact model and network configuration can be documented once confirmed.
