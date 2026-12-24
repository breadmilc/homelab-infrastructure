# Backups

Proxmox runs scheduled `vzdump` backups to an NFS share on the NAS. If the Proxmox host's SSD fails, the backups are on a different machine.

## Known gaps

- **The NAS has one drive.** There is no redundancy. If that drive fails, the backups and the media on it are lost.
- **The NAS is in the same home as the server.** A theft, fire or power surge could affect both.

A second drive would cover the first gap. The second needs an off-site copy.
