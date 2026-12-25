# Phase 6 Validation: Proxmox, Omada & Docker Monitoring Foundation

> **Historical phase record.** The Omada controller was deployed in Phase 6 and is now retired.
> See [Project 1 closeout](../project-closeout.md) and [current status](../../phase-state.md)
> for the later service state and the follow-up network project.

## Validation Summary

| Validation Item | Expected Result | Status |
|---|---|---|
| Proxmox host online | Host reachable at `192.0.2.80` | Passed |
| Omada Controller online | Controller reachable at `192.0.2.30:8043` | Passed |
| ER605 preconfigured | LAN/DHCP/DNS staged before cutover | Passed |
| Docker monitoring VM running | VM online at `192.0.2.81` | Passed |
| Monitoring stack migrated | Grafana/Prometheus stack runs from VM | Passed |
| Grafana reachable | UI reachable from Docker VM IP | Passed |
| Gaming PC no longer required | Old Docker stack stopped | Passed |
| Proxmox backup complete | Backup stored on `hdd-storage` | Passed |
| Managed switch adopted | Switch visible and adopted in Omada | Passed |
| Client through switch validated | Client reached core services through switch | Passed |

---

## 1. Proxmox Host Validation

![Proxmox node summary](../../screenshots/phase-6/03-proxmox-node-summary.jpeg)

Result: Proxmox host is online and hosting lab services.

---

## 2. Omada Controller Validation

[Omada Controller dashboard](../../screenshots/phase-6/04-controller-dashboard.jpeg)

Historical result: Omada Controller ran from the Proxmox LXC. It is now retired.

---

## 3. ER605 Preconfiguration Validation

![ER605 address reservations](../../screenshots-redacted/phase-6/05-er605-address-reservations.jpeg)

(The matching LAN/DHCP settings screenshot was removed: its summary
table row showed the gateway IP unredacted, unlike the detail fields
below it.)

Result: ER605 was staged with the existing LAN plan and Pi-hole VIP DNS target.

---

## 4. Docker Monitoring VM Validation

![Docker VM summary](../../screenshots-redacted/phase-6/07-docker-vm-summary.png)

![Docker Compose monitoring stack running](../../screenshots-redacted/phase-6/08-docker-compose-monitoring-running.png)

Result: Monitoring stack runs on the dedicated Docker VM.

---

## 5. Grafana Validation

![Grafana running from Docker VM](../../screenshots-redacted/phase-6/09-grafana-running-from-docker-vm.png)

Result: Grafana is reachable from the Docker VM IP.

---

## 6. Backup Validation

![Proxmox backup to hdd-storage](../../screenshots-redacted/phase-6/10-proxmox-backup-to-hdd-storage.png)

Result: Proxmox backup target is working.

---

## 7. Gaming PC Dependency Removed

![Gaming PC Docker stopped](../../screenshots-redacted/phase-6/11-gaming-pc-docker-stopped.png)

Result: Monitoring no longer depends on the gaming PC.

---

## 8. Managed Switch Pre-Staging

![Switch adopted in Omada](../../screenshots-redacted/phase-6/switch-prep/02-switch-adopted-in-omada.png)

![Client test through managed switch](../../screenshots-redacted/phase-6/switch-prep/05-client-test-through-managed-switch.png)

Result: Managed switch was adopted and tested before future cutover work.

---

## Conclusion

Phase 6 passed validation.

At the end of Phase 6, the lab had the recorded Proxmox foundation, Omada
Controller, monitoring VM, ER605 staging, switch pre-staging and created
backups. This is a historical result, not the current service inventory.
The record does not establish a backup restore test.
