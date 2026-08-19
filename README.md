# Homelab

A self-hosted virtualization environment built from scratch on repurposed desktop hardware, running a Type 1 hypervisor with containerized network and media services, secured for remote access via VPN.

## Overview

This project started as a way to get hands-on with the infrastructure and virtualization concepts I was studying for CompTIA A+, and grew into a full working homelab. It covers hypervisor setup, Linux server administration, Docker containerization, DNS-level network security, and secure remote access — all configured and troubleshot independently.

## Architecture

```
Physical Hardware (i5-10400, 32GB RAM, 512GB NVMe SSD)
        │
        ▼
   Proxmox VE (Type 1 hypervisor, bare metal)
        │
        ▼
   Ubuntu Server 24.04 LTS VM (4 vCPU, 8GB RAM, 100GB disk)
        │
        ▼
   Docker Engine
        │
        ├── Portainer      (container management UI)
        ├── Pi-hole        (network-wide DNS ad-blocking)
        ├── Jellyfin       (self-hosted media server)
        └── Uptime Kuma    (service monitoring & alerting)
        │
        ▼
   Tailscale (WireGuard-based VPN for secure remote access)
```

## Stack

| Layer | Technology |
|---|---|
| Hypervisor | Proxmox VE |
| Guest OS | Ubuntu Server 24.04 LTS |
| Containerization | Docker + Docker Compose |
| Container management | Portainer CE |
| DNS / ad-blocking | Pi-hole |
| Media server | Jellyfin |
| Monitoring | Uptime Kuma |
| Remote access | Tailscale |

## Hardware

- Intel Core i5-10400 (6 cores / 12 threads)
- 32GB DDR4 RAM
- 512GB NVMe SSD
- Wired Ethernet connection to home network

## Setup Highlights

- Installed Proxmox VE bare-metal as a Type 1 hypervisor, giving direct hardware access to guest VMs without a host OS layer in between
- Provisioned an Ubuntu Server VM with allocated CPU/RAM/storage, configured for headless SSH management
- Installed and configured Docker Engine, deploying all services as containers managed through Portainer for a consistent, GUI-driven workflow
- Deployed Pi-hole as the network's primary DNS resolver, configured to serve as the sole DNS server for connected devices
- Deployed Jellyfin as a self-hosted media server with a dedicated media volume
- Deployed Uptime Kuma to monitor uptime and availability across all other services
- Configured Tailscale (WireGuard-based mesh VPN) for secure remote access to all services without exposing any ports directly to the public internet

## Problems Solved

Real-world infrastructure work is mostly troubleshooting. A few of the more involved issues encountered and resolved during this build:

**Virtualization disabled at the hardware level**
Proxmox failed to start any VM with `KVM virtualisation configured, but not available`. Root cause: Intel VT-x was disabled in the system BIOS by default. Resolved by enabling Virtualization Support in BIOS setup.

**Static IP fallback after offline installation**
Because the host had no network connection during Proxmox installation, the installer defaulted to a static fallback address rather than DHCP, making the web UI unreachable once the machine was connected to the network. Diagnosed via `ip a` and the installer's network config, then resolved by editing `/etc/network/interfaces` to switch the bridge interface from `static` to `dhcp` and restarting networking.

**Port conflict on DNS's standard port**
Pi-hole's container failed to deploy with `failed to bind host port 0.0.0.0:53/tcp: address already in use`. Root cause: Ubuntu's built-in `systemd-resolved` service occupies port 53 by default. Resolved by disabling `systemd-resolved`'s DNS stub listener and repointing `/etc/resolv.conf`.

**Pi-hole silently ignoring external DNS queries**
After resolving the port conflict, Pi-hole was reachable via its web dashboard but never appeared to receive DNS queries from any device other than the Docker host itself — despite the port being correctly bound and forwarded. Diagnosed by confirming the container was listening on `0.0.0.0:53` (`ss -tulnp`) and ruling out the firewall, router-level DNS interception, and client-side configuration one at a time. Root cause: Pi-hole's Docker image defaults to only responding to DNS queries from its own internal Docker network. Resolved by explicitly setting `FTLCONF_dns_listeningMode: all` in the container's environment configuration.

**ISP-provided router without DNS configuration support**
The ISP-provided gateway (AT&T) does not expose any option to set a custom network-wide DNS server via DHCP. Worked around by configuring DNS manually on a per-device basis instead of at the router level.

## Remote Access

All services are reachable remotely via Tailscale, a mesh VPN built on WireGuard. Rather than exposing any service directly to the public internet (which would require port forwarding and create real attack surface), each authorized device connects through an encrypted, private overlay network — services are accessed via their Tailscale-assigned address exactly as if the device were on the local network, from anywhere with an internet connection.
