# Docker Management & Portainer Visibility

> **Superseded deployment procedure.** This is the completed historical
> Portainer Server and Agent record. It is superseded by
> [current status](../../phase-state.md): Portainer is no longer the current
> Docker manager and has not been removed. These deployment steps and
> firewall commands must not be run.

![status](https://img.shields.io/badge/status-complete-brightgreen)
![scope](https://img.shields.io/badge/scope-docker_visibility-blue)
![platform](https://img.shields.io/badge/platform-Debian-lightgrey)
![tool](https://img.shields.io/badge/tool-Portainer-blue)

## Purpose

As part of final Project 1 cleanup, Docker visibility was centralized using Portainer.

The historical design separated management and monitoring. Portainer Server
ran on `container-admin-host`, and `metrics-host` ran the monitoring stack
and Portainer Agent. Portainer is no longer current and has not been removed.

## Final Design

| VM | IP Address | Role |
|---|---:|---|
| `container-admin-host` | `192.0.2.82` | Portainer Server only |
| `metrics-host` | `192.0.2.81` | Prometheus, Grafana, Alertmanager, Blackbox, Portainer Agent |
| `remote-access-host` | `192.0.2.83` | RustDesk only |

## Historical Design Rules

- Portainer Server runs only on `container-admin-host`.
- Monitoring containers stay on `metrics-host`.
- Portainer Agent runs on Docker hosts that should be managed remotely.
- RustDesk remains isolated on its own VM.
- No public port forwarding is used.
- Portainer is accessed over LAN or through Tailscale subnet routing.

## container-admin-host VM

| Setting | Value |
|---|---:|
| OS | Debian minimal |
| CPU | 1 vCPU |
| RAM | 1-2 GB |
| Disk | 16-20 GB |
| IP | `192.0.2.82` |
| Role | Portainer Server |

## Portainer Server

Portainer Server was deployed with Docker Compose.

~~~yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer-server
    restart: unless-stopped
    ports:
      - "9443:9443"
    volumes:
      - portainer_data:/data
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  portainer_data:
~~~

Access URL:

~~~text
https://192.0.2.82:9443
~~~

## metrics-host Agent

The monitoring VM ran the stack and a Portainer Agent during this deployment.

~~~yaml
services:
  portainer_agent:
    image: portainer/agent:lts
    container_name: portainer-agent
    restart: unless-stopped
    ports:
      - "9001:9001"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /var/lib/docker/volumes:/var/lib/docker/volumes
      - /:/host
~~~

Agent address used in Portainer:

~~~text
192.0.2.81:9001
~~~

## Firewall Notes

The Portainer Agent should only be reachable from the Portainer Server VM.

Example rule on `metrics-host`:

~~~bash
sudo ufw allow from 192.0.2.82 to any port 9001 proto tcp
~~~

## Validation

The written phase record reports the following historical validation. The
Portainer screenshot checklist is uncollected evidence, so it does not
independently prove these results:

Validated at the time:

- Portainer Server running on `container-admin-host`
- Portainer Agent running on `metrics-host`
- `metrics-host` added as an environment in Portainer
- Monitoring containers visible from Portainer
- Portainer reachable over LAN
- Portainer reachable remotely through Tailscale subnet routing
- No public port forwarding required

## Outcome

At closeout, Portainer provided centralized Docker visibility from
`container-admin-host`. Portainer is no longer current and has not been
removed. This page does not establish the current management service.
