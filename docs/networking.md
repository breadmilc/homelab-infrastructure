# Networking

Addresses use the documentation range `192.0.2.0/24`, and names use `home.example`.

## Addressing

| Address | Device |
| --- | --- |
| `192.0.2.1` | Router |
| `192.0.2.10` | Raspberry Pi 5 |
| `192.0.2.11` | NAS |
| `192.0.2.20` | Proxmox host |
| `192.0.2.21` | AdGuard Home |
| `192.0.2.22` | Docker VM |
| `192.0.2.23` | Game server VM |

## How an internal name resolves

```mermaid
sequenceDiagram
    participant C as Client
    participant A as AdGuard Home
    participant N as Nginx Proxy Manager
    participant S as Service
    C->>A: Where is app.home.example?
    A-->>C: The reverse proxy address
    C->>N: Request for app.home.example
    N->>S: Forward to the service
    S-->>C: Response through the proxy
```

AdGuard Home rewrites internal names to the reverse proxy, which picks the service from the hostname. Internal names work without publishing the services to the internet.

## Remote access

Remote devices connect over WireGuard and then use the same internal names as devices at home.

## Lesson: reserve addresses before using them

**Problem:** While I was setting up Proxmox, a phone was already using the address I had planned for the host.

**Cause:** The address was inside the router's DHCP pool and had not been reserved, so the router was free to give it to another device.

**Prevention:** Reserve an address in the router before assigning it to a server.
