# Project 2 Notes: VLAN-Aware Remote Access

> **Superseded plan.** The ER605 assumptions below were superseded by the
> [netlab project](https://github.com/stayZ3RO/netlab) and its 2026-09-27 UniFi
> gateway and switch refresh. This plan must not be run. Segmentation and
> firewall policy remain planned and require a current design there.

At Project 1 closeout, the `subnet-router` advertised only the flat LAN subnet:

~~~text
192.0.2.0/24
~~~

This is correct for Project 1.

In the future managed infrastructure / VLAN project, remote access may be expanded or restricted per subnet.

## Future Considerations

Potential future subnet routing design may include:

| VLAN / Network Type | Remote Access Consideration |
|---|---|
| Management | Likely allowed only from trusted admin devices |
| Trusted clients | Optional |
| Lab/services | Likely useful for remote administration |
| IoT | Generally avoid advertising unless required |
| Guest | Do not advertise |

## Access Control

Future VLAN-aware remote access should be controlled with:

- gateway firewall policy defined in [netlab](https://github.com/stayZ3RO/netlab),
  which records the current UniFi gateway; the ER605 is historical
- Tailscale route approval
- Tailscale ACLs
- Least-privilege remote access design

## Project Boundary

Project 1 does not advertise future VLANs.

VLAN design, inter-VLAN firewall policy, and SSID-to-VLAN mapping belong in the separate managed infrastructure project.
