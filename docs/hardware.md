# Hardware and Storage Architecture

The server utilizes a tiered dual-drive storage strategy, separating the operating system and application layers from bulk data storage to optimize performance and data safety.

## Storage Layout

**System Drive:** ~500 GB M.2 NVMe PCIe SSD (`nvme0n1`)
- Formatted as `ext4`.
- Hosts the base Ubuntu Server OS, Docker container configurations, AMP instance installations, and active database files (e.g., MariaDB) requiring high IOPS.

**Data Drive:** 1 TB SATA HDD (`/dev/sda1`)
- Formatted as `ext4` and persistently mounted to `/srv/data` via UUID in `/etc/fstab`.
- Dedicated to bulk persistent data, including cloud storage file volumes and automated game server backups.