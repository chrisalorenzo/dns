# Managed Switch Pre-Staging

> **Superseded plan and procedure.** The pre-cutover design was superseded
> by the completed [netlab cutover](https://github.com/stayZ3RO/netlab) and
> the 2026-09-27 UniFi gateway and switch refresh. The steps below must not
> be run. They preserve the original staging record, not current targets.

## Overview

This document covers managed switch pre-staging completed before the later managed network cutover work.

The goal was to adopt the managed switch into Omada, validate connectivity, keep all ports on the default flat LAN, and prepare the switch to become the core switch during the ER605 cutover.

This was completed before VLAN segmentation. VLANs are handled in the separate managed network / Project 2 scope.

---

## Why This Was Done Before Cutover

Pre-staging the switch before the live router cutover reduced risk and downtime.

This allowed the switch to be validated while the current network was still stable.

The staging process confirmed:

- the switch could be discovered by Omada
- the switch could be adopted into the Omada Controller
- the switch could operate on the existing flat LAN
- clients connected through the switch could reach DNS, Proxmox, Omada, and Grafana
- the switch was ready for later use as the core switch in the follow-up managed network project

---

## Switch State During Pre-Staging

During pre-staging, the switch received a temporary DHCP address from the current Deco-managed network.

| State | IP Address | Notes |
|---|---:|---|
| Temporary Staging IP | `192.0.2.59` | Assigned during pre-cutover testing |
| Planned Final Management IP | `192.0.2.2` | To be assigned/reserved after ER605 cutover |
| Omada Controller | `192.0.2.30` | Controller used to adopt/manage the switch |
| VLAN State | Default LAN / VLAN 1 only | No VLAN segmentation yet |

The switch could not be reserved as `192.0.2.2` from the Deco DHCP interface during staging, so the temporary DHCP address was kept for Phase 6 validation.

The target management IP for the switch was documented as `192.0.2.2` for the later managed network cutover.

---

## Historical Target Switch Configuration

| Item | Planned Value |
|---|---:|
| Managed Switch IP | `192.0.2.2` |
| Gateway | `192.0.2.1` |
| DNS | `192.0.2.10` |
| Controller | `192.0.2.30` |
| VLAN State | Flat LAN during Project 1; VLANs deferred to separate managed network project |

---

## Initial Port Plan

| Port | Planned Use |
|---:|---|
| 1 | Uplink to ER605 LAN |
| 2 | Proxmox Host |
| 3 | dns-primary |
| 4 | dns-secondary |
| 5 | Main Deco AP |
| 6 | Gaming PC |
| 7 | Optional unmanaged switch |
| 8 | Spare / laptop testing |

During Phase 6 staging, Port 1 was used as a temporary uplink to the existing working LAN.

The plan assigned Port 1 as the later ER605 LAN uplink. The later cutover
record is in netlab; this staging record does not establish the final port
or address assignment.

---

## Steps Completed

1. Connected the managed switch to the current working LAN.
2. Opened the Omada Controller at `https://192.0.2.30:8043`.
3. Confirmed the switch appeared as pending adoption.
4. Adopted the switch into Omada.
5. Kept the switch on the default LAN / VLAN 1.
6. Left VLAN segmentation unconfigured.
7. Tested connectivity through the switch using a client device.
8. Confirmed access to core services through the switch.

---

## Validation Commands

Validation was performed from a client connected through the managed switch.

```powershell
ipconfig /all
ping 192.0.2.1
ping 192.0.2.30
ping 192.0.2.10
ping 192.0.2.59
ping 192.0.2.80
ping 192.0.2.81
nslookup google.com 192.0.2.10
```

Browser validation:

```text
Omada:    https://192.0.2.30:8043
Proxmox:  https://192.0.2.80:8006
Grafana:  http://192.0.2.81:3000
```

---

## Screenshot Evidence

### Switch Pending Adoption

![Switch pending adoption](../../screenshots-redacted/phase-6/switch-prep/01-switch-pending-adoption.png)

This screenshot shows the managed switch discovered by the Omada Controller before adoption.

---

### Switch Adopted in Omada

![Switch adopted in Omada](../../screenshots-redacted/phase-6/switch-prep/02-switch-adopted-in-omada.png)

This screenshot shows the managed switch successfully adopted into Omada.

---

### Omada Controller Dashboard

[Omada Controller dashboard](../../screenshots/phase-6/switch-prep/04-controller-dashboard.jpeg)

This screenshot confirms the Omada Controller was reachable and managing the network environment during switch staging.

---

### Client Test Through Managed Switch

![Client test through managed switch](../../screenshots-redacted/phase-6/switch-prep/05-client-test-through-managed-switch.png)

This screenshot validates that a client connected through the managed switch could reach core services and DNS.

---

## Result

The managed switch was successfully pre-staged.

The switch was adopted into Omada, validated on the existing flat LAN, and confirmed ready for the later managed network cutover.

The plan proposed `192.0.2.2` after the ER605 cutover. This record does not
prove that reservation was made; the gateway and switch were later replaced.

---

## Next Step

The follow-up managed network project completed the router and switch
cutovers and moved Deco into AP mode. The later UniFi refresh replaced
the ER605 and Omada-managed switch.

VLAN segmentation is deferred to the separate managed network project.

Historical note: the ER605 cutover was completed in the follow-up [netlab project](https://github.com/stayZ3RO/netlab), and the router and switch were later replaced by a UniFi UDM Pro and USW-24-PoE on 2026-09-27.
