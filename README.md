# homelab-nkv

**A home lab that behaves like a small production environment.** Proxmox VE hosts a virtualized OPNsense firewall, a segmented 802.1Q network, a Docker-based observability stack, and a set of self-hosted services — all documented, including the failures.

**Built by:** Alexandr Tuceac · [@nkv-alex](https://github.com/nkv-alex) · nakinov72@gmail.com

---

## At a glance

| | |
|---|---|
| Hypervisor | Proxmox VE 9.1.7 on HP EliteDesk G4 600 (i5-8500, 32 GB RAM) |
| Routing / firewall | OPNsense 25.1 (VM 101), 4 active VLANs + management |
| Application host | Ubuntu Server 24.04 LTS (VM 100), Docker Engine + Portainer |
| Observability | Prometheus · Grafana · Node Exporter · SNMP Exporter · Loki · Alloy · Uptime Kuma |
| Network services | Pi-hole (DNS/DHCP-ad-blocking) · Unbound with DNSSEC · Nginx Proxy Manager · Tailscale |
| Storage | 256 GB NVMe (OS/VMs/Docker) + 1 TB HDD (data) |
| Documentation | 4 guides + 31 annotated screenshots |

---

## Contents

1. [Why this exists](#why-this-exists)
2. [Stack layers](#stack-layers)
3. [Network design](#network-design)
4. [Services](#services)
5. [Observability](#observability)
6. [Hardware and virtual machines](#hardware-and-virtual-machines)
7. [Storage layout](#storage-layout)
8. [Reaching the lab](#reaching-the-lab)
9. [Things that broke, and the fixes](#things-that-broke-and-the-fixes)
10. [Roadmap](#roadmap)
11. [Documentation](#documentation)
12. [Skills exercised](#skills-exercised)

---

## Why this exists

This is my personal sandbox for infrastructure work. Instead of following tutorials in isolation, I built a lab where the same decisions that matter in production matter here too: address planning, trust boundaries, firewall policy, telemetry, and change documentation.

The rule I followed: **change one thing, test it, write it down.** The result is a repo that works as both a build log and a troubleshooting reference — the mistakes are kept on purpose.

---

## Stack layers

```
┌─ Physical ────────────────────────────────────────────────────────────┐
│  ISP router → EliteDesk (eno1 + I350-AM2) → JGS516PE managed switch  │
│  UPS: CyberPower CP1500AVR                                           │
└───────────────────────────────────────────────────────────────────────┘
                              │
┌─ Virtualization (Proxmox VE) ─────────────────────────────────────────┐
│  vmbr0 = WAN bridge 192.168.0.0/24    vmbr1 = VLAN-aware LAN bridge   │
│  VM 101 OPNsense: vtnet0 → vmbr0 (WAN), vtnet1 → vmbr1 (trunk)        │
│  VM 100 ubuntu-server: net0 → vmbr1, tag=20 (Lab access port)        │
└───────────────────────────────────────────────────────────────────────┘
                              │
┌─ Network ─────────────────────────────────────────────────────────────┐
│  VLAN 10 Trusted │ VLAN 20 Lab │ VLAN 30 IoT │ VLAN 40 Guest         │
│  VLAN 1 switch mgmt (untagged) · VLAN 50 cams (planned)               │
│  Client → Pi-hole → OPNsense Unbound (DNSSEC) → Internet             │
└───────────────────────────────────────────────────────────────────────┘
                              │
┌─ Workloads (Docker on VM 100) ────────────────────────────────────────┐
│  Metrics      Prometheus 9090 · Node Exporter 9100 · SNMP Exp. 9116   │
│  Logs         Loki 3100 · Alloy 12345 + UDP 5514                     │
│  Availability Uptime Kuma 3001                                       │
│  Services     Pi-hole 53/8080 · Homepage 3002 · Portfolio 8090       │
│               NPM 80/443/81 · Minecraft 25565 · Portainer 9000       │
└───────────────────────────────────────────────────────────────────────┘
                              │
        Remote access: Tailscale mesh · Local URLs: *.homelab.local
```

---

## Network design

The lab uses **two subnets on purpose**. The ISP router and OPNsense WAN share `192.168.0.0/24`; everything behind the firewall lives in `10.0.x.0/24`. Putting both sides on one subnet caused routing conflicts in Proxmox, so the WAN/LAN split is a hard rule here.

| VLAN | Name | Subnet | Gateway | Role | State |
|---:|---|---|---|---|---|
| 1 | Switch Mgmt | `192.168.0.0/24` | — | Untagged management (hardware limitation) | Active |
| 10 | Trusted | `10.0.10.0/24` | `10.0.10.1` | Personal devices, full access | Active |
| 20 | Lab | `10.0.20.0/24` | `10.0.20.1` | VMs, monitoring, services | Active |
| 30 | IoT | `10.0.30.0/24` | `10.0.30.1` | Internet only | Active |
| 40 | Guest | `10.0.40.0/24` | `10.0.40.1` | Fully isolated | Active |
| 50 | Security Cams | `10.0.50.0/24` | `10.0.50.1` | Future camera segment | Planned |

Policy in one line: **Trusted → everything; Lab → Trusted + management, no IoT/Guest; IoT and Guest → internet only.** OPNsense rules evaluate inbound on each interface, and management access is granted explicitly via "This Firewall" rules.

The switch trunk (port 1) tags VLANs 10/20/30/40 and leaves VLAN 1 untagged; port 2 is an access port on VLAN 10 with PVID 10. See [network-architecture.md](docs/network-architecture.md) for interface mappings, rule order, and metric/log flows.

---

## Services

| Service | Endpoint | Why it is here |
|---|---|---|
| Pi-hole | `:53`, `:8080` | Network-wide ad/tracker blocking; local DNS for `*.homelab.local` |
| Unbound (OPNsense) | `10.0.20.1` | Upstream DNS with DNSSEC validation |
| Nginx Proxy Manager | `:80`, `:443`, `:81` | Clean internal hostnames for every service |
| Homepage | `:3002` | Single dashboard with live service status |
| Portfolio | `:8090` | Self-hosted personal site |
| Minecraft | `:25565` | Modded Forge server (1.20.1) on the HDD-backed disk |
| Portainer | `:9000` | Container management UI |
| Tailscale | mesh | Remote access without port forwarding |

---

## Observability

Two of the three observability pillars are implemented — metrics and logs — with availability checks on top.

- **Metrics:** Prometheus scrapes itself, Node Exporter, and OPNsense through SNMP Exporter (SNMP v2c). Raw interface IDs are rewritten into friendly names (`WAN`, `Trusted`, `Lab`, `IoT`, `Guest`) with `metric_relabel_configs`.
- **Logs:** Alloy discovers Docker containers through the socket and receives OPNsense syslog over UDP 5514 parsed as RFC3164; everything lands in Loki and is queried with LogQL in Grafana.
- **Dashboards:** Node Exporter Full (ID 1860), a custom OPNsense interface panel, and a custom Docker log panel.
- **Availability:** Uptime Kuma checks Grafana, Node Exporter, Prometheus, OPNsense, Proxmox, Loki, and Alloy every 60 seconds.

---

## Hardware and virtual machines

| Part | Detail |
|---|---|
| Server | HP EliteDesk G4 600 — Intel i5-8500, 32 GB RAM |
| Hypervisor | Proxmox VE 9.1.7 |
| NIC | 10Gtek Intel I350-AM2 dual-port PCIe |
| Switch | Netgear JGS516PE, 16-port managed PoE |
| Storage | Samsung 970 Evo 256 GB NVMe + 1 TB WD HDD |
| UPS | CyberPower CP1500AVR |

| VM | OS | Network | Address | RAM | Role |
|---:|---|---|---|---:|---|
| 100 | Ubuntu Server 24.04 LTS | VLAN 20 (`tag=20`) | `10.0.20.20` | 16 GB | Docker host, all services, monitoring |
| 101 | OPNsense 25.1 | Trunk 10/20/30/40 | `10.0.10.1` (LAN) | 2 GB | Firewall, router, DHCP, DNS |

---

## Storage layout

| Disk | Proxmox storage | VM mount | Purpose |
|---|---|---|---|
| `scsi0` — 32 GB NVMe | `local-lvm` | `/` (30 GB LV) | OS, Docker engine, container configs |
| `scsi1` — 200 GB HDD | `hdd-storage` | `/mnt/data` | Game/data workloads |

NVMe handles the random I/O of the OS and containers; the HDD handles larger, mostly sequential data. This split was added after the root filesystem filled up during an early deployment (see below).

---

## Reaching the lab

| Method | Use case | Example |
|---|---|---|
| Local IP:port | From the home network | `http://10.0.20.20:3000` |
| Local DNS | Clean names via Pi-hole + NPM | `http://grafana.homelab.local` |
| Tailscale | Remote access from anywhere | Tailscale IP / MagicDNS |

No public exposure is required for the lab itself.

---

## Things that broke, and the fixes

| Symptom | Root cause | Fix |
|---|---|---|
| All routing broken | vmbr0 and vmbr1 both on `192.168.0.0/24` | Split WAN/LAN into two subnets |
| OPNsense stopped seeing tagged traffic | VLAN-aware bridge with no trunk on the VM NIC | Added `trunks=10;20;30;40` to `net1` |
| Locked out of the switch | Management port removed from VLAN 1 | Factory reset; verify management access before VLAN changes |
| SNMP Exporter returned only health metrics | Hand-written 14-line config lacked OID mappings | Extracted the official ~61k-line `if_mib` config from the image |
| Syslog arrived but no logs in Loki | Alloy expected RFC5424, OPNsense sends RFC3164 | `syslog_format = "rfc3164"` |
| Pi-hole could not build gravity DB | Docker DNS could not reach the internet at first boot | Bootstrap DNS `1.1.1.1`/`8.8.8.8` via `dns:` in compose |
| Root filesystem at 100% | Installer used only 15 GB of a 32 GB disk | `docker system prune`, then `lvextend` + `resize2fs`; added HDD disk |

The full write-ups are in [lessons-learned.md](docs/lessons-learned.md).

---

## Roadmap

**Done:** Proxmox, Ubuntu VM, Docker/Portainer, OPNsense, VLAN segmentation, firewall lockdown, metrics, SNMP, log aggregation, Pi-hole, Homepage, portfolio, NPM, Tailscale, Minecraft.

**Next:** Active Directory lab inside Proxmox · Jellyfin · Ansible automation · Wazuh SIEM.

Phase-by-phase detail lives in [build-phases.md](docs/build-phases.md).

---

## Documentation

| File | What you'll find |
|---|---|
| [docs/build-phases.md](docs/build-phases.md) | Every build phase, status, and key configuration details |
| [docs/network-architecture.md](docs/network-architecture.md) | Topology, VLAN table, interface assignments, firewall rules, data flows |
| [docs/lessons-learned.md](docs/lessons-learned.md) | Troubleshooting notes and design takeaways |
| [docs/screenshots-index.md](docs/screenshots-index.md) | Index of all 31 captures |
| [screenshots/README.md](screenshots/README.md) | Annotated descriptions of each capture |

---

## Skills exercised

Bare-metal virtualization · VM provisioning · 802.1Q VLANs · stateful firewall policy · DNS/DHCP administration · DNSSEC · Linux server administration · Docker · Prometheus/Grafana · SNMP · Loki/Alloy · LogQL/PromQL · reverse proxying · Tailscale · managed switch configuration · VLAN-aware bridges · tiered storage · LVM expansion · systematic troubleshooting.

---

## About

Built and maintained by **Alexandr Tuceac (nkv-alex)** as a personal homelab for learning, experimentation, and documentation.

- GitHub: [github.com/nkv-alex](https://github.com/nkv-alex)
- Email: nakinov72@gmail.com

---
Signed-off-by: Alexandr Tuceac <nakinov72@gmail.com>
