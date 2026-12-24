# Hardware

| | Proxmox host | NAS | Secondary server |
| --- | --- | --- | --- |
| **Model** | Dell OptiPlex 7050 SFF | UGREEN NASync DH4300 Plus | Raspberry Pi 5 |
| **CPU** | Intel Core i7-7700 | | ARM64 |
| **Memory** | 32 GB DDR4 | | 8 GB |
| **Storage** | 480 GB SSD | One 8 TB HDD in a 4-bay unit | 2 TB NVMe (Argon NEO) |
| **OS** | Proxmox VE | | DietPi |
| **Role** | VMs and containers | Backups and media | Monitoring and dashboard |

## VM sizing

The game server VM has 4 cores, 8 GB of memory and a 50 GB disk. It uses the `host` CPU type.
