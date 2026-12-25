# Phase 5.5 Overview: Tailscale Subnet Router

> **Historical phase record.** Omada was a historical validation target and is now retired.
> See [Project 1 closeout](../project-closeout.md) and [current status](../../phase-state.md)
> for the later service state and the follow-up network project.

![status](https://img.shields.io/badge/status-complete-brightgreen)
![scope](https://img.shields.io/badge/scope-remote_access-blue)
![platform](https://img.shields.io/badge/platform-Debian-lightgrey)
![access](https://img.shields.io/badge/access-Tailscale-purple)

## Purpose

Phase 5.5 adds a dedicated Tailscale subnet router VM to provide remote access to internal lab services by their normal LAN IP addresses.

The goal was to improve the original Phase 5 remote access design by centralizing remote LAN routing through a lightweight Debian VM instead of installing Tailscale directly on every service.

## Why This Was Added

The lab already had secure remote access through Tailscale. However, accessing internal services by LAN IP required a cleaner routing design.

The subnet router solves this by advertising the home LAN subnet into Tailscale:

~~~text
192.0.2.0/24
~~~

Phase 5.5 validated trusted Tailscale client access to Pi-hole, Proxmox,
Grafana, Omada and RustDesk without public forwarding. Omada is now retired.

## VM Role

| VM | IP Address | Role |
|---|---:|---|
| `subnet-router` | `192.0.2.84` | Advertises `192.0.2.0/24` into Tailscale |

## Scope

Included:

- Dedicated Debian VM
- DHCP reservation using Proxmox virtual NIC MAC
- Tailscale installation
- IPv4 forwarding
- LAN subnet advertisement
- Tailscale route approval
- UFW routing rules
- Remote LAN access validation
- Proxmox backup

Not included:

- VLAN routing
- Exit node configuration
- Public port forwarding
- Docker
- Application hosting

## Historical Remote Access Targets

| Service | Address |
|---|---|
| Pi-hole VIP | `http://192.0.2.10/admin` |
| Proxmox | `https://192.0.2.80:8006` |
| Grafana | `http://192.0.2.81:3000` |
| Omada Controller, now retired | `https://192.0.2.10` |
| RustDesk Server | `192.0.2.83` |

## Outcome

At the end of Phase 5.5, trusted remote devices could reach the historical
targets through Tailscale without public forwarding. This is not a current
service inventory.
