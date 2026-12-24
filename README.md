# Homelab infrastructure

How my home server setup is built, and the reasoning behind it.

It started as a single Raspberry Pi 5 running everything. In November 2026 I moved the main workloads to a dedicated Proxmox host, put storage and backups on a NAS, and kept the Pi for monitoring and lightweight network services.

```mermaid
flowchart TD
    internet["Internet"] --> router["Router"]
    remote["Remote device"] -. "WireGuard" .-> router
    router --> pve["Proxmox host"]
    router --> nas["NAS"]
    router --> pi["Raspberry Pi 5"]

    pve --> dns["AdGuard Home (LXC)"]
    pve --> docker["Docker VM"]
    pve --> amp["Game server VM"]

    docker --> npm["Nginx Proxy Manager"]
    docker --> media["Jellyfin"]
    pi --> kuma["Uptime Kuma"]
    pi --> homepage["Homepage dashboard"]

    pve -. "Scheduled backups" .-> nas
    docker -. "Media over NFS" .-> nas
```

## Principles

- **Private by default.** Remote access goes through WireGuard. Services are not exposed to the internet unless there is a specific reason.
- **Monitor from a separate machine.** Uptime Kuma runs on the Pi, so it can still report when the Proxmox host is down.
- **Keep it small.** Each service needs a reason to exist. The migration was also a cleanup.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | What runs where, and why |
| [Networking](docs/networking.md) | Addressing, DNS, reverse proxy and VPN |
| [Hardware](docs/hardware.md) | Machine specifications and roles |
| [Backups](docs/backups.md) | What is backed up, and the known gaps |

## About the examples

Addresses and domain names here are examples. Credentials, keys and live configuration are not stored in this repository.
