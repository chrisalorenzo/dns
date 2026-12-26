# Phase 6.5 Diagrams: RustDesk Remote Access & VM Hardening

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

## Final Pre-Cutover Service Layout

```text
Proxmox Host - 192.0.2.80
├── CT: network-controller - 192.0.2.30
├── VM: remote-access-host - 192.0.2.83
│   ├── rustdesk-hbbs
│   ├── rustdesk-hbbr
│   └── UFW LAN-only firewall
└── VM: metrics-host - 192.0.2.81
    ├── Grafana
    ├── Prometheus
    ├── Alertmanager
    ├── Blackbox Exporter
    └── Portainer Agent
```

---

## RustDesk Access Flow

```text
Laptop / Gaming PC / Phone
        ↓
RustDesk Client
        ↓
remote-access-host - 192.0.2.83
        ├── hbbs
        └── hbbr
```

---

## Completed Historical Docker Management Layout

```text
container-admin-host VM - 192.0.2.82 (historical)
└── Portainer Server
    ↓
metrics-host VM - 192.0.2.81
└── Portainer Agent - 9001
```

---

## Project Boundary

This phase closes the remote access and VM hardening work for Project 1.

Managed router and switch cutovers were completed in
[netlab](https://github.com/stayZ3RO/netlab), followed by the UniFi refresh.
Phase 2 VLAN segmentation and zone-based firewall work is in progress there. Portainer is no longer
current and has not been removed.
