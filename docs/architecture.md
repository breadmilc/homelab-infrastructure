# Architecture

## What runs where

| Machine | Workload | Purpose |
| --- | --- | --- |
| Proxmox host | AdGuard Home (LXC) | DNS filtering and local name resolution |
| Proxmox host | Docker VM (Debian) | Containers, managed with Dockge |
| Proxmox host | Game server VM (Debian 13) | AMP, a game server control panel |
| Raspberry Pi 5 | Uptime Kuma | Service monitoring |
| Raspberry Pi 5 | Homepage | Dashboard |
| NAS | NFS shares | Backups and media |

## Decisions

### Move the main workloads off the Pi

The Pi had collected DNS, a reverse proxy, a VPN, game servers and several unused applications on one board. Moving the heavier work to an x86 host made room for separate virtual machines and left the Pi with a clear job.

### Give containers and game servers separate VMs

Docker workloads and game servers have different resource needs. With separate VMs, each can be resized, backed up or rebuilt without touching the other.

### Run DNS in its own LXC

Every device on the network depends on DNS. In its own container, it is not affected when the Docker VM restarts.

### Keep monitoring on separate hardware

A monitor on the Proxmox host would go down with the host. On the Pi, it can still see the failure.
