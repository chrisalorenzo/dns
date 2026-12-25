# IP Address Plan

> **Superseded plan.** This early Deco plan was replaced by the
> [Project 1 closeout layout](../docs/project-closeout.md#final-project-1-state-historical-snapshot)
> with DNS nodes at `.60` and `.61`. The current network core is documented
> in [netlab](https://github.com/stayZ3RO/netlab). Do not run or apply this
> plan. Addresses below are historical documentation examples aligned to the
> repo's example VIP (`.10`) and DNS nodes (`.60`, `.61`).

## Network Range

192.0.2.0/24

---

## Core Infrastructure

Router (Deco): 192.0.2.1
Primary Pi-hole: 192.0.2.60
Secondary Pi-hole: 192.0.2.61
Virtual IP (VIP): 192.0.2.10

---

## DHCP Range

192.0.2.100 to 192.0.2.200

---

## Notes

* Static IPs reserved for infrastructure components
* DHCP used for client devices
* DNS routed through Pi-hole
