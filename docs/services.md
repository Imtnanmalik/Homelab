# Deployed Services

### 1. Seafile (Private Cloud Storage)
- **Deployment:** Containerized via Docker Compose (incorporating `seafile`, `database container`, and `cache container`).
- **Storage Routing:** Application logic and databases reside on the NVMe system drive, while the actual file storage volume is mapped to the 1 TB HDD (`/srv/data/seafile-data`).
- **Network Binding:** Bound exclusively to the Tailscale VPN IP. The service requires mesh network authentication, mitigating unauthorized external access.

### 2. AMP Game Server Management
- **Deployment:** Installed directly on the host OS and executed under a dedicated, non-privileged service user.
- **Current Instances:** Modded Minecraft. Instances are configured for manual start to conserve system resources when not in use.
- **Backup Automation:** Configured via `automated backup plugin` to execute full instance backups (world data, configurations, and modifications), routing directly to the secondary storage drive (`/srv/data/backups/minecraft`).