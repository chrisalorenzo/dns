# Phase 6 Diagrams: Proxmox, Omada & Monitoring Foundation

> **Historical phase record.** The Omada controller was deployed in Phase 6 and is now retired.
> See [Project 1 closeout](../project-closeout.md) and [current status](../../phase-state.md)
> for the later service state and the follow-up network project.

## Service Layout

```text
Proxmox Host - 192.0.2.80
├── Omada Controller LXC - 192.0.2.30
└── Docker Monitoring VM - 192.0.2.81
    ├── Grafana
    ├── Prometheus
    ├── Alertmanager
    └── Blackbox Exporter
```

---

## Final Infrastructure Foundation

![Project 1 foundation at closeout](../../diagrams/home-network-infra-lab-foundation.svg)

---

## What This Shows

- Proxmox hosts the infrastructure service layer.
- Omada Controller ran in an LXC container during Phase 6; it is now retired.
- Monitoring services run in a dedicated Docker VM.
- Grafana, Prometheus, Alertmanager, and exporters are isolated from the desktop workstation.
- Core infrastructure services now operate independently from daily-use systems.

---

## Result

Phase 6 migrates core infrastructure services into Proxmox, improving operational stability, service separation, and long-term maintainability.
