# Screenshot Index

Visual documentation of every major component of the homelab build. All screenshots are stored in [`screenshots/`](../screenshots/) and are real, working configurations.

| # | File | Description |
|---|------|-------------|
| 01 | `01-proxmox-summary.png` | Datacenter overview with both VMs running |
| 02 | `02-proxmox-network.png` | Physical NICs and virtual bridges (vmbr0, vmbr1, vmbr2) |
| 03 | `03-proxmox-vm100-hardware.png` | Ubuntu Server VM hardware (net0 tag=20) |
| 04 | `04-proxmox-vm101-hardware.png` | OPNsense VM hardware (WAN, LAN trunk, OPT1) |
| 05 | `05-proxmox-bridge-vlan.png` | VLAN-aware bridge config with tap/trunk assignments |
| 06 | `06-main-pc-ipconfig.png` | Main PC network configuration (VLAN 10 / WAN) |
| 07 | `07-main-pc-ping-tests.png` | Connectivity verification to gateway, server, internet |
| 08 | `08-ubuntu-server-ip.png` | Ubuntu Server IP and interfaces |
| 09 | `09-ubuntu-server-netplan.png` | Static netplan configuration |
| 10 | `10-opnsense-dashboard.png` | OPNsense system overview |
| 11 | `11-opnsense-interfaces-overview.png` | OPNsense interface assignments |
| 12 | `12-opnsense-vlan-devices.png` | VLAN sub-interfaces (tags 10/20/30/40) |
| 13 | `13-opnsense-dhcp-trusted.png` | DHCP — Trusted VLAN |
| 14 | `14-opnsense-dhcp-lab.png` | DHCP — Lab VLAN |
| 15 | `15-opnsense-dhcp-iot.png` | DHCP — IoT VLAN |
| 16 | `16-opnsense-dhcp-guest.png` | DHCP — Guest VLAN |
| 17 | `17-opnsense-fw-rules-trusted.png` | Firewall rules — Trusted VLAN |
| 18 | `18-opnsense-fw-rules-lab.png` | Firewall rules — Lab VLAN |
| 19 | `19-opnsense-fw-rules-IoT.png` | Firewall rules — IoT VLAN |
| 20 | `20-opnsense-fw-rules-guest.png` | Firewall rules — Guest VLAN |
| 21 | `21-switch-vlan-config.png` | Managed switch 802.1Q VLAN configuration |
| 22 | `22-switch-vlan1-membership.png` | VLAN 1 port membership |
| 23 | `23-switch-vlan10-membership.png` | VLAN 10 port membership (trunk + access) |
| 24 | `24-switch-port-pvid.png` | Switch port PVID assignments |
| 25 | `25-grafana-node-exporter-full.png` | Node Exporter Full dashboard |
| 26 | `26-grafana-opnsense-monitoring.png` | OPNsense SNMP monitoring dashboard |
| 27 | `27-grafana-docker-logs.png` | Docker log aggregation dashboard |
| 28 | `28-grafana-opnsense-syslog-explore.png` | OPNsense firewall logs in Grafana Explore |
| 29 | `29-prometheus-target-health.png` | Prometheus scrape target health |
| 30 | `30-uptime-kuma.png` | Uptime Kuma availability monitors |
| 31 | `31-portainer-dashboard.png` | Portainer Docker environment overview |

The full annotated descriptions are maintained in [`screenshots/README.md`](../screenshots/README.md).

---
Signed-off-by: Alexandr Tuceac <nakinov72@gmail.com>
