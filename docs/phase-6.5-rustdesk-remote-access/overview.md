# Phase 6.5 Overview: RustDesk Remote Access & VM Hardening

> **Historical phase record.** Portainer Server was deployed on `container-admin-host`, with an Agent on
> `metrics-host`. Portainer is no longer current and has not been removed.
> See [Project 1 closeout](../project-closeout.md) and [current status](../../phase-state.md)
> for the later service state and the follow-up network project.

---

## Quick Navigation

| Page | Link |
|---|---|
| Phase Home | [README](README.md) |
| Overview | [overview.md](overview.md) |
| Step-by-Step Guide | [step-by-step.md](step-by-step.md) |
| Validation | [validation.md](validation.md) |
| Diagrams | [diagrams.md](diagrams.md) |
| Documentation Hub | [docs/](../README.md) |

---

## Purpose

Phase 6.5 prepares the lab for project closeout by validating remote access, VM hardening, monitoring maintenance, and backup readiness.

This is the final technical hardening phase before closing Project 1 and moving future routing/switching/VLAN work into a separate project.

---

## Why This Phase Matters

Before changing the network path in a future project, the lab needed:

- reliable remote access
- hardened SSH access
- LAN-only remote desktop
- controlled monitoring storage growth
- clean VM naming
- enough disk headroom
- verified backups

---

## Final Architecture

| Component | Host | IP |
|---|---|---:|
| Proxmox Host | `hypervisor` | `192.0.2.80` |
| Omada Controller | CT | `192.0.2.30` |
| Docker Monitoring | VM | `192.0.2.81` |
| RustDesk Server | VM | `192.0.2.83` |
| Portainer Server, historical | `container-admin-host` | `192.0.2.82` |

---

## RustDesk Server

| Item | Value |
|---|---|
| VM Name | `remote-access-host` |
| VM ID | `183` |
| IP Address | `192.0.2.83` |
| OS | Debian |
| Runtime | Docker Compose |
| Containers | `rustdesk-hbbs`, `rustdesk-hbbr` |
| Firewall | UFW LAN-only |

---

## Docker Monitoring VM

| Item | Value |
|---|---|
| Old VM Name | `container-services-host` |
| New VM Name | `metrics-host` |
| VM ID | `281` |
| IP Address | `192.0.2.81` |
| Disk | `50GB` |
| Docker logs | `10MB x 3 files` |
| Prometheus retention | `30d` / `10GB` |
| Portainer component | Agent only |

---

## Portainer Design

| Host | Component |
|---|---|
| `metrics-host` | Portainer Agent |
| `container-admin-host` VM | Portainer Server, completed during final Project 1 cleanup |

This was the completed historical deployment, replacing the earlier future
`container-app-host` plan. Portainer is no longer current and has not been
removed; see the [deployment record](docker-management-portainer.md).

---

## Result

The lab has validated remote access, monitoring hardening, Docker retention, disk expansion, and backup readiness.

This phase supports closing out the HA DNS / core infrastructure foundation project.
