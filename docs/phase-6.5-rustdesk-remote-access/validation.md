# Phase 6.5 Validation: RustDesk Remote Access & VM Hardening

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

## Validation Summary

| Check | Result |
|---|---|
| RustDesk VM running | Passed |
| RustDesk static IP configured | Passed |
| SSH hardening configured | Passed |
| SSH key login validated | Passed |
| RustDesk containers running | Passed |
| UFW LAN-only firewall configured | Passed |
| RustDesk client settings configured | Passed |
| RustDesk remote access tested | Passed |
| RustDesk VM backed up | Passed |
| Docker VM renamed to `metrics-host` | Passed |
| Ubuntu hostname renamed | Passed |
| Monitoring stack validated | Passed |
| Docker log rotation configured | Passed |
| Prometheus retention configured | Passed |
| Portainer Agent running | Passed |
| Monitoring VM disk resized | Passed |
| Ubuntu filesystem expanded | Passed |
| Final Docker validation completed | Passed |
| Final Proxmox backup completed | Passed |

---

## RustDesk Validation

![RustDesk Debian VM summary](../../screenshots-redacted/phase-6.5/01-rustdesk-debian-vm-summary.png)

![RustDesk Debian network configuration](../../screenshots-redacted/phase-6.5/02-rustdesk-debian-network-config.png)

![SSH hardening configuration](../../screenshots-redacted/phase-6.5/03-ssh-hardening-config.png)

![SSH key login validation](../../screenshots-redacted/phase-6.5/04-ssh-key-login-validation.png)

![RustDesk Docker Compose running](../../screenshots-redacted/phase-6.5/05-rustdesk-docker-compose-running.png)

![RustDesk UFW LAN-only firewall rules](../../screenshots-redacted/phase-6.5/06-rustdesk-ufw-status-lan-only.png)

![RustDesk client network settings](../../screenshots-redacted/phase-6.5/07-rustdesk-client-network-settings.png)

![RustDesk client connection test](../../screenshots-redacted/phase-6.5/08-rustdesk-client-connection-test.png)

![RustDesk Proxmox backup](../../screenshots-redacted/phase-6.5/09-rustdesk-proxmox-backup.png)

---

## Docker Monitoring Maintenance Validation

[Proxmox VM renamed metrics-host](../../screenshots-redacted/phase-6.5/01-proxmox-vm-renamed-metrics-host.png)

[Ubuntu hostname renamed metrics-host](../../screenshots-redacted/phase-6.5/02-ubuntu-hostname-renamed-metrics-host.png)

![Monitoring stack before maintenance](../../screenshots-redacted/phase-6.5/03-monitoring-stack-before-maintenance.png)

![Docker log rotation config](../../screenshots-redacted/phase-6.5/04-docker-log-rotation-config.png)

![Prometheus retention config](../../screenshots-redacted/phase-6.5/05-prometheus-retention-config.png)

![Portainer Agent running](../../screenshots-redacted/phase-6.5/01-monitoring-vm-portainer-agent-running.png)

![Proxmox disk resized to 50GB](../../screenshots-redacted/phase-6.5/08-proxmox-disk-resized-to-50gb.png)

![Ubuntu disk expanded inside VM](../../screenshots-redacted/phase-6.5/09-ubuntu-disk-expanded-inside-vm.png)

![Final Docker validation after resize](../../screenshots-redacted/phase-6.5/10-final-docker-validation-after-resize.png)

![Final backup after monitoring maintenance](../../screenshots-redacted/phase-6.5/11-final-backup-after-monitoring-maintenance.png)

---

## Conclusion

Phase 6.5 passed validation.

The recorded phase results covered LAN-only RustDesk access, monitoring
hardening, retention limits, disk expansion and backup creation. Final
cleanup completed Portainer Server on `container-admin-host` and connected
the `metrics-host` Agent, as recorded in the
[Portainer validation](docker-management-portainer.md#validation). Portainer
is no longer current and has not been removed. No backup restore result is
recorded here.
